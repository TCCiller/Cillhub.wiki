# Desktop App

The Cillhub Desktop client is a high-performance native application designed for Windows and Linux.

---

## Downloads

Official desktop builds are published on the download mirror:
* **Windows**: [Cillhub-Rust-Setup-2.2.1.exe](https://cillhub.cillerian.org/download/desktop/Cillhub-Rust-Setup-2.2.1.exe)
* **Linux**: `.AppImage` and `.tar.gz` packages available on the download portal.

---

## Native Rust Architecture (`desktop-rust`)

The desktop app is engineered with Rust and Tauri 2 to minimize memory footprint and provide instant startup:

* **Lightweight Memory Usage**: Consumes significantly less RAM than standard Electron applications (~60-90 MB vs 300+ MB).
* **Hardware Accelerated**: Leverages the system's native WebView2 on Windows and WebKitGTK on Linux.
* **Auto-Approved Permissions**: Media permissions (microphone, webcam, screen capture, notifications) are pre-approved at the runtime level so users never see browser permission prompts.
* **Windows Integration**:
  * Registers directly with Windows Search indexing (`System.AppUserModel.ID`).
  * Supports native Windows Toast Notifications with interactive actions.
  * System tray minimization and background audio persistence.

---

## Features

### 1. Audio DSP & Noise Studio
* **RNNoise Neural Suppression**: Filters out keyboard clatter, mechanical clicks, and background fans.
* **Acoustic Echo Cancellation (AEC)**: Prevents feedback loops without wearing headphones.
* **Auto Gain Control (AGC)**: Balances varying microphone volumes.
* **Noise Studio**: Live visual spectrum analyzer and audio monitor allowing you to test and tweak voice levels in real time.

### 2. Picture-in-Picture (PiP) Voice Overlay
* Keeps active video participants, screen shares, and speaking indicators floating on top of your games or work applications.
* Draggable, resizable, and semi-transparent.

### 3. Game Activity Tracking
* Integrates with local game status detection (including Riot Games League of Legends LCU client status, active Steam games, and custom process trackers).
* Displays your current gaming status, game duration, and party size on your Cillhub profile.

---

## Building from Source

To compile the native Rust desktop client from source:

```sh
cd desktop-rust

# Prerequisites: Rust toolchain (cargo, rustc), WebView2 (Windows) or libwebkit2gtk-4.1-dev (Linux)
cargo build --release --features gui

# To cross-compile for Windows MSVC from Linux:
cargo xwin build --release --target x86_64-pc-windows-msvc --features gui
```
