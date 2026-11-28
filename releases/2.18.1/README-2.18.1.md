# CryptPouch 2.18.1

Offline AES-256 / XChaCha20-Poly1305 text and file encryption for Windows and Android, built on .NET 9 and MAUI Blazor Hybrid. The Windows and Android builds share the same C# crypto core.

## Downloads

- `CryptPouch.exe` - Windows x64 single file. Self-contained; no .NET runtime required.
- `CryptPouch-2.18.1-win-x64.zip` - Windows x64 portable folder. Extract and run `CryptPouch.App.exe`.
- `CryptPouch-2.18.1-release.apk` - Android release APK. `versionCode 21810`, `versionName 2.18.1`, minSdk 24, targetSdk 35, arm64-v8a and x86_64. Signed with the CryptPouch release key.

The launcher extracts its payload once into `%LOCALAPPDATA%\CryptPouch\runtime\2.18.1-r2`. The `-r2` build key prevents an older 2.18.1 extraction from serving the previous UI.

## Changes in this build

- The Encoding & Classical page now has exactly three actions: Convert, Copy result, Clear. Its duplicate page-level Auto-detect button is gone.
- Auto-detect remains a separate tool page in the sidebar under Tools: `/autodetect`.
- Classical ciphers no longer look like they require a login password. The field is labelled "Algorithm parameter (optional)"; an empty value uses the algorithm default (Caesar 3, Affine 5 8, Vigenere LEMON, Rail Fence 3, Columnar ZEBRAS). ROT13, Atbash and Morse need no parameter.
- Auto-detect now also recognises one encoding wrapper around CryptPouch ciphertext, for example Base64 of a `$XS1$` pack. It reports the inner cipher and opens decryption with the unwrapped pack. This follows the recursive operation model used by CyberChef Magic, not "anything decodable is a hit".
- Headerless legacy packs are still not auto-detected: a prefixless pack is indistinguishable from arbitrary Base64, and a guess would be worse than asking the user. They can still be decrypted manually in Text encryption.
- The launcher cache is keyed by version plus build id (`2.18.1-r2`).

## Verification

- 111/111 unit tests pass (`dotnet test -c Release`).
- Direct launch checks the portable build and the launcher; both report `2.18.1` and the Encoding page shows only Convert / Copy result / Clear.
- The launcher runtime was extracted to `2.18.1-r2` and its `CryptPouch.App.dll` SHA-256 matches the portable build.
- The Android APK was checked with `aapt2 dump badging` (`versionCode 21810`, `versionName 2.18.1`, minSdk 24, targetSdk 35, arm64-v8a and x86_64) and `apksigner verify` (signer `CN=CryptPouch, OU=HexLab, O=HexLab, C=CN`, certificate SHA-256 `d0d88d62...56cda5e4`).

## SHA-256

```
DA2CB7A1CF9AC560C77493245A7D7B963FDC24871C4A17275DD3C5A702F2D8F9  CryptPouch-2.18.1-win-x64.exe
9C4EAD791C6F868B8D8476C374BEE3E9E51B1FA10BBB6DB6E0E891E5663406EF  CryptPouch-2.18.1-win-x64.zip
E1C43E25AFE627F69E862F7E38561C974909D4B5899E4B4C00293BDA09D4979A  CryptPouch-2.18.1-release.apk
```

The executables are not code-signed. Verify the SHA-256 above before running.
