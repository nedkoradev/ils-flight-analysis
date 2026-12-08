# Deployment and releases

CURRENT: static site served by GitHub Pages. Repository [nedkoradev/ils-flight-analysis](https://github.com/nedkoradev/ils-flight-analysis). Public root https://nedkoradev.github.io/ils-flight-analysis/ and legacy /ils-analysis/ under that base. Source files require no custom build. The committed workflow [tests.yml](../.github/workflows/tests.yml) runs regression checks, not a custom deployment job. Confirm actual Pages Source in repository Settings → Pages before changing it; branch/folder setting is not encoded in the reviewed tree.

## Release workflow

1. New branch from current main. Run [tests](TESTING.md), review diff and docs, no confidential data.
2. Runtime changes: update [assets/version.js](../assets/version.js), badge assertion in browser.cjs, README, PROJECT_CONTEXT and CHANGELOG once per release. Documentation-only: record Unreleased, preserve v1.1.18 and runtime files.
3. PR to main; require successful Regression tests at exact head SHA, required reviews and no conflicts. Do not bypass protections.
4. Merge with expected head SHA; track main push checks and Pages deployment (Actions / Deployments) for resulting commit. No custom publish job assumed. Do not change Pages source or manually deploy without authorization.
5. Verify both public analyzers load, badges agree and assets resolve under project subpath, synthetic smoke check if runtime affected. Verify educational routes as applicable. Report actual checked version and deployment status separately from merge. Docs-only publication must not change visible version.

## Rollback

Identify last known good commit using history and successful checks. Revert the offending merge/commit on a new branch, review revert diff, run tests including expected restored badge, PR then merge. Verify Pages and public routes again. Avoid force pushes, rewriting main, deleting tags or changing source settings. If Pages fails, inspect deployment logs and retry only after diagnosing; never claim published until confirmed.

No cloud credentials, environment variables or paid infrastructure are required for the current app. Release tags are optional only for verified releases; documentation alone does not create one.


## Incomplete approach handling (v1.1.18)

v1.1.18 requires both analyzer badges and incomplete-approach regressions to pass before deployment; verify Pages after merge.
