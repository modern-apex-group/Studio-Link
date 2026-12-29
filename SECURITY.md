# Security Policy — StudioLink

## Reporting a Vulnerability
If you discover a security issue in StudioLink (Android app or Android Studio plugin), please report it responsibly **before** opening a public issue:

- **Email:** `support@modernapexgroup.com` (Subject: `StudioLink Security Report`)
- **Publisher:** Modern Apex Group LTD (71-75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom)

We aim to acknowledge security reports within **2 working days**.

## Built-In Security Architecture
- **IDE-Bound Lifecycle:** The local bridge server runs only while Android Studio is open.
- **60-Second Rotating QR Pairing + Pinned TLS:** Leaf certificate SHA-256 pinning prevents MITM attacks on shared Wi-Fi.
- **Hardware-Backed Token Vault:** Paired device tokens are encrypted in `AndroidKeyStore` (AES-256-GCM) behind Biometric / Device PIN lock.
- **Project-Root Sandbox & Sensitive File Blocklist:** Canonical path validation blocks traversal outside project roots and hard-blocks `local.properties`, `*.jks`, `*.keystore`, `.env*`, `google-services.json`, and `.ssh`.
- **Read-Only Mode & 1-Click Kill Switch:** Available directly inside the Android Studio StudioLink panel.
