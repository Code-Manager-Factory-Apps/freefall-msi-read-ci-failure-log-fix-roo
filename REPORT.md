# Freefall MSI CI & Release Verification Report (`v0.6.0-signed`)

**Status: BLOCKED — live `main` lacks the workflow, CI step logs could not be retrieved without GitHub authentication, and release `v0.6.0-signed` is not published.**

## 1. Source Run & Failing Step Evidence

- **Repository:** `Code-Manager-Factory-Apps/freefall-msi-fix-the-wrapper-wix-repack`
- **Observed failing run:** Run ID `52996219859` ([actions/runs/52996219859](https://github.com/Code-Manager-Factory-Apps/freefall-msi-fix-the-wrapper-wix-repack/actions/runs/52996219859))
  - **Workflow:** `Build, Sign, Scan, and Publish Freefall v0.6.0 Windows MSI` (`.github/workflows/build-signed-msi.yml`)
  - **Branch / SHA / Attempt:** `main` / `9486cbe5b1355a7e04dac21141fef679da846cee` / attempt `1`
  - **Conclusion:** `failure`
  - **Failed job & step:** Job `Build and Sign Windows MSI` failed at step `Build and self-sign MSI` (release upload step `skipped`). Downstream jobs `Linux ClamAV, VirusTotal, Hygiene, and Evidence Bundle` and `Publish Release v0.6.0-signed and Run Strict Gate` were `skipped`.
- **Quoted failing line & root cause:** **Unretrieved / unknown.** Anonymous access to GitHub Actions logs returns HTTP 403 / requires sign-in, and `gh auth status` reports no authenticated GitHub host. Because no authenticated push to `main` could be performed from this lane, the `diag` log-capture workflow could not run on GitHub Actions to publish `out/build.log`. No failing line from the step log was observed, so no root-cause diagnosis or wrapper fix could be verified against CI output.

## 2. Local File-Level Changes (Unpushed)

- [`.github/workflows/build-signed-msi.yml`](.github/workflows/build-signed-msi.yml) (commit `645d2d1`): Restored the workflow locally and updated `Build and self-sign MSI` to tee output to `out/build.log`, upload `build-failure-log`, and add a `publish-build-failure-log` job on failure to push a redacted log to `diag`.
- [`scripts/build-and-sign-msi.ps1`](scripts/build-and-sign-msi.ps1): Unchanged from baseline commit `3901002`; no speculative wrapper edit was made without the observed CI error line.
- [`release-verification-report.json`](release-verification-report.json) (commit `9311909`): Independent live verification report recorded against the public GitHub API.

## 3. Live `main` & Workflow Verification

Per [`release-verification-report.json`](release-verification-report.json) (verified `2026-12-31`):

- **Live `main` SHA:** `f28ae6c4afe94766d4f8a4a488d7f82f28cb44c4` (does **not** match handoff SHA `9486cbe5b1355a7e04dac21141fef679da846cee`)
- **Live `.github/workflows/build-signed-msi.yml` on `main`:** `not_found` (GitHub Contents API returned HTTP 404 at ref `main`; no live workflow link exists on `main`)
- **Latest `main` workflow run:** Run ID `52996219859` ([actions/runs/52996219859](https://github.com/Code-Manager-Factory-Apps/freefall-msi-fix-the-wrapper-wix-repack/actions/runs/52996219859)), conclusion `failure`. No successful run was observed for `f28ae6c4afe94766d4f8a4a488d7f82f28cb44c4`.

## 4. Release `v0.6.0-signed` & Asset Verification

- **Target release:** [`v0.6.0-signed`](https://github.com/Code-Manager-Factory-Apps/freefall-msi-fix-the-wrapper-wix-repack/releases/tag/v0.6.0-signed) — `published: false` (GitHub Releases API returned HTTP 404; the only release listed was unrelated `v0.1.12311610` with no assets, which is excluded).
- **Verified asset status from [`release-verification-report.json`](release-verification-report.json):**

| Asset Name | Present | Size (bytes) | Downloaded (bytes) | SHA-256 |
| --- | --- | --- | --- | --- |
| `Freefall-windows-x64.msi` | `false` | `null` | `null` | `null` |
| `Freefall-v0.6.0-SelfSigned.cer` | `false` | `null` | `null` | `null` |
| `evidence-bundle.json` | `false` | `null` | `null` | `null` |

## 5. Unresolved Blockers

1. **No GitHub authentication or push capability in this lane:** `gh auth status` reports no logged-in GitHub host, `git remote -v` is empty, and worker lanes are prohibited from running `git push`.
2. **CI failure log inaccessible:** Without an authenticated token or a pushed `diag` run on `main`, the failing line inside `Build and self-sign MSI` (run `52996219859`) cannot be retrieved.
3. **Live `main` out of sync:** Remote `main` is at `f28ae6c4afe94766d4f8a4a488d7f82f28cb44c4` without `.github/workflows/build-signed-msi.yml` (HTTP 404).
4. **Target release unpublished:** `v0.6.0-signed` returns HTTP 404, so no MSI, `.cer`, or `evidence-bundle.json` exists to download or verify.
