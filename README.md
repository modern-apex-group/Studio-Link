# StudioLink — Android Studio Companion for Android

**100% Free Forever • Local Wi-Fi TLS • Zero Cloud Accounts • Zero Tracking**

StudioLink connects your Android phone or tablet directly to **Android Studio** on your PC over certificate-pinned local Wi-Fi TLS (or your own custom `wss://` tunnel). No cloud accounts, no subscriptions, no ads, and no telemetry — ever.

<p align="center">
  <a href="assets/studiolink-github-demo-720p.mp4">
    <img src="assets/studiolink-github-preview.gif" alt="StudioLink Demo Preview" width="800" />
  </a>
</p>

<p align="center">
  ▶ <a href="assets/studiolink-github-demo-720p.mp4"><strong>Watch 720p Demo Video (MP4)</strong></a> &nbsp;•&nbsp; 🌐 <a href="https://modernapexgroup.com/studiolink"><strong>Full HD Walkthrough & Website</strong></a>
</p>

---

## Key Features

- **Code & Project Explorer** — Browse project folders, fuzzy-search files, view open IDE tabs, and edit live Android Studio buffers with full `Ctrl+Z` undo.
- **Live Interactive Terminal** — Run shell, `git`, `adb`, `npm`, or Gradle commands inside your active project root with streaming stdout/stderr, quick-command chips, history, and `Ctrl+C` cancel.
- **Gradle Builds & Completion Alerts** — Trigger builds and unit tests with real-time streaming output and local Android notifications (sound & vibration) when builds finish.
- **Problems & 1-Tap "Fix with AI"** — Inspect live IDE errors/warnings and Logcat crashes, then send them straight to your PC-local AI assistant with 1 tap.
- **Git Diff, Stage, Commit & Branch Switching** — Review colour-coded unified diffs, stage/unstage files, commit, and switch branches safely.
- **Live Logcat & Connected Devices** — Stream filtered Logcat from PC-attached devices/emulators, capture live screenshots, and send touch/navigation inputs.
- **PC-Local AI Coding Assistant** — Chat with your own local CLI agent (Antigravity CLI, Gemini CLI, Claude Code, Codex, Ollama, or any custom CLI) running strictly on your PC, with 1-tap `Ctrl+Z`-safe edit approval.
- **Adaptive Phone & Tablet/Foldable Layout** — Full-width phone workspace with a 5-tab Bottom Dock + All-Tools Sheet, and automatic **Dual-Pane Split View** on tablets and foldables (`>= 700dp`).
- **Custom `wss://` Tunnel Support** — Connect over Tailscale, Cloudflare Tunnel, or VPN using either pinned SHA-256 or standard trusted CA TLS.
- **Home Screen Glance Widget** — View live connection, active project, and build status right on your Android home screen.

---

## Quick Start (3 Steps)

### 1. Download the Latest Release
Go to **[Releases](../../releases/latest)** and download:
- `StudioLink Plugin.zip` (for Android Studio `2026.2+`)
- `StudioLink App-release.apk` (for Android `14+`)
- `SHA256SUMS.txt` *(optional — verify file integrity)*

### 2. Install the Plugin in Android Studio
1. Open **Android Studio** → **Settings** → **Plugins**.
2. Click the **Gear Icon** → **Install Plugin from Disk...**
3. Select `StudioLink Plugin.zip` and restart Android Studio.
4. Open the **StudioLink** tool window on the right-hand sidebar.

### 3. Install & Pair the Android App
1. Install `StudioLink App-release.apk` on your Android phone or tablet.
2. Open **StudioLink App** and tap **Scan QR Code**.
3. Scan the 60-second rotating QR code shown in Android Studio (both devices on the same Wi-Fi network, or configure a **WSS Tunnel** for Tailscale/VPN).

> **Windows Firewall Tip:** If your phone cannot reach your PC on first connect, allow Android Studio / Java through Windows Firewall on your **Private** network (the StudioLink plugin's **Connect** tab includes a 1-click copy command).

---

## Security & Privacy

- **IDE-Bound Lifecycle:** The local TLS server runs **only** while Android Studio is open and stops immediately when you close the IDE.
- **Zero-Trust Pairing:** 60-second single-use QR codes exchange a 256-bit device token (stored in hardware-backed `AndroidKeyStore` behind Biometric/PIN lock) + pinned TLS SHA-256 fingerprint.
- **Strict Project Sandbox:** File access is locked to your open/configured project roots; sensitive files (`local.properties`, `*.jks`, `*.keystore`, `.env*`, `google-services.json`, `.ssh`) are hard-blocked by default.
- **Read-Only Mode & Instant Kill Switch:** Lock StudioLink to read-only or revoke all paired devices in 1 click inside Android Studio.
- **Zero Data Collection:** No accounts, no Firebase/analytics SDKs, and no telemetry. See [PRIVACY.md](PRIVACY.md) for full details.

---

## Support & Bug Reports

- **Bug Reports / Feature Ideas:** Open an issue in **[GitHub Issues](../../issues)**.
- **Direct Support:** [modernapexgroup.com/contact](https://modernapexgroup.com/contact?topic=support&subject=StudioLink+Support) or `support@modernapexgroup.com`.

---

## Legal

Published by **Modern Apex Group LTD**  
71-75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom  
See [LICENSE](LICENSE) • [PRIVACY.md](PRIVACY.md) • [SECURITY.md](SECURITY.md)
