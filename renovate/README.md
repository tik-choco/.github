# TikChoco Renovate pilot

Use the [Mend Renovate GitHub App](https://docs.renovatebot.com/modules/platform/github/) on selected repositories only, with each organization’s approval if installation is needed. No new service, deployment credentials, or PAT is required for the hosted setup. Start with the free plan shown in the organization's installation screen; do not opt into a paid plan. Do not add the app to a whole organization by default.

The common preset at `github>tik-choco/.github//renovate/mistlib.json` limits this pilot to the named TikChoco npm packages. After this preset is merged, put the short loader on a pilot repository's default branch so Renovate can read it. For repos whose development changes go through `develop`, target it explicitly:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>tik-choco/.github//renovate/mistlib.json",
    "github>tik-choco/.github//renovate/mistlib-beta-pair.json"
  ],
  "baseBranchPatterns": ["develop"]
}
```

Use the beta-pair preset only where both packages are already on these beta tracks (e.g. matching develop branches). It deliberately holds the current verified pair until both new published versions and the wrapper's exact engine peer match. Consumers without a beta track stay on stable by default. Keep third-party dependencies, non-npm sources, producer peer-range edits, and CDN/import-map updates outside this pilot. Do not replace MistLib Examples' existing engine API, import-map, and staged npm publishing workflows.

## Release sequence

1. Confirm the exact MistLib release in npm and the producer's tests. Update the Web wrapper's peer/engine contract and test it in its source repository; use its existing npm staging and maintainer approval.
2. Confirm both exact versions are publicly installable and the wrapper's peer requirement matches. For the selected beta track, update both allowed versions in the shared beta-pair preset in **one** reviewed PR; no version changes in the consumers' Renovate config are needed.
3. Renovate can group the engine and Web wrapper updates in each consumer PR. Grouping alone does not check peer compatibility. Review the actual manifest and lockfile, run clean `npm ci`, typecheck, tests, and production build. If the project consumes peer dependencies in published artifacts or carries beta protocols, add its relevant integration gate. For MistSeed and MistSign, verify the published peer range before migrating both. MistAI, MistVault, and MCP are not forced into the engine pair.

## Required CI and automatic merges

Start with automerge disabled. Confirm a real Renovate PR to the intended base branch starts CI and finishes; require the observed check in GitHub rules before allowing any automerge. Verify that a failed check blocks merging, the Renovate App cannot bypass the rules, and the base branch is up to date. No direct push to protected branches.

The opt-in `github>tik-choco/.github//renovate/mistlib-automerge.json` allows only stable >=1.x patch upgrades, after those gates. No major/minor, beta, 0.x, peer, lockfile maintenance, or git/ref updates are included by default. A maintainer wanting automerge for a specific 0.x/beta upgrade should first verify the exact old/new pair and integration tests, and add an explicitly scoped rule on the isolated pilot in a separate reviewed PR; npm's update classification and Renovate grouping are not proof of compatibility.

To add a repository, select only that repo in the App and add a loader that targets the branch with real CI. To suspend, remove the opt-in or disable the repository via Renovate; do not change release or deployment settings. For preset changes, run the official `renovate-config-validator --strict` against the JSON files and verify on the pilot before broadening. For a phased rollout, the [preset can be tagged](https://docs.renovatebot.com/config-presets/) before other repositories opt in.
