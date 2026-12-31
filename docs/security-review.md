# Security review

31 December 2026. Covers five repositories (all public) and the Azure subscription, ranked by risk.
One person owns every item, so no owner column: in a bank each would name a team.

| # | Finding | Risk | Decision |
| --: | :-- | :-- | :-- |
| 1 | `banking-pipelines`: three secret alerts open and unanswered since 18 December | High until read | **Fixed.** Made-up webhook keys used by tests. Compared with the real `.env`, then closed as "used in tests" |
| 2 | `berka-de-foundations`: secret scanning and push protection off | High | **Fixed** with `scripts/repo-settings` |
| 3 | Pre-commit configured but not installed in two clones, and missing in one repository | High | **Fixed.** Installed, and CI repeats the check, because a hook can be skipped |
| 4 | Dependabot alerts off everywhere | Medium | **Fixed** with `scripts/repo-settings` |
| 5 | Nothing forced actions to be pinned to a full commit, though all were | Medium | **Fixed** with `scripts/repo-settings` |
| 6 | One person is Owner of the subscription at all times | Medium | **Accepted.** One person runs it. A bank grants such roles for a few hours, with approval |
| 7 | The lake and the Key Vault can be reached from any network | Medium | **Accepted.** Every call needs an Entra ID sign-in, and the data is public or invented. See [network.md](network.md) |
| 8 | `berka-de-foundations`: CI kept its token on disk and ran on a moving image | Low | **Fixed** |
| 9 | A demo secret from an early lab is still in the Key Vault | Low | **Later.** Removed when Terraform takes over the vault |
| 10 | A personal email address in public commits | Low | **Fixed from now on.** History isn't rewritten: copies of it already exist |

## What stops a secret, in order

| Layer | Stops it | Known gap |
| :-- | :-- | :-- |
| gitleaks before each commit | On the laptop | `--no-verify` skips it |
| GitHub push protection | At the push | Lets some shapes through: in a test, a webhook key and a token with a wrong checksum |
| gitleaks in CI | Before the merge | The commit is already public, so the secret must be replaced |
| GitHub secret scanning | After the push, as an alert | Only useful if someone reads it |

## If a real secret is committed

1. Revoke it first. Everything else can wait.
2. Issue a new one, into the Key Vault.
3. Look at the logs for any use of the old one.
4. Only then tidy up. Rewriting history does not reach forks, clones or cached pages.
