# CryptPouch Releases

Binary releases and SHA-256 checksums for CryptPouch on Windows and Android. This repository does not contain source code.

## Downloads

Open the **Releases** page and download the assets for the version you need. Each release includes:

- Windows single-file executable
- Windows portable ZIP
- Android APK
- `SHA256SUMS-<version>.txt`

## Verify downloads

Windows PowerShell:

```powershell
Get-FileHash .\CryptPouch-2.17.0-win-x64.exe -Algorithm SHA256
```

Linux or macOS:

```bash
sha256sum -c SHA256SUMS-2.17.0.txt
```

Compare the result with the SHA-256 value in the release notes or the checksum file. Do not run a file whose hash does not match.

## Signing status

- Windows executables are not code-signed. SmartScreen may show "Unknown publisher". Choose "More info" then "Run anyway" only after the SHA-256 matches.
- Android APKs are signed with the CryptPouch release key so they can be installed and upgraded normally.

## Source code

Source code is not published in this repository.
