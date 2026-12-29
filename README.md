# K.A.R.E.N. — Public Releases & Distribution

> **Distribution Repository Notice:** This repository (`KarenxAi/Karen`) distributes **public K.A.R.E.N. desktop installers, signed updater artifacts, Android APKs, checksums, and release notes only**. It does **not** contain the private K.A.R.E.N. development source code.

**K.A.R.E.N.** (*Kinetic Artificial Responsive Efty's Network*) is a privacy-first personal AI desktop assistant with an optional LAN-paired Android companion app.

## Supported Platforms
- **Desktop:** Windows 10/11 (x64) — Tauri 2 signed NSIS/MSI installers
- **Mobile Companion:** Android 8.0+ (API 26+) — signed APK over private LAN HTTPS/WSS (no cloud relay)

## Installation & Updates
### Windows Desktop
1. Download the latest signed installer from [Releases](https://github.com/KarenxAi/Karen/releases).
2. In-app updates are delivered via **Settings → Update Center** using signed artifacts verified against the embedded minisign public key from `https://github.com/KarenxAi/Karen/releases/latest/download/latest.json`.
3. User settings, credentials (Windows Credential Manager), and SQLite data are preserved across updates.

### Android Companion
1. Download the latest `.apk` and matching `.apk.sha256` from [Releases](https://github.com/KarenxAi/Karen/releases).
2. Verify checksum before installing:
   ```powershell
   Get-FileHash .\karen-mobile-vX.Y.Z.apk -Algorithm SHA256
   ```
3. In-app update checks verify both the published SHA-256 checksum and signing-certificate continuity before opening Android's official package installer.

## Release Asset Structure
- `K.A.R.E.N._X.Y.Z_x64-setup.exe` (+ `.sig` minisign signature)
- `latest.json` (Tauri 2 desktop updater manifest)
- `karen-mobile-vX.Y.Z.apk` (+ `.sha256` checksum)
- Release notes (Semantic Versioning: `vMAJOR.MINOR.PATCH`)

## Security
See [SECURITY.md](SECURITY.md) for vulnerability reporting and artifact verification instructions.
