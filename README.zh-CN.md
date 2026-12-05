# Aether Stardust

<p align="center">
  <a href="README.md">English</a> | <b>简体中文</b>
</p>

**Aether Stardust** 是一款极简 `.nebula` 单环境浏览器启动器：只需拖入或选择一个 `.nebula` 环境文件，即自动离线还原 Cookie、启动隔离代理并直接打开指纹浏览器，彻底省去多账户管理台的复杂配置。

> **发行仓库说明**：本仓库仅用于发布预编译客户端安装包，不公开源代码。

---

## 核心特点

- **一步导入直接打开**：拖入或选择 `.nebula` / `.nebula-profile` / `.zip` 文件（支持命令行传参及 Windows 安装版 `.nebula` 双击关联）；加密文件（`NEBENC01`）自动弹出密码框解锁。
- **单环境常驻**：导入后自动保存在本地目录，下次打开 Stardust 即可一键「打开浏览器」继续使用，随时关闭或拖入新 `.nebula` 文件替换。
- **完整防泄露与指纹一致性**：
  - 内置定制 **Fingerprint-Chromium `158.0.8127.36`**、三端离线字体包及 **Xray / Mihomo** 双代理核心（`127.0.0.1` 独享 SOCKS5、`blackhole` 兜底、`AsIs` 防泄露）。
  - 完整继承 `v1.4.1` 跨机指纹一致性能力：锁定通用字体映射、`--force-device-scale-factor` DPI 对齐、解耦 `48 kHz` 音频采样率、高刷屏自适应 `60 Hz` rAF 节流、可选 `strict_software_raster`（Windows 微软原生 D3D11 WARP、Linux SwiftShader + 软件合成，自动安全清理 GPU 着色器缓存）。
  - 若 `.nebula` 未附带代理节点，必须经用户显式确认才允许本机直连打开。
- **100% 离线原生桌面窗口**：零本地 HTTP 管理端口（`http_server=False`），界面零外部网络请求，支持浅色/深色与中英切换。

---

## 安装包下载（`v1.0.0`）

前往 **[GitHub Releases (`v1.0.0`)](https://github.com/sum2yang/aether-stardust/releases/tag/v1.0.0)** 或直接下载：

| 操作系统与架构 | 下载直链 | 大小 |
| :--- | :--- | ---: |
| **Windows x64（安装版，推荐）** | [Aether-Stardust-Setup-1.0.0-x64.exe](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-Setup-1.0.0-x64.exe) | 220 MB |
| **Windows x64（免安装便携版）** | [Aether-Stardust-v1.0.0-win-x64-portable.zip](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-win-x64-portable.zip) | 292 MB |
| **macOS Apple Silicon (`arm64`)** | [Aether-Stardust-v1.0.0-macos-arm64.dmg](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-macos-arm64.dmg) | 271 MB |
| **macOS Intel (`x86_64`)** | [Aether-Stardust-v1.0.0-macos-x86_64.dmg](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-macos-x86_64.dmg) | 287 MB |
| **Linux x64（便携版）** | [Aether-Stardust-v1.0.0-linux-x64.tar.gz](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-linux-x64.tar.gz) | 382 MB |
| **Linux ARM64（便携版）** | [Aether-Stardust-v1.0.0-linux-arm64.tar.gz](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/Aether-Stardust-v1.0.0-linux-arm64.tar.gz) | 471 MB |
| **SHA-256 校验清单** | [SHA256SUMS.txt](https://github.com/sum2yang/aether-stardust/releases/download/v1.0.0/SHA256SUMS.txt) | 1 KB |

### 首次运行说明

- **Windows**：运行安装版（可选勾选 `.nebula` 双击文件关联）或解压便携版运行 `Stardust.exe`。
- **macOS**：将 `Aether Stardust.app` 拖入 `/Applications`，首次如遇系统安全提示，在终端执行一次：
  ```bash
  xattr -cr "/Applications/Aether Stardust.app"
  ```
- **Linux**：解压 `.tar.gz` 后运行 `./aether-stardust`。
- **完整性校验**：`sha256sum -c SHA256SUMS.txt --ignore-missing`（Windows PowerShell：`Get-FileHash <文件名> -Algorithm SHA256`）。
