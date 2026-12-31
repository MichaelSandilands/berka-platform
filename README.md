# berka-platform

The platform under Berka's bank data: its Azure and Databricks resources as Terraform, its
security settings, and the documents a reviewer asks for. Built lab by lab in Phase 5 of a data
engineering curriculum.

The pipelines live in their own repositories: [berka-lakehouse](https://github.com/MichaelSandilands/berka-lakehouse)
and [berka-dbt](https://github.com/MichaelSandilands/berka-dbt). Infrastructure changes are kept
apart from them, so each has its own history and its own approval.

## What it shows so far

- A ranked security review of five repositories and the Azure subscription, with what was fixed
  and what was accepted: see [docs/security-review.md](docs/security-review.md)
- How traffic reaches the data today, and what private endpoints would change: see
  [docs/network.md](docs/network.md)
- One script that checks, and sets, the same GitHub security settings on every repository
- No secret in any commit: checked before each commit, and again in CI over the whole history

## How to use it

Needs Linux, uv, the GitHub CLI signed in, and gitleaks.

    uv tool install pre-commit
    pre-commit install
    scripts/repo-settings check

## Licence

The code is MIT. See [LICENSE](LICENSE).
