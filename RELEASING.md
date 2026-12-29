# Release & Key Management Runbook

## Repository Separation
- **Private Source:** `fsefty/karen-personal-ai`
- **Public Distribution:** `KarenxAi/Karen` (releases, installers, APKs, checksums, `latest.json` only)

## Local Signing Key Backup
The Tauri updater signing key pair was generated **outside** the repository at:
- Private key: `%USERPROFILE%\.tauri\karen-updater.key` (**NEVER commit, upload, print, or share!**)
- Public key: `%USERPROFILE%\.tauri\karen-updater.key.pub` (embedded in `src-tauri/tauri.conf.json`)

Back up `karen-updater.key` securely to an encrypted offline vault / password manager. Losing it breaks automatic update trust for existing installs.

## Required GitHub Actions Secrets (in `fsefty/karen-personal-ai`)
1. `TAURI_SIGNING_PRIVATE_KEY` — contents of `%USERPROFILE%\.tauri\karen-updater.key`
2. `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` — password (if set)
3. `PUBLIC_RELEASE_TOKEN` — fine-grained PAT scoped **strictly** to `KarenxAi/Karen` with **Contents: Read and Write** only

## Manual Push of Public Repo Docs (when `gh` / remote auth is ready)
```powershell
cd public-release-repo
git init
git remote add origin https://github.com/KarenxAi/Karen.git
# Inspect existing remote content BEFORE any push!
git fetch origin
```
Never force-push or publish placeholder binaries.
