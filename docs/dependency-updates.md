# Dependency Updates

Two tools divide ownership so no dependency falls through the cracks and there is no overlap between them. Dependabot is scheduled weekly on **Sunday at 09:00 UTC**; Renovate allows updates **throughout Sunday (UTC)**.

---

## Why Two Tools?

**Dependabot** is the obvious first choice — native GitHub integration, zero configuration for most ecosystems. But it has three blind spots in this repo:

- It cannot update `ARG` version strings inside Dockerfile `RUN` layers — only `FROM` references
- It has no ecosystem for pre-commit hook `rev:` pins
- It does not update the Python interpreter pins in `.python-version` and `mise.toml`

**Renovate** fills these gaps with regex custom managers and its built-in `pre-commit` support.

!!! info "Scope isolation"
    Renovate is configured with `enabledManagers: ["pre-commit", "custom.regex"]` — it never touches what Dependabot already owns (Docker `FROM` images, GitHub Actions, pip packages).

---

## Ownership Split

=== "Dependabot"

    Configured in `.github/dependabot.yml`.

    | Group | What | Commit prefix | Triggers release? |
    |-------|------|---------------|:-----------------:|
    | `github-actions` | All GitHub Actions in `.github/workflows/` | `chore(ci)` | No |
    | `docker` | `FROM` base images in `Dockerfile` | `fix(docker)` | Yes |
    | `pip-deps` | `mkdocs-material`, `pre-commit`, `pyyaml`, `yamllint` in `requirements.txt` | `chore(deps)` | No |

=== "Renovate"

    Configured in `renovate.json`.

    | Group | What | Commit prefix | Triggers release? |
    |-------|------|---------------|:-----------------:|
    | `pre-commit hooks` | All `rev:` pins in `.pre-commit-config.yaml` | `chore(ci):` | No |
    | `dockerfile tool versions` | `ARG` tool versions in `Dockerfile` | `fix(docker):` | Yes |
    | `Python runtime` | Python pins in `.python-version` and `mise.toml` | `fix(ci):` | Yes |

---

## Covered Tools Reference

| Tool / Version | File | Covered by |
|---|---|---|
| All GitHub Actions | `.github/workflows/` | Dependabot `github-actions` |
| `FROM ghcr.io/fluxcd/flagger-loadtester` | `Dockerfile` | Dependabot `docker` |
| `FROM bats/bats` | `Dockerfile` | Dependabot `docker` |
| `FROM debian:13-slim` | `Dockerfile` | Dependabot `docker` |
| `mkdocs-material`, `pre-commit`, `pyyaml`, `yamllint` | `requirements.txt` | Dependabot `pip` |
| Pre-commit hook `rev:` pins | `.pre-commit-config.yaml` | Renovate `pre-commit` |
| `ARG HURL_VERSION` | `Dockerfile` | Renovate `custom.regex` |
| `ARG K6_VERSION` | `Dockerfile` | Renovate `custom.regex` |
| `ARG HELM_VERSION` | `Dockerfile` | Renovate `custom.regex` |
| `ARG KUBECTL_VERSION` | `Dockerfile` | Renovate `custom.regex` |
| `ARG GHZ_VERSION` | `Dockerfile` | Renovate `custom.regex` |
| `ARG GRPC_HEALTH_PROBE_VERSION` | `Dockerfile` | Renovate `custom.regex` |
| `python = "..."` | `mise.toml` | Renovate `custom.regex` |
| Python version | `.python-version` | Renovate `custom.regex` |
| CI and docs Python interpreter | `.github/workflows/ci.yaml`, `.github/workflows/docs.yaml` | Read from `.python-version` |

### Python Version Updates

Renovate uses the same `python-version` datasource and Python versioning for both
`.python-version` and `mise.toml`, grouping stable updates into a `Python runtime`
PR with the `fix(ci):` prefix so merging a Python update qualifies for a patch
release. Updates require manual merging. Preserve this prefix in the PR title
and final squash-merge commit message so release-please recognizes the change.

All three `actions/setup-python` steps read `.python-version`, so CI and docs use
the same exact patch version as the local pin. Both workflows include the Python
version files in their path filters to validate Python-only updates.

---

## Release Trigger Logic

Groups using `fix:` prefix cause release-please to open a Release PR when merged to `main`. You decide when to merge — nothing ships automatically. Groups using `chore:` are silently consumed with no changelog entry and no version bump.

| Prefix | Triggers release? |
|--------|:-----------------:|
| `fix(docker):` | Yes — patch |
| `fix(ci):` | Yes — patch |
| `chore(ci):` | No |
| `chore(deps):` | No |

---

## Schedule

Both tools use weekly schedules, with six configured dependency groups.

| Tool | Config | Schedule |
|------|--------|----------|
| Dependabot | `.github/dependabot.yml` | `day: sunday · time: "09:00" · timezone: UTC` |
| Renovate | `renovate.json` | `schedule: ["* * * * 0"]`, `timezone: "Etc/UTC"` |

Renovate's schedule is an allowed update window, not a timer that starts a job.
The hosted service determines when to process the repository. Allowing the full
Sunday avoids a narrow window that the service may miss. To request a pending
update outside this window, select its checkbox under **Awaiting Schedule** in
the repository's Dependency Dashboard.
