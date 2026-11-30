# rustlogview-build

Runs the CI and the release build of RustEdit (Windows) for the private repository
`kiyoteruhosoda/RustLogView`, so that it spends no GitHub Actions minutes there
(private repositories share a monthly allowance and Windows minutes count double; public
repositories are free).

- The source stays private and is read with a read-only deploy key (secret `SOURCE_DEPLOY_KEY`).
- RustLogView's `ci.yml` dispatches `check.yml` here for each pull request push and each push to main.
- Results come back to RustLogView as commit statuses `quality-gate`, `windows` and, for main,
  `release` (secret `SOURCE_TOKEN`, a fine-grained token with Commit statuses read/write on RustLogView).
- For main, the update bundle and the Setup/Portable zips are put on a Release (tag `build-<sha>`,
  only the latest is kept). The branch `status` holds `status.json` for the last release attempt.

This repository is disposable: if it disappears, only CI and distribution stop.
