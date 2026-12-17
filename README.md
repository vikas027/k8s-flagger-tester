# k8s-flagger-tester

> Flagger load-tester extended with hurl and k6 for HTTP assertion and load-test canary gates.

[![release](https://img.shields.io/github/v/release/vikas027/k8s-flagger-tester?logo=github&label=release)](https://github.com/vikas027/k8s-flagger-tester/releases)
[![docker](https://img.shields.io/docker/v/vikas027/k8s-flagger-tester?sort=semver&logo=docker&label=docker)](https://hub.docker.com/r/vikas027/k8s-flagger-tester)
[![docker pulls](https://img.shields.io/docker/pulls/vikas027/k8s-flagger-tester?logo=docker&label=pulls)](https://hub.docker.com/r/vikas027/k8s-flagger-tester)
[![ci](https://img.shields.io/github/actions/workflow/status/vikas027/k8s-flagger-tester/ci.yaml?logo=github&label=ci)](https://github.com/vikas027/k8s-flagger-tester/actions/workflows/ci.yaml)
[![release pipeline](https://img.shields.io/github/actions/workflow/status/vikas027/k8s-flagger-tester/release.yaml?logo=github&label=release+pipeline)](https://github.com/vikas027/k8s-flagger-tester/actions/workflows/release.yaml)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/vikas027/k8s-flagger-tester/badge)](https://securityscorecards.dev/viewer/?uri=github.com/vikas027/k8s-flagger-tester)
[![docs](https://img.shields.io/badge/docs-vikas027.github.io-blue?logo=materialformkdocs)](https://vikas027.github.io/k8s-flagger-tester/)

---

## Overview

`k8s-flagger-tester` extends the official [Flagger load-tester](https://github.com/fluxcd/flagger/tree/main/pkg/loadtester) image with two additional tools pre-installed:

- **[hurl](https://hurl.dev/)** — declarative HTTP testing with assertions, used as Flagger webhook gates to verify a canary is functionally correct before traffic is shifted
- **[k6](https://k6.io/)** — scriptable load testing, used as a Flagger webhook gate to verify latency and error-rate thresholds under synthetic load

All bundled tools are installed at their latest stable versions with explicit version ARGs, making upgrades a single-line diff.

📖 **Full documentation:** [vikas027.github.io/k8s-flagger-tester](https://vikas027.github.io/k8s-flagger-tester/)

## Why Debian?

Alpine Linux uses musl libc. The hurl 8.x upstream releases a single Linux binary linked against glibc — there is no musl build. Running a glibc binary on Alpine requires a compat layer (`libc6-compat`) that is fragile and not officially supported by the hurl project. This image uses Debian (glibc) as the runtime base to avoid those issues entirely. All static Go binaries (k6, kubectl, helm, ghz, grpc_health_probe) work unchanged on both musl and glibc, so nothing is lost in the switch.

## What's Included

| Tool | Purpose |
|------|---------|
| flagger-loadtester | Canary webhook handler — receives Flagger pre/post-rollout hooks |
| hurl | HTTP assertion testing — validate endpoints before traffic shifts |
| k6 | Load testing — verify latency and error-rate thresholds |
| helm | Chart operations in webhook scripts |
| kubectl | Cluster operations in webhook scripts |
| bats | Bash-based test suites in webhook scripts |
| ghz | gRPC benchmarking |
| grpc_health_probe | gRPC health checks |

Pinned versions are in the `Dockerfile` and updated automatically by Renovate and Dependabot.

## Usage

Override the image in your Flagger load-tester HelmRelease values:

```yaml
loadtester:
  image:
    repository: vikas027/k8s-flagger-tester
    tag: latest
```

Or directly in a Kubernetes Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flagger-loadtester
  namespace: test
spec:
  selector:
    matchLabels:
      app: loadtester
  template:
    metadata:
      labels:
        app: loadtester
    spec:
      containers:
        - name: loadtester
          image: vikas027/k8s-flagger-tester:latest
          ports:
            - containerPort: 8080
```

## Canary Gate Flow

```mermaid
sequenceDiagram
    participant F as Flagger
    participant L as LoadTester
    participant H as hurl
    participant K as k6

    F->>L: pre-rollout webhook
    L->>H: hurl --test canary.hurl
    H-->>L: assertions pass
    L->>K: k6 run load-test.js
    K-->>L: p99 < threshold, error-rate < 1%
    L-->>F: 200 OK
    F->>F: promote canary
```

## Development

Python is pinned in [`.python-version`](.python-version) and [`mise.toml`](mise.toml).
CI and documentation workflows read `.python-version` to use the same exact
version. Renovate updates both pins together.

Install development dependencies and pre-commit hooks with mise:

```bash
mise run install
```

Build locally for amd64:

```bash
docker build --platform linux/amd64 .
```

Override tool versions at build time:

```bash
docker build \
  --platform linux/amd64 \
  --build-arg HURL_VERSION=8.0.1 \
  --build-arg K6_VERSION=v1.7.1 \
  .
```

## Dependency Updates

Two bots run side-by-side to keep every pinned version current:

| Bot | What it tracks | Config | Schedule |
|-----|---------------|--------|----------|
| [Dependabot](https://docs.github.com/en/code-security/dependabot) | `FROM` base images in `Dockerfile` · GitHub Actions SHAs in `.github/workflows/` · Python packages in `requirements.txt` | `.github/dependabot.yml` | Weekly, Sunday at 09:00 UTC |
| [Renovate](https://docs.renovatebot.com/) | `ARG` tool versions in `Dockerfile` · pre-commit hook pins · Python interpreter pins in `.python-version` and `mise.toml` | `renovate.json` | Weekly, during Sunday (UTC) |

**Why two bots?** Dependabot understands Docker `FROM` lines, GitHub Actions, and Python package dependencies natively. Renovate covers Dockerfile `ARG` versions and Python interpreter pins via regex-based custom managers, plus pre-commit hooks via its built-in manager.

See [Dependency Updates](docs/dependency-updates.md) for ownership, grouping, and release behavior.

Renovate requires the [Renovate GitHub App](https://github.com/apps/renovate) to be installed on the repository — it is already configured for this repo.

## Contributing

The PR title and final squash-merge commit title must preserve the intended
Conventional Commit prefix: release-please evaluates the commit merged into
`main`. Docker updates use `fix(docker):` and Python interpreter updates use
`fix(ci):` to qualify for a patch release. The `chore:` prefix does not trigger
a release.

Commits must follow [Conventional Commits](https://www.conventionalcommits.org/). Install the pre-commit hook:

```bash
pip install pre-commit
pre-commit install
pre-commit install --hook-type commit-msg
```
