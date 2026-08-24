# promptShield — Windows releases

Signed Windows installers for **promptShield**, an offline document anonymizer
that detects and redacts personal data in PDFs and office documents entirely on
your own machine.

- Product and documentation: https://promptshield.ca
- Support: support@promptshield.ca

## Downloads

Installers are published under [Releases](https://github.com/promptshield-Inc/promptshield-releases/releases).
Each `promptShield_<version>_x64-setup.exe` is Authenticode-signed by
**promptshield inc** (Microsoft ID Verified CS AOC CA 04). Verify before running:

```powershell
Get-AuthenticodeSignature .\promptShield_1.2.0_x64-setup.exe | Format-List Status, SignerCertificate
```

The installer is per-user: it installs to `%LOCALAPPDATA%\promptShield`, requires
no administrator rights, and registers under the current user's Add/Remove
Programs. It also supports unattended deployment:

```powershell
promptShield_1.2.0_x64-setup.exe --silent
```

Exit codes: `0` success, `3010` success but a restart is required, `1` failure.

## Why this repository exists

This repository hosts release binaries only. It contains no source code —
promptShield is closed-source. Publishing installers here gives them stable,
versioned, publicly verifiable HTTPS URLs for distribution channels and for
enterprise deployment tooling.
