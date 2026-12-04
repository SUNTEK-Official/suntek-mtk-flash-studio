<div align="center">
  <a href="https://www.suntekai.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png">
      <img alt="SUNTEK Technology Co., Ltd." src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png" height="44">
    </picture>
  </a>

  <h1>SUNTEK MTK Flash Studio (macOS &amp; Windows)</h1>

  <p>
    <strong>Official macOS &amp; Windows Firmware Flashing &amp; Device Servicing Release for SUNTEK MediaTek Terminals (including SM6)</strong> &middot; <em>Enjoy Smarter Service</em><br>
    Includes the self-contained Universal 2 (<code>Apple Silicon</code> + <code>Intel</code>) macOS Studio app and the official Windows SP Flash Tool package by <strong>SUNTEK Technology Co., Ltd.</strong>
  </p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Commercial_Utility-172A88?style=for-the-badge" alt="License"></a>
    <a href="https://github.com/SUNTEK-Official/suntek-mtk-flash-studio/releases"><img src="https://img.shields.io/github/v/release/SUNTEK-Official/suntek-mtk-flash-studio?style=for-the-badge&color=F39800&label=Release" alt="Latest Release"></a>
    <img src="https://img.shields.io/badge/macOS-12.0%2B_Universal_2_(Notarized)-2563EB?style=for-the-badge" alt="macOS Universal 2">
    <img src="https://img.shields.io/badge/Windows-10_%2F_11_(Included_in_Release)-0078D4?style=for-the-badge" alt="Windows Included in Release">
    <img src="https://img.shields.io/badge/Languages-14_Languages-18339F?style=for-the-badge" alt="14 Supported Languages">
    <a href="mailto:support@suntekai.com"><img src="https://img.shields.io/badge/Support-support%40suntekai.com-0B1437?style=for-the-badge" alt="Support"></a>
  </p>

  <p>
    <a href="#overview--guided-workflow">Overview</a> &nbsp;&bull;&nbsp;
    <a href="#key-features">Features</a> &nbsp;&bull;&nbsp;
    <a href="#official-downloads--sha-256-verification">Downloads</a> &nbsp;&bull;&nbsp;
    <a href="#quick-start-guide">Quick Start</a> &nbsp;&bull;&nbsp;
    <a href="#troubleshooting--faq">FAQ</a> &nbsp;&bull;&nbsp;
    <a href="#support">Support</a>
  </p>

  <img src="https://raw.githubusercontent.com/SUNTEK-Official/suntek-sdk-sm6/main/assets/banner-sm6.webp" alt="SUNTEK SM6 Smart POS Terminal" width="100%">
</div>

> [!IMPORTANT]
> **Both macOS and Windows Tools Are Bundled in Every Release**: Each [**GitHub Release**](https://github.com/SUNTEK-Official/suntek-mtk-flash-studio/releases/latest) distributes **both** the Developer-ID signed &amp; Apple-Notarized macOS Universal 2 installer (`.dmg`) **and** the Windows SP Flash Tool package (`.zip`), verified together in `SHA256SUMS.txt`.

---

## Overview & Guided Workflow

**SUNTEK MTK Flash Studio** (formerly *SUNTEK SM6 Flash Wizard*) is the official macOS desktop service workstation for upgrading, restoring, managing, and verifying **SUNTEK MediaTek commercial terminals**, with full out-of-the-box support for **SUNTEK SM6** (`MT6768` / `MT8786`) handheld Smart POS terminals over USB and LAN ADB, paired with the official Windows SP Flash Tool release archive for Windows workstations. Designed for field engineers, distributors, and service centers, the macOS edition bundles all required runtime components inside a signed &amp; Apple-notarized `.app` installer with zero Homebrew or driver setup required.

```mermaid
flowchart LR
    S1["1. Environment Check & USB Conflict Cleanup"] --> S2["2. Official Firmware Validation (SM6 / MTK)"]
    S2 --> S3["3. Read-Only Device Compatibility Check"]
    S3 --> S4["4. Protected High-Speed USB Flashing"]
    S4 --> S5["5. Post-Flash Boot Check & Device Manager"]
```

> [!NOTE]
> Application source code and proprietary servicing tools are the intellectual property of **SUNTEK Technology Co., Ltd.** This public repository hosts official documentation and SHA-256 verified macOS `.dmg` and Windows `.zip` packages distributed exclusively via [**GitHub Releases**](https://github.com/SUNTEK-Official/suntek-mtk-flash-studio/releases).

---

## Key Features

- **Native Universal 2 macOS Application**: Supports both **Apple Silicon** and **Intel** (`x86_64`) Macs running **macOS 12.0 (Monterey)** or newer, signed with an Apple Developer ID certificate.
- **Zero-Install Self-Contained Runtime**: All runtime engines (`Python 3.12` + `libusb` + `mtkclient` + `adb`), USB userspace drivers, and post-flash verification tools are embedded inside the application bundle.
- **14 Built-in Languages (Auto-Detect & Live Switching)**: Automatically follows the macOS system language or switches live from the sidebar globe menu or **Settings** (`Cmd + ,`) across **14 languages**:
  - `English` (`en`), `Simplified Chinese` (`zh-Hans`), `Traditional Chinese` (`zh-Hant`), `Spanish` (`es`), `French` (`fr`), `German` (`de`), `Russian` (`ru`), `Portuguese` (`pt`), `Italian` (`it`), `Romanian` (`ro`), `Turkish` (`tr`), `Polish` (`pl`), `Dutch` (`nl`), and `Indonesian` (`id`).
- **Pre-Flash USB Conflict Detector**: Detects background apps that commonly hijack POS USB ports (`Android Studio`, `Parallels Desktop`, `VMware`, `VirtualBox`, `Android File Transfer`, `scrcpy`, `hdc`, `adb`) and offers one-click cleanup.
- **Strict Hardware & Firmware Safety Guards**:
  - Validates official SUNTEK MediaTek / **SM6** factory firmware packages offline (automatically rejecting incompatible files or OTA archives), checks for pre-flash file modifications, and supports optional **MD5 `.txt` / `.md5` integrity verification**.
  - Performs a mandatory read-only device compatibility check, **eMMC storage lifecycle check**, and **USB link speed diagnostic** before unlocking firmware writes.
  - Hard-locks 25 critical calibration/security partitions (`nvram`, `nvdata`, `nvcfg`, `protect1/2`, `persist`, `seccfg`, `proinfo`, `frp`, etc.) across both **Upgrade System (Keep Data · Recommended)** and **Factory Reset / Clean Reinstall** modes.
- **Built-in ADB Device Manager & LAN Discovery**: Manage customer APKs, browse/transfer device files, capture screenshots/logcat, discover wireless ADB devices automatically via **macOS Bonjour (`dnssd`) & LAN scan**, and trigger 1-click power-off to enter Preloader/BROM flashing mode.
- **High-Speed Flashing, History & Engineering Tools**: Displays overall component fraction (`X/N`), transfer speed, and ETA, plus operation history records, a session-locked engineering diagnostics view, and an interactive **15-Second Power Reset Guide**.
- **Advanced Service Options**: Collapsed **Advanced Options** in **Settings** (`Cmd + ,`) allow enabling strict per-packet USB checksum verification for cable troubleshooting or loading a validated custom MediaTek Download Agent (`.bin`).

---

## What's New in v2.2.0

- **Apple Notarization & Gatekeeper Ready**: macOS `.app` and `.dmg` builds are Developer-ID signed, Apple-notarized, and stapled for seamless Gatekeeper verification.
- **Built-in Release Update Notification**: Checks GitHub Releases automatically on launch (with 6-hour caching and manual check in **Settings** / **About**) and displays a clickable bottom-left prompt in the sidebar whenever a newer release is available.
- **Unified macOS + Windows Release Bundle**: Every GitHub Release now ships **both** `SUNTEK-MTK-Flash-Studio-<version>.dmg` (macOS Universal 2) and `SUNTEK-MTK-SP-Flash-Tool-v5.2444.00-Windows.zip` (Windows 10/11) with unified `SHA256SUMS.txt`.
- **Reliability & Safety Hardening**: Strict storage format-failure detection, fail-closed oversized raw writes and MD5/directory pre-flash re-verification, mandatory hardware compatibility enforcement before flashing, improved ADB shutdown/path/pipe stability, and multi-window safety refinements.

---

## Official Downloads & SHA-256 Verification

<table>
  <tr>
    <td align="center" width="32%">
      <a href="https://www.suntekai.com/products/suntek-handheld-pos-terminal-sm6/">
        <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/prod-sm6.webp" alt="SUNTEK SM6 Smart POS" height="145">
      </a>
    </td>
    <td>
      <h3>SUNTEK MTK Flash Studio v2.2.0 (macOS &amp; Windows)</h3>
      <p>Download both platform packages and the unified checksum manifest directly from the <a href="https://github.com/SUNTEK-Official/suntek-mtk-flash-studio/releases/latest"><b>Latest GitHub Release</b></a>.</p>
      <table>
        <thead>
          <tr>
            <th>Asset Filename</th>
            <th>Platform</th>
            <th>Contents</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><code>SUNTEK-MTK-Flash-Studio-2.2.0.dmg</code></td>
            <td>macOS 12.0+ (Apple Silicon &amp; Intel)</td>
            <td>Signed &amp; Apple-Notarized <b>SUNTEK MTK Flash Studio.app</b></td>
          </tr>
          <tr>
            <td><code>SUNTEK-MTK-SP-Flash-Tool-v5.2444.00-Windows.zip</code></td>
            <td>Windows 10 / 11 (x64 &amp; x86)</td>
            <td>Official MTK SP Flash Tool v5.2444.00 &amp; Download Agents</td>
          </tr>
          <tr>
            <td><code>SHA256SUMS.txt</code></td>
            <td>macOS &amp; Windows</td>
            <td>Unified SHA-256 checksum manifest for both packages</td>
          </tr>
        </tbody>
      </table>
    </td>
  </tr>
</table>

Always verify downloaded package checksums against `SHA256SUMS.txt` before installation:

```bash
# macOS Terminal
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows PowerShell
Get-FileHash .\SUNTEK-MTK-SP-Flash-Tool-v5.2444.00-Windows.zip -Algorithm SHA256
```

### macOS Installation

1. Double-click `SUNTEK-MTK-Flash-Studio-2.2.0.dmg` to mount the disk image.
2. Drag **SUNTEK MTK Flash Studio.app** into your **Applications** folder.
3. Launch **SUNTEK MTK Flash Studio** from **Applications** (the interface automatically matches your macOS system language, or use the sidebar globe menu / gear icon to choose any of the 14 built-in languages).

### Windows Installation

1. Download `SUNTEK-MTK-SP-Flash-Tool-v5.2444.00-Windows.zip` and verify its SHA-256 hash.
2. Extract the `.zip` archive completely to a local folder (do **not** launch executables directly inside Windows compressed folder preview).
3. Launch `flash_tool.exe` as Administrator when flashing MediaTek terminals.

---

## Quick Start Guide

1. **Step 1 — Environment Check**: Confirm bundled components pass self-check and close any USB-holding tools (`Android Studio`, `Parallels`, `VMware`, `Android File Transfer`, `scrcpy`). Plug the USB cable directly into a Mac port rather than an unpowered USB hub.
2. **Step 2 — Select Firmware & Mode**: Drag and drop your official SUNTEK MediaTek / SM6 factory firmware `.zip` (or extracted folder). Choose **Upgrade System (Keep Data)** or **Factory Reset / Clean Reinstall**.
3. **Step 3 — Read-Only Compatibility Check**:
   - Unplug USB from the POS and confirm the screen stays off for at least 5 seconds.
   - Click the blue **Wait & Check Device Compatibility (Read-Only)** button **first**.
   - Without holding any buttons on the POS, plug the USB cable into your Mac.
   - When the check succeeds, **unplug the USB cable** so the POS powers off completely.
4. **Step 4 — Prepare & Flash**: Run **Prepare Files**, optionally inspect **Preview Plan**, then click **Start Wire Flash**, confirm `FLASH-MTK` **before** plugging in the powered-off POS, and wait until writing finishes (`100%`). Do **not** unplug USB or sleep your Mac during writing.
5. **Step 5 — Boot & Post-Flash Verification**: Unplug the USB cable, press the Power button briefly to boot into Android (first boot takes 1–3 minutes), enable **USB Debugging** if desired, and run **Verify Booted POS** to confirm system integrity and cellular baseband health.

---

## Troubleshooting & FAQ

<details>
<summary><b>The POS only shows a charging battery icon or does not respond when plugged in</b></summary>
<p>Ensure you click the blue/red wait button on Mac <b>before</b> connecting USB, and verify the POS was unplugged and completely powered off for at least 5 seconds. If it still enters charging mode, unplug the cable, hold <b>Vol-</b> (or both <b>Vol+ &amp; Vol-</b>), and reconnect USB while the studio is waiting.</p>
</details>

<details>
<summary><b>The POS screen stays black after an interrupted connection</b></summary>
<p>Unplug the USB cable first (critical so USB power does not keep the power controller latched), click <b>15s Reset</b> in the top toolbar, hold the POS <b>Power</b> button continuously for 15 seconds, pause 1 second, and press Power normally to boot or retry flashing.</p>
</details>

<details>
<summary><b>Why did the studio block my device or firmware package?</b></summary>
<p>For hardware safety, SUNTEK MTK Flash Studio enforces strict read-only device and firmware compatibility checks. OTA update archives, mismatched models, or locked/custom configurations are blocked before any write occurs. Contact SUNTEK Support for the matching factory package.</p>
</details>

<details>
<summary><b>macOS asks to confirm opening an app downloaded from the Internet</b></summary>
<p>Always verify the `.dmg` with `shasum -a 256 -c SHA256SUMS.txt`. The application and `.dmg` are Developer-ID signed, Apple-notarized, and stapled; copy **SUNTEK MTK Flash Studio.app** to **Applications** and confirm **Open** on first launch.</p>
</details>

---

## Support

- **Technical Support & Service**: [support@suntekai.com](mailto:support@suntekai.com)
- **Official Website**: [www.suntekai.com](https://www.suntekai.com)

---

<div align="center">
  <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-about-factory.webp" alt="SUNTEK Smart Manufacturing Facility" width="100%">
  <br><br>
  <strong>SUNTEK Technology Co., Ltd.</strong> &mdash; <em>Smart Commercial Terminal Hardware Manufacturer Since 2010</em><br>
  <sub>80+ Export Countries &middot; 5,000,000+ Terminals Shipped &middot; ISO 9001 / ISO 27001 / CE / RoHS</sub>
</div>
