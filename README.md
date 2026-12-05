# Aether Stardust

<p align="center">
  <b>English</b> | <a href="README.zh-CN.md">简体中文</a>
</p>

**Aether Stardust** is a minimal single-profile launcher for `.nebula` profile archives. Drop or select a `.nebula` file and Stardust automatically restores cookies offline, starts an isolated local proxy gateway, and opens the hardened browser immediately — with zero multi-account clutter.

> **Distribution Repository**: This repository hosts prebuilt binary releases only.

---

## Highlights

- **One-Step `.nebula` Import & Launch**: Drop or choose a `.nebula` / `.nebula-profile` / `.zip` archive (or double-click / pass on the command line). Encrypted bundles (`NEBENC01`) prompt for the decryption password inline.
- **Single-Profile Resident Mode**: Keeps the imported profile locally so reopening Stardust lets you click **Open Browser** right away, stop it cleanly, or drop another `.nebula` file to switch profiles.
- **Full Anti-Leak & Fingerprint Parity**:
  - Bundled hardened **Fingerprint-Chromium `158.0.8127.36`**, cross-platform offline font packs, and dual **Xray / Mihomo** proxy cores (`127.0.0.1` loopback SOCKS5, `blackhole` fallback, `AsIs` routing).
  - Full `v1.4.1` cross-machine fingerprint parity: locked generic font mappings, synced `--force-device-scale-factor`, decoupled `48 kHz` audio sample rate, adaptive high-refresh-rate `60 Hz` rAF throttling, and optional `strict_software_raster` (native Microsoft D3D11 WARP on Windows, SwiftShader + software compositing on Linux, with automatic GPU shader cache cleanup).
  - Explicit confirmation before allowing direct launch if a `.nebula` archive carries no proxy node.
- **100% Offline Native Desktop Window**: Zero local HTTP management port (`http_server=False`), zero external network calls in the UI, Light/Dark & English/Chinese switches.

---

## Downloads (`v1.0.0`)

Visit **[GitHub Releases (`v1.0.0`)](https://github.com/sum2yang/aether-stardust/releases/tag/v1.0.0)** or download directly:

| OS & Architecture | Direct Download | Size |
| :--- | :--- | ---: |
| **Windows x64 (Installer, Recommended)** | [Aether-Stardust-Setup-1.0.0-x64.exe](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-Setup-1.0.0-x64.exe) | 220 MB |
| **Windows x64 (Portable)** | [Aether-Stardust-v1.0.0-win-x64-portable.zip](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-win-x64-portable.zip) | 292 MB |
| **macOS Apple Silicon (`arm64`)** | [Aether-Stardust-v1.0.0-macos-arm64.dmg](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-macos-arm64.dmg) | 271 MB |
| **macOS Intel (`x86_64`)** | [Aether-Stardust-v1.0.0-macos-x86_64.dmg](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-macos-x86_64.dmg) | 287 MB |
| **Linux x64 (Portable)** | [Aether-Stardust-v1.0.0-linux-x64.tar.gz](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-linux-x64.tar.gz) | 382 MB |
| **Linux ARM64 (Portable)** | [Aether-Stardust-v1.0.0-linux-arm64.tar.gz](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-linux-arm64.tar.gz) | 471 MB |
| **SHA-256 Checksums** | [SHA256SUMS.txt](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/SHA256SUMS.txt) | 1 KB |

### First-Run Notes

- **Windows**: Run the installer (optional `.nebula` double-click file association included) or extract the portable archive and run `Stardust.exe`.
- **macOS**: Drag `Aether Stardust.app` into `/Applications`. On first launch, if Gatekeeper blocks the ad-hoc signature, run once in Terminal:
  ```bash
  xattr -cr "/Applications/Aether Stardust.app"
  ```
- **Linux**: Extract `.tar.gz` and run `./aether-stardust`.
- **Verify Integrity**: `sha256sum -c SHA256SUMS.txt --ignore-missing` (Windows PowerShell: `Get-FileHash <filename> -Algorithm SHA256`).
