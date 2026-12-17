# Checked-main release route pilot

This repository is a synthetic acceptance test bed for the Common Harness release workflow. It exercises protected changes to `main`, releases from annotated tags, and promotion of a verified artifact through GitHub Actions.

The pilot builds a text file named `payload.txt` containing the source commit SHA. Staging and promotion verify the same artifact ID, source SHA, and SHA-256 checksum. Application repositories use their own test commands and deployment environments.

## Repository layout

- [route_checks.py](acceptance/route_checks.py) checks Git refs, release tags, CI results for an exact commit, and artifact integrity.
- [test_checked_main_route.py](acceptance/test_checked_main_route.py) exercises those checks using temporary Git repositories and synthetic artifacts.
- [check-suite.sh](acceptance/check-suite.sh) runs Ruff, mypy, and pytest with pinned tool versions.
- [.pilot-staging-fails](.pilot-staging-fails) selects `v13` for a deliberate staging failure so the pilot can verify that promotion stops.

## GitHub Actions

| Workflow | Trigger | What it verifies |
| --- | --- | --- |
| [required.yml](.github/workflows/required.yml) | Pull request or merge group | The `checked-main-required` check accepts a successful suite result for the exact commit being tested. It rejects failed, skipped, missing, and stale results. |
| [release.yml](.github/workflows/release.yml) | Push of a `staging-*` or `deploy-*` tag | Validates the annotated tag and its source commit, builds the synthetic artifact, and verifies it on staging. A `deploy-*` tag also exercises automatic promotion after staging succeeds. |
| [promote.yml](.github/workflows/promote.yml) | Manual run from `main` | Uses the staging record from a prior release run to verify and promote the same artifact. |

## Run the local checks

With Git, Bash, Python 3, and `uv` available, run this command from the repository root:

```bash
bash acceptance/check-suite.sh
```

The script creates a local `.pilot-venv` and installs its pinned tools through `uv`. The protected-branch check, tagged release, and promotion workflows run on GitHub Actions.
