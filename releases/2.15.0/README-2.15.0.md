# CryptPouch 2.15.0

Windows and Android builds archived from the local release folder. No changelog was published for this version, so this page lists the binaries and their SHA-256 values.

## Downloads

- `CryptPouch-2.15.0-win-x64-visual6.zip` - Windows x64 portable folder; extract and run `CryptPouch.App.exe`. 100,834,019 bytes. The file keeps its original build tag `visual6`.
- `CryptPouch-2.15.0-release-visual6.apk` - Android release APK. 40,381,314 bytes. Signed with the CryptPouch release key (`CN=CryptPouch, OU=HexLab, O=HexLab, C=CN`, certificate SHA-256 `d0d88d62...56cda5e4`).
- Windows single-file executable: not archived for this version.

## Verification

- SHA-256 values below were computed from the archived files on 2026-11-28.
- `apksigner verify --print-certs` on the APK reports the release key above.
- Windows executables are not code-signed. Verify the hash before running.

## SHA-256

```
8E7C671B9A55AA4CC57E4296D01B90414673C32829C4A0968758630F7048F485  CryptPouch-2.15.0-win-x64-visual6.zip
E805A05F0C358B6FCAFA37FA2D8DF5E1CF7BBEB1DF0521EF3A6A811C82B790B1  CryptPouch-2.15.0-release-visual6.apk
```
