# Welcome to the Cillhub Documentation Wiki

**Cillhub** is a modern, self-hostable community platform designed for high-performance communication, privacy, and full data sovereignty. It provides text channels, voice and video channels with low-latency media, stage and forum discussions, role hierarchies, thread discussions, polls, custom server emoji, and a sandboxed module engine.

---

## Key Highlights

- **Multi-Platform Support**:
  - **Web Client**: Built with React 19, TypeScript, and Vite.
  - **Native Desktop App**: Built with Rust, Tauri 2, hardware-accelerated WebView, local DSP audio processing (RNNoise suppression, AGC, gate), and game activity detection.
  - **Native Android App**: Kotlin and Jetpack Compose with background notifications, call integration, and media streaming.
- **Dual Voice Backends**:
  - **cillvoice**: A built-in pure Node.js SFU with DTLS, SRTP, ICE, simulcast, and congestion control (zero external dependencies).
  - **LiveKit**: Enterprise-scale WebRTC media SFU.
- **Federated Linked Mode**:
  - Nodes can operate in complete standalone isolation or link to the central **Cillhub Network Hub** (`https://cillhub.cillerian.org`) for unified identity, discovery, and global directory listing.
- **Extensible Module Ecosystem**:
  - Secure JavaScript server modules execute inside a sandboxed WebAssembly QuickJS-ng engine with granular, admin-approved capabilities.
- **Privacy & Clean Design**:
  - Uses a single SQLite database file per node; zero telemetry exfiltration, scrypt password hashing, and no external trackers.

---

## Documentation Sections

1. **[Self-Hosting Guide](Self-Hosting-Guide)**: Prerequisites, automated installation script, Docker Compose stack, reverse proxies, and firewall configuration.
2. **[Voice & Media Setup](Voice-&-Media-Setup)**: Configuring the built-in `cillvoice` SFU vs. LiveKit, UDP port routing, and STUN/TURN traversal.
3. **[Federation & Linked Mode](Federation-&-Linked-Mode)**: Linking your node to the hub, identity federation, PKCE authorization flow, and cryptographic node verification.
4. **[Desktop App](Desktop-App)**: Installing the native Rust desktop client, configuring audio noise suppression, PiP mode, and notifications.
5. **[Android App](Android-App)**: Compiling and configuring the native Android app, gateway push service, and background battery optimization.
6. **[Module Development](Module-Development)**: Building custom bot commands, server widgets, webhooks, and UI panels with the Cillhub Module SDK.
7. **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)**: Solutions to common setup issues, SSL certificate errors, database recovery, and update management.
