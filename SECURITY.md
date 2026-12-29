# Security Policy

## Reporting a Vulnerability
Do not open a public GitHub issue for security vulnerabilities. Report suspected security issues privately to the maintainer (`KarenxAi` / repository security advisories).

## Artifact Verification
- **Desktop updates** are cryptographically signed with minisign; the K.A.R.E.N. desktop client rejects any update missing a valid signature matching the embedded public verification key.
- **Android APKs** are checked for both SHA-256 integrity and signing-certificate continuity before launching Android's package installer.
- **Private source & signing keys** are never published in this repository.
