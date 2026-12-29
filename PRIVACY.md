# Privacy Policy — StudioLink

**Effective Date:** 29 December 2026  
**Publisher:** Modern Apex Group LTD  
**Registered Office:** 71-75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom  
**Contact:** `support@modernapexgroup.com`

## 1. Zero Data Collection & Zero Tracking
StudioLink (both the Android app and the Android Studio plugin) is built to operate **100% locally** on your own devices and network:
- **No user accounts** or cloud sign-in.
- **No analytics, telemetry, crash reporting SDKs, or advertising SDKs.**
- **No cloud servers operated by Modern Apex Group LTD** receive your source code, terminal commands, Logcat output, or AI prompts.

## 2. How StudioLink Communicates
- **Local Wi-Fi TLS:** Your phone connects directly to Android Studio on your PC over certificate-pinned TLS WebSockets (`wss://`).
- **Optional Custom WSS Tunnel:** If you configure your own Tailscale, Cloudflare Tunnel, or VPN endpoint, traffic flows solely over the tunnel you control.
- **Optional PC-Local AI Assistant:** AI prompts are executed strictly on your PC using your own local CLI agent or API key stored locally in `~/.studiolink/settings.json`. Modern Apex Group LTD never sees or proxies your prompts or API keys.

## 3. Permissions Used (Android App)
- **`CAMERA`:** Used solely on-device to scan the 60-second local pairing QR code in Android Studio. Images never leave your device.
- **`ACCESS_LOCAL_NETWORK` / `INTERNET` / `ACCESS_NETWORK_STATE`:** Used strictly to connect to Android Studio over your local Wi-Fi or configured tunnel.
- **`POST_NOTIFICATIONS`:** Used solely for optional local Gradle build & test completion alerts.

## 4. UK GDPR & Contact
Because Modern Apex Group LTD collects no personal data through StudioLink, there is no cloud account data to export or erase. You can clear all locally stored workstation tokens at any time by removing paired PCs in the app or uninstalling it.

If you email `support@modernapexgroup.com` or submit a GitHub Issue, we process only the information you provide to respond to your enquiry under UK GDPR (governed by the laws of England & Wales).
