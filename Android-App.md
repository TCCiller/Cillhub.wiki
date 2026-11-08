# Android App

The native Android app brings the full Cillhub community experience to mobile devices running Android 8.0+ (API level 26+).

---

## Download

* **APK Download**: Available directly from the server downloads page at `https://cillhub.cillerian.org/download/android/`.
* **In-App Self-Update**: The app checks the server for signed release updates and supports one-tap OTA updates.

---

## Architecture & Technology Stack

* **UI Framework**: 100% modern Jetpack Compose with Material 3 styling and dynamic Material You theme colors.
* **Networking**:
  * Ktor HTTP client with kotlinx.serialization for REST interactions.
  * Native WebSocket client with automatic exponential backoff reconnection.
* **Persistent Gateway Service**:
  * Background foreground service with battery-efficient heartbeat to maintain real-time notifications even when the app is minimized.
* **LiveKit WebRTC Integration**:
  * Hardware-accelerated video rendering and audio pipeline integration (Telecom subsystem for native call answering).

---

## Mobile Features

* **Push & Direct Notifications**:
  * Actionable notifications for new channel messages, mentions, and incoming voice calls.
  * Quick-reply directly from the Android notification shade.
* **Telecom & Incoming Calls**:
  * Rings the phone using the native Android Telecom incoming call interface (similar to regular cellular calls).
* **Multi-Instance Support**:
  * Ability to switch between the central hub and any number of independent self-hosted nodes.
* **Rich Media**:
  * Built-in GIF picker, image and video gallery viewer, file uploads, audio voice notes.

---

## Building from Source

Requirements: Android Studio (Ladybug or newer) or Android SDK command-line tools with JDK 17+.

```sh
cd android

# Build Debug APK
./gradlew assembleDebug

# Output APK location:
# android/app/build/outputs/apk/debug/app-debug.apk

# Run unit tests
./gradlew testDebugUnitTest
```
