# CryptPouch 2.14.0

Windows and Android builds archived from the local release folder. No changelog was published for this version, so this page lists the binaries and their SHA-256 values.

## Downloads

- `CryptPouch-2.14.0-win-x64-visual5.zip` - Windows x64 portable folder; extract and run `CryptPouch.App.exe`. 100,812,723 bytes. The file keeps its original build tag `visual5`.
- `CryptPouch-2.14.0-release-visual5.apk` - Android release APK. 40,356,738 bytes. Signed with the CryptPouch release key (`CN=CryptPouch, OU=HexLab, O=HexLab, C=CN`, certificate SHA-256 `d0d88d62...56cda5e4`).
- Windows single-file executable: not archived for this version.

## Verification

- SHA-256 values below were computed from the archived files on 2026-11-28.
- `apksigner verify --print-certs` on the APK reports the release key above.
- Windows executables are not code-signed. Verify the hash before running.

## SHA-256

```
4A5B346546DA961B0BF012175C651E234FFDC81F6B71E80E98C67FA3EA14B0BA  CryptPouch-2.14.0-win-x64-visual5.zip
0C1009A3F3BE27CB7697A23A68F8BB5F2F85699AE78865AD7461CF7FDA2B1288  CryptPouch-2.14.0-release-visual5.apk
```
