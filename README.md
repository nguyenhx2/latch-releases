# Latch releases

Signed Windows installers and the update manifest for **Latch**, a small utility that keeps the apps you choose from closing by accident. The source code is private; this repository only holds release files.

## Files in each release

| File | Purpose |
|---|---|
| `latch-setup-<version>.exe` | Installer (Inno Setup). Installs into Program Files by default |
| `latch-setup-<version>.exe.sha256` | SHA-256 checksum |
| `latch-setup-<version>.exe.minisig` | minisign signature (Ed25519) |
| `latest.json` | Update manifest read by Latch |
| `latest.json.minisig` | minisign signature of the manifest |

Latch downloads `releases/latest/download/latest.json`, verifies its signature with the public key built into the app, then verifies the installer's SHA-256 and signature before running it. Pre-releases are never offered to the stable channel.

## Verify a download yourself

```
minisign -Vm latch-setup-<version>.exe -P <public key below>
```

Public key (Ed25519, key id 6520059EABB4C43A):

```
RWQ6xLSrngUgZepey0c4zHlR9yGtrBi6PY7EEbTALwlXyE2ghgwiG1FY
```
