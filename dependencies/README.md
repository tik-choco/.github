# Dependency updates: GitHub-native pilot

Use GitHub's built-in Dependabot with existing Actions CI. Do not add a hosted Renovate service, custom App, new key, or PAT. The sibling Renovate presets are for comparison only; never enable both updaters for the same packages. See the [Dependabot options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference).

The authoritative policy is here; GitHub reads each repository's `.github/dependabot.yml` from its default branch, not from an organization-level shared preset. Use the [pilot template](dependabot.pilot.yml), keep the repo file short, and review intentional differences. Version-update PRs target `develop` if that is the branch used for testing. Repository security-update policy is independent and can still target the default branch; do not change it as part of onboarding.

## Verify first

- Update engine and Web together only once the exact versions are available on npm and the Web wrapper's declared npm peer matches the engine. Keep the current blocked upper bounds until then. Grouping only co-locates eligible updates; it does not prove compatibility. Existing producer workflows remain responsible for publishing.
- Require actual PR CI for `develop`: clean strict npm install, typecheck, test and build; check integration where applicable. Keep public deployment on the reviewed lockfile without a separate latest-version install. Before cutting over, prevent an accidental downgrade from a currently deployed pair.
- Start with no automatic merge. For individually approved compatible PRs, use GitHub's native auto-merge queue only after required checks and no-bypass branch protection are verified. Major, beta and 0.x updates require human assessment. Do not introduce a custom privileged auto-merge workflow to avoid a manual step.
- Review npm release notes, diffs and lockfile before accepting new versions. A short cooldown reduces immediate exposure but does not prove a release is safe. Never run PR code in a privileged `pull_request_target` workflow.
