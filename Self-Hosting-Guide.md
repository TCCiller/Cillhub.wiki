# Self-Hosting Guide

Running your own Cillhub node allows you to control your server data, user accounts, and voice communications.

---

## Prerequisites

Before starting, ensure your server meets the following requirements:
* **Operating System**: Linux (Ubuntu 22.04+, Debian 12+, Rocky Linux 9+, or Arch Linux).
* **Hardware**:
  * Minimum: 1 vCPU, 1 GB RAM, 10 GB disk space (for up to 50 active users).
  * Recommended: 2+ vCPUs, 2+ GB RAM, 20 GB SSD storage.
* **Network & DNS**:
  * A public domain name with an `A` or `AAAA` record pointing to your server's IP (e.g., `chat.example.org`).
  * Ports open in your firewall:
    * `80/tcp` (HTTP & Let's Encrypt challenge)
    * `443/tcp` and `443/udp` (HTTPS & HTTP/3)
    * `50250/udp` (or your chosen UDP port for voice media)
* **Software**: Docker and Docker Compose v2 installed.

---

## Quick Installation

Download the release key, the installer and its signed checksum list, then run the installer only if the signature and checksum are good:

```sh
# 1. the release key from this repository, the installer and its signed checksum list (https only)
curl -fsSL --proto '=https' -o release-public-key.pem https://raw.githubusercontent.com/TCCiller/Cillhub/main/selfhost/release-public-key.pem
for f in install.sh SHA256SUMS SHA256SUMS.sig; do curl -fsSLO --proto '=https' "https://cillhub.cillerian.org/download/server/$f"; done
# 2. run nothing unless the signature and the installer's checksum are good
openssl pkeyutl -verify -rawin -pubin -inkey release-public-key.pem -in SHA256SUMS -sigfile SHA256SUMS.sig \
  && sha256sum -c --ignore-missing SHA256SUMS \
  && sh install.sh       # asks for hostname, mode, voice backend, UDP port; --help lists all flags
```

### What the installer does:
1. Checks dependencies (`docker`, `docker compose`, `curl`, `openssl 3`, `sha256sum`).
2. Downloads the SHA256 checksums and cryptographic Ed25519 signature from the hub, verifying authenticity against the release signing key.
3. Loads the official Docker image (`cillcord-node`).
4. Generates a secure, randomized `.env` configuration file (`chmod 600`) with high-entropy secrets.
5. Launches the stack via Docker Compose:
   * **`app`**: The Cillhub server running on loopback (`127.0.0.1:3000`).
   * **`updater`**: Automated update sidecar verifying cryptographic image signatures.
   * **`caddy`** (optional): Automatic TLS reverse proxy issuing Let's Encrypt certificates.
   * **`livekit`** (optional): Dedicated LiveKit WebRTC media server if selected.
6. Outputs the initial setup URL and 6-digit setup authorization code.

---

## Non-Interactive & Automated Installation

For scripted deployments (e.g., Ansible, Terraform, cloud-init), pass flags directly:

```sh
sh install.sh --yes \
  --hostname chat.example.org \
  --mode standalone \
  --voice cillvoice \
  --udp-port 50250 \
  --auto-update patch
```

### Available Flags

| Flag | Parameter | Description |
|---|---|---|
| `--hostname` | `NAME` | Public DNS FQDN (required with `--yes`) |
| `--mode` | `standalone` \| `connected` | Operating mode (`standalone` by default) |
| `--voice` | `cillvoice` \| `livekit` | Media backend (`cillvoice` built-in by default) |
| `--udp-port` | `PORT` | UDP port for voice media (default: `50250`) |
| `--public-ip` | `IP` | Public IPv4 address for voice routing |
| `--no-caddy` | - | Do not start bundled Caddy; use custom reverse proxy |
| `--http-port` | `PORT` | Local loopback port for upstream proxy (default: `3000`) |
| `--dir` | `PATH` | Installation target directory (default: `/opt/cillhub`) |
| `--auto-update` | `off` \| `patch` \| `all`| Automated updates mode (default: `off`) |

---

## Completing First-Run Setup

1. Open your browser and navigate to:
   ```
   https://chat.example.org/setup
   ```
2. Enter the **Setup Code** printed by the installer (also saved in `/opt/cillhub/.env` under `CILLCORD_SETUP_CODE`).
3. Set up the initial Instance Administrator account:
   * Email and username.
   * Password (at least 8 characters).
   * Two-Factor Authentication (2FA) setup with your authenticator app (required for instance admins).
4. Configure instance branding: server name, MOTD, registration policy (open, invite-only, or closed).

---

## Address, email and captcha

Since 7.10 these settings are in the web app under **Admin → Instance Settings**.

* **Address**: the public address of your server, for example `https://chat.example.org`. It takes the place of `CILLCORD_PUBLIC_URL` from `.env`. Point the DNS record of the new name at your server before you save; the old address keeps working. Installs from before 7.10 run `install.sh` again first (it keeps your `.env` and data): that brings the new Caddyfile, and without it the bundled Caddy gets no certificate for the new name. Passkeys are tied to the address they were created on and only work there.
* **Email (SMTP)**: server, port, encryption (STARTTLS, TLS or none), user name, password and sender, for example `Cillhub <no-reply@example.org>`. **Send test mail** sends a mail to your own account. "Forgot password?" appears on the login page once SMTP and an address are both set (the address from this page or `CILLCORD_PUBLIC_URL`).
* **Captcha**: reCAPTCHA v2 with the checkbox. Create the keys for your domain at [google.com/recaptcha/admin](https://www.google.com/recaptcha/admin), then enter the site key and the secret key. The captcha is asked at sign-up and at password reset.

The SMTP password and the secret key are not shown again after saving; leave the field empty to keep them, or use **Remove**.

---

## Managing Your Node

All management commands are run from the installation directory (default: `/opt/cillhub`):

```sh
cd /opt/cillhub

# View running container status
docker compose ps

# View live application logs
docker compose logs -f app

# Stop the server
docker compose down

# Restart the server
docker compose restart app
```

---

## Backup and Restore

Cillhub stores all persistent data inside `/opt/cillhub/data/`:
* SQLite Database: `cillcord.sqlite`
* Uploaded files & avatars: `files/`
* Security keys & link credentials: `federation.key`

To perform a clean backup while the server is running, use SQLite's safe vacuum:

```sh
# Perform online backup
docker compose exec app sqlite3 /data/cillcord.sqlite "VACUUM INTO '/data/backup.sqlite'"

# Archive data directory
tar -czf /backup/cillhub-$(date +%F).tar.gz -C /opt/cillhub data .env
```
