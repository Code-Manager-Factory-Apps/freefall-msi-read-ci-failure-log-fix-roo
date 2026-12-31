# Freefall MSI CI & Release Verification Report (`v0.6.0-signed`)

**Status: BLOCKED — live `main` lacks the workflow, CI step logs could not be retrieved without GitHub authentication, and release `v0.6.0-signed` is not published.**

## 1. Source Run & Failing Step Evidence

- **Repository:** `Code-Manager-Factory-Apps/freefall-msi-fix-the-wrapper-wix-repack`
- **Observed failing run:** Run ID `52996219859` ([actions/runs/52996219859](https://github.com/Code-Manager-Factory-Apps/freefall-msi-fix-the-wrapper-wix-repack/actions/runs/52996219859))
  - **Workflow:** `Build, Sign, Scan, and Publish Freefall v0.6.0 Windows MSI` (`.github/workflows/build-signed-msi.yml`)
  - **Branch / SHA / Attempt:** `main` / `9486cbe5b1355a7e04dac21141fef679da846cee` / attempt `1`
  - **Conclusion:** `failure`
  - **Failed job & step:** Job `Build and Sign Windows MSI` failed at step `Build and self-sign MSI` (release upload step `skipped`). Downstream jobs `Linux ClamAV, VirusTotal, Hygiene, and Evidence Bundle` and `Publish Release v0.6.0-signed and Run Strict Gate` were `skipped`.
- The public [check annotation](https://api.github.com/repos/Code-Manager-Factory-Apps/freefall-msi-fix-the-wrapper-wix-repack/check-runs/164091327740/annotations) says “Process completed with exit code 1.” Both job and run log endpoints returned HTTP 403. No artifact or diag log was available. The failing command and root cause remain unknown.

## 2. Local changes awaiting GitHub access

- Restored the workflow and signing wrapper from 9486cbe5, including the pinned WiX UI extension and LicenseRtf. Added build.log capture, exception details, and a separate job to push checked diagnostics to diag on build failure.
- Switched timestamp URLs to HTTPS, recorded certificate metadata and added key-file checks. Input validation requires the workflow.
- Corrected the pipeline repository and normalized review, signature, scan, comparison and hygiene evidence. The workflow now checks these before uploading assets and checks the live MSI after upload. The three recorded reviews lack approval.
- Fixed portal links, size formatting, review badges and layout. The release remains blocked.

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

GitHub CLI has no authenticated account and a dry-run push from a temporary clone failed for lack of credentials. Access to the Actions logs and permission to update main and workflows are needed to diagnose the failure and run Windows CI. No push or release was performed.
