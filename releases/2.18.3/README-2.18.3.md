# CryptPouch 2.18.3

Offline AES-256 / XChaCha20-Poly1305 text and file encryption for Windows and Android, built on .NET 9 and MAUI Blazor Hybrid. The Windows and Android builds share the same C# crypto core.

## Downloads

- `CryptPouch.exe` - Windows x64 single file. Self-contained; no .NET runtime required.
- `CryptPouch-2.18.3-win-x64.zip` - Windows x64 portable folder. Extract and run `CryptPouch.App.exe`.
- `CryptPouch-2.18.3-release.apk` - Android release APK. `versionCode 21830`, `versionName 2.18.3`, minSdk 24, targetSdk 35, arm64-v8a and x86_64. Signed with the CryptPouch release key.

The launcher extracts its payload once into `%LOCALAPPDATA%\CryptPouch\runtime\2.18.3-r1`. The `-r1` build key keeps this build separate from any earlier 2.18.x extraction.

## Changes in this build

This build strengthens the format-layer detection and repair tools. The ciphertext formats and crypto have not changed; volumes produced by earlier 2.18.x builds still decrypt as before.

- The repair check now strips a `data:[mediatype][;base64],` prefix and PEM-style `-----BEGIN ...-----` / `-----END ...-----` armor lines around a paste.
- The transport cleanup list was expanded to cover bidirectional marks, embedding and isolate controls, and the soft hyphen, in addition to the existing zero-width characters, line breaks, fullwidth variants and URL-safe Base64 symbols.
- Base64 padding is recomputed after dropping stray trailing `=` marks. A body whose length leaves one leftover character is reported as a missing-byte error instead of being padded, because that remainder cannot be valid Base64.
- Up to two outer encoding layers are peeled; each peeled layer receives the same structural cleanup before the inner header is matched. A speculative wrapper that never reaches a CryptPouch header is rolled back rather than reported as removed.
- Auto-detect strips outer delimiters before matching the self-describing header, and a nested pack through up to two encoding layers keeps the inner match confidence instead of a fixed score. The text page paste shortcut falls back to the format-only repair layer when the raw paste misses the header.
- The boundary is unchanged: only format-layer cleanup and damage detection are performed. Missing, truncated or tampered AEAD bytes are not reconstructed; the tools never decrypt, ask for a password, or produce a half-decryptable result. Pack integrity is confirmed only by the decryption authentication tag.

## Verification

- 138/138 unit tests pass in Release (`dotnet test -c Release`).
- Windows Release build: 0 warnings, 0 errors. Portable folder: 640 files, 262,138,439 B. Zip: 640 entries, 105,340,158 B. The portable `CryptPouch.App.dll` SHA-256 equals the matching zip entry (`7A66F3FAABA6E4561BB75F88D398F21AE0563CB025A266E500A6D32BD907565B`).
- Android APK checked with `aapt2 dump badging` (`versionCode 21830`, `versionName 2.18.3`, minSdk 24, targetSdk 35, arm64-v8a and x86_64) and `apksigner verify` (signer `CN=CryptPouch, OU=HexLab, O=HexLab, C=CN`, certificate SHA-256 `d0d88d62...56cda5e4`, same key as the 2.18.x releases).
- The launcher exe and the APK were not launched or installed on a physical device in this round.

## SHA-256

```
F90D56725DCC9C14D1E45178A3B7D57F723EF01A7E1C22B0D20485F53E2ED84E  CryptPouch-2.18.3-win-x64.exe
173DE327554C0B4179E434BB7DAC62713AA4BF8140FE8E136B4018D1E7B22FE9  CryptPouch-2.18.3-win-x64.zip
05A2EBAAE853610DC90FCFEE37BB096BADCBF13D18847E407C1F2428A2BE8180  CryptPouch-2.18.3-release.apk
```

The executables are not code-signed. Verify the SHA-256 above before running.
