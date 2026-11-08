# Voice & Media Setup

Cillhub supports real-time voice channels, video streaming, and low-latency screen sharing. It provides two distinct media backends: **cillvoice** (built-in SFU) and **LiveKit** (external WebRTC media server).

---

## Backend Comparison

| Feature | cillvoice (Built-in SFU) | LiveKit SFU |
|---|---|---|
| **Installation** | Zero dependencies, built into Node.js | Additional Docker container |
| **Protocol** | WebRTC (DTLS, SRTP, ICE) | WebRTC (Pion WebRTC) |
| **Resource Usage** | Extremely low (~20-40 MB RAM) | Moderate (~80-150 MB RAM) |
| **Simulcast & SVC** | Supported | Supported |
| **Ideal For** | 1 to 50 active voice users per server | Large communities, 100+ concurrent voice users |

---

## 1. Setting up cillvoice (Recommended Default)

`cillvoice` is an integrated Selective Forwarding Unit (SFU) written in standard Node.js using native crypto and UDP sockets.

### Configuration in `.env`:
```env
VOICE_BACKEND=cillvoice
CILLVOICE_UDP_PORT=50250
CILLVOICE_PUBLIC_IP=198.51.100.42
CILLVOICE_BIND_IP=0.0.0.0
```

### Firewall & NAT Requirements:
* Open UDP port `50250` (or your configured port) on your host firewall:
  ```sh
  sudo ufw allow 50250/udp
  ```
* If your server is behind NAT (AWS EC2, Google Cloud VPC, Hetzner Cloud NAT, or home router):
  * `CILLVOICE_PUBLIC_IP` **must** be set to your public external IPv4 address.
  * In your router/firewall, forward UDP port `50250` directly to your local server IP.

---

## 2. Setting up LiveKit

LiveKit is an enterprise WebRTC media server suited for high concurrency and heavy multi-person video streaming.

### Configuration in `.env`:
```env
COMPOSE_PROFILES=caddy,livekit
VOICE_BACKEND=livekit
LIVEKIT_URL=http://livekit:7880
LIVEKIT_PUBLIC_URL=wss://chat.example.org/livekit
LIVEKIT_API_KEY=APIxxxxxxxxxxxx
LIVEKIT_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

When LiveKit is enabled in `COMPOSE_PROFILES`:
* The LiveKit server runs on the internal Docker network.
* Caddy automatically routes WebSocket connections on `/livekit` directly to the LiveKit container.
* WebRTC media ports (`50000-50100/udp` by default for LiveKit) must be forwarded if using custom port configurations.

---

## Screen Sharing & Audio Settings

### Screen Sharing
* Supports 720p, 1080p, and Source resolution at up to 60 FPS.
* Automatically adjusts bitrate and frame rate based on real-time RTCP receiver feedback and bandwidth estimation.
* On the Desktop client, system audio capture is supported during application or screen sharing.

### Local Audio Processing (DSP)
The Native Desktop app contains an onboard DSP audio pipeline:
* **RNNoise**: Neural network speech enhancement and ambient noise suppression.
* **Acoustic Echo Cancellation (AEC)**: Prevents speaker bleed into your microphone.
* **Automatic Gain Control (AGC)**: Normalizes voice volume across quiet and loud speakers.
* **Noise Gate & Ducking**: Automatically attenuates background audio and game volume while participants speak.
