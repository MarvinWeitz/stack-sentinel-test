# stack-sentinel-test

Test repository for [Stack Sentinel](https://github.com/MarvinWeitz/stack-sentinel). The
`stack-sentinel` workflow runs every Monday and can be started by hand. Each folder holds an
outdated or vulnerable setup, so a run has something to report and to fix.

## What each file tests

| File or folder | What it holds | Expected result |
| --- | --- | --- |
| `ui5.yaml`, `webapp/index.html` | UI5 1.120.51 and 1.108.45 | Fix PR "Update UI5 to ..." on `stack-sentinel/ui5` |
| `ui5-mock.yaml` | Fiori preview without a UI5 version | The UI5 fix pins a version there |
| `package.json`, `.nvmrc`, `Dockerfile`, `.github/workflows/ci.yml` | Node.js 20 | Fix PR "Move Node.js to ..." on `stack-sentinel/node` |
| `mta.yaml`, `srv/` | Cloud Foundry module without `engines.node` | The node fix adds `engines.node` |
| `cap/` | `@sap/cds` ^8 with a lockfile | Draft fix PR for the CAP upgrade on `stack-sentinel/cap` |
| `audit/` | lodash 4.17.20, minimist 1.2.5 with a lockfile | Fix PR for npm audit on `stack-sentinel/npm-audit` |
| `monorepo/` | npm workspaces with the same packages | Covered by the cap and npm-audit fixes |
| `sentinel.config.json` | All fix groups, `autoMerge: patch`, 3 ignore rules, dashboard | See below |

The ignore rules in `sentinel.config.json` test three cases: the minimist advisory is ignored
until 2027-12-31, the left-pad rule matches nothing and is reported as unused, and the
`ui5-mock.yaml` rule has expired, so its finding comes back. The dashboard is an issue that the
run keeps up to date.

Don't merge the fix PRs: the outdated versions are the test cases, and merging them leaves the
next run nothing to fix. To try a fix PR end to end, merge it and then restore the files it
changed from the commit before.

A second run leaves the open fix PRs unchanged and opens no new ones. When `main` moves, a run
rebuilds the fix branches on the new `main`; that is expected.

## Settings

Set by hand under Settings -> Secrets and variables -> Actions:

| Variable | Value | Why |
| --- | --- | --- |
| `SENTINEL_SOURCE` | `github:MarvinWeitz/stack-sentinel#main` | Runs the fork's `main`. Point it at a feature branch only while you test that branch, and set it back to `main` before the branch is deleted, or every run fails. |
| `SENTINEL_FIX_MODE` | `pr` | Opens fix PRs. It also makes the workflow run its `fix` job, which may write, instead of the read-only `report` job. The dashboard is turned on in `sentinel.config.json` and needs the `fix` job too, which this variable already gives it. |
| `SENTINEL_FAIL_ON` | `never` | Keeps the run green although it finds problems |
| `SENTINEL_MIN_RELEASE_AGE_DAYS` | `3` | Skips releases younger than 3 days |

Under Settings -> Actions -> General, "Allow GitHub Actions to create and approve pull requests"
is on.

## Testing auto-merge

`autoMerge: patch` turns on GitHub's auto-merge for fix PRs that change only patch versions.
GitHub merges such a PR only when all of these hold:

1. Settings -> General -> "Allow auto-merge" is on. Without it the run reports
   "auto-merge could not be turned on".
2. `main` has a branch protection rule or ruleset with a required status check.
3. The fix PRs are opened with a `SENTINEL_FIX_TOKEN` secret (a fine-grained token for this
   repository with Contents and Pull requests set to read and write). PRs opened with the
   default `GITHUB_TOKEN` start no checks, so the required check never passes.

Then start the workflow by hand. A patch-only PR, such as the npm-audit one, should show
"Auto-merge enabled" and merge once its check passes. A PR with a minor or major update should
not get auto-merge.

## If the weekly run fails

- The run stops after `npx` with exit code 1 and no message: `SENTINEL_SOURCE` points at a branch
  that no longer exists. Set it to `github:MarvinWeitz/stack-sentinel#main`.
- GitHub turns off scheduled workflows after 60 days without a commit. Actions -> stack-sentinel
  -> "Enable workflow" turns it back on.
