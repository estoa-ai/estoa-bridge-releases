# estoa-bridge releases

Signed releases of **estoa-bridge**, the small program that brings what you write in [Estoa](https://estoa.ai) to your AI agents' sessions on your computer.

This repository holds release files only. The source is developed elsewhere.

## Install (macOS)

```sh
curl -fsSL https://github.com/estoa-ai/estoa-bridge-releases/releases/latest/download/install.sh | sh
```

The installer checks each download's SHA-256 and its Ed25519 signature before installing anything. An installed bridge updates itself from here, and only to a newer release signed with the same key.

## What each release holds

- `estoa-bridge-X.Y.Z.tar.gz`: the program (Node 22, no dependencies)
- `manifest.json`: its version and SHA-256
- `manifest.json.sig`: the Ed25519 signature over `manifest.json`
- `install.sh`: the installer

## Licence

MIT, see LICENSE.
