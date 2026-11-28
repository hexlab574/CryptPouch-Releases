# CryptPouch 2.18.2

Offline AES-256 / XChaCha20-Poly1305 text and file encryption for Windows and Android, built on .NET 9 and MAUI Blazor Hybrid. The Windows and Android builds share the same C# crypto core.

## Downloads

- `CryptPouch.exe` - Windows x64 single file. Self-contained; no .NET runtime required.
- `CryptPouch-2.18.2-win-x64.zip` - Windows x64 portable folder. Extract and run `CryptPouch.App.exe`.
- `CryptPouch-2.18.2-release.apk` - Android release APK. `versionCode 21820`, `versionName 2.18.2`, minSdk 24, targetSdk 35, arm64-v8a and x86_64. Signed with the CryptPouch release key.

The launcher extracts its payload once into `%LOCALAPPDATA%\CryptPouch\runtime\2.18.2-r2`. The `-r2` build key prevents an earlier 2.18.2 extraction from serving the previous build.

## Changes in this build

- New tool page `Repair` (`/repair`), listed in the sidebar under Tools between Auto-detect and Hashes. The sidebar entry is the scissor icon followed by the localized name (Chinese UI: cipher repair).
- The repair check works only on the format layer. It strips transport wrappers (surrounding quotes, backticks, Markdown code fences, label prefixes, zero-width characters, odd whitespace), normalizes full-width characters and URL-safe Base64, restores Base64 padding, removes one outer encoding layer, then reports the detected pack format, decoded size and the minimum pack size for that format.
- It never decrypts, never asks for a password and never restores missing bytes. Broken, truncated or tampered AEAD ciphertext cannot be repaired by format cleanup; the authentication tag is only evaluated during decryption.
- Status wording was made stricter after the first device check: the badge reads "Format OK", not "Ready", and the result note states that only decryption can confirm the pack is intact. A pack shorter than the minimum size for its format is reported as "Damaged" with an explicit truncation error.
- A pack that decodes as Base64 but carries no CryptPouch header still lands in "Needs review", because a headerless legacy pack cannot be identified from its shape alone.
- Launcher build key is now `2.18.2-r2`.

## Verification

- 122/122 unit tests pass in Release (`dotnet test -c Release`), including two new cases covering the format-only wording and a truncated but still decodable pack.
- Direct launch of the single-file launcher: the sidebar shows `V2.18.2`, the About dialog reports 2.18.2, and Tools contains the Repair entry linking to `/repair`.
- The launcher extracted its payload to `runtime\2.18.2-r2`; the extracted `CryptPouch.App.dll` SHA-256 equals the portable build (`DD5E7BAEAA5BF8DB24A070E138A39E0799270338BACAEA2799ABDF7A4E950829`).
- Repair page, Windows build: a `$XS1$` pack wrapped in a Markdown fence plus surrounding quotes and spaces was normalized from 216 to 204 characters, the checks list "Markdown code fence removed." and "Surrounding quote or backtick removed.", 152/67 bytes were reported, the badge showed "Format OK", and the format-only note was present.
- The same pack cut to 80 characters is reported as "Needs review" with "The text decodes as Base64, but no CryptPouch header was found", so no short or truncated input is presented as usable ciphertext.
- The Android APK was checked with `aapt2 dump badging` (`versionCode 21820`, `versionName 2.18.2`, minSdk 24, targetSdk 35, arm64-v8a and x86_64) and `apksigner verify` (signer `CN=CryptPouch, OU=HexLab, O=HexLab, C=CN`, certificate SHA-256 `d0d88d62...56cda5e4`, same key as 2.18.1). The APK was not installed on a physical device in this round.

## SHA-256

```
0932FD2CF17F94D2C596D944C2F15A444EEF8F25B15010DB8A972EFBDEBE2BB6  CryptPouch-2.18.2-win-x64.exe
65EA06245ACAECB7015EE8A7540D4B859E9CCBD6C9672995481ABB03710C0F1A  CryptPouch-2.18.2-win-x64.zip
8927D897FE857246877DABCAE92F8AE5866C78668902E2E7CE25779F9DF380BB  CryptPouch-2.18.2-release.apk
```

The executables are not code-signed. Verify the SHA-256 above before running.
