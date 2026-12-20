# kulip-updates

Zero-cost public GitHub Releases feed for **Kulip** signed macOS auto-updates.

## Feed Layout

Each release publishes:

- `darwin.json` — Tauri v2 updater manifest (`https://github.com/kulip-io/kulip-updates/releases/latest/download/darwin.json`)
- `Kulip.app.tar.gz` — Signed and notarized Apple Silicon (`aarch64`) app bundle
- `Kulip.app.tar.gz.sig` — Minisign signature verified against Kulip's embedded public key

## Requirements

- **Apple Silicon Mac** (M1 / M2 / M3 / M4)
- **macOS 26.0+** (all Apple Silicon Macs upgrade free to macOS 26/27)

> Source code lives in the private `kulip-io/kulip` repository. This repository carries only public release metadata and signed macOS update artifacts.
