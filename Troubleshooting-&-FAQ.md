# Troubleshooting & FAQ

Frequently asked questions and solutions for common setup issues when hosting or running Cillhub.

---

## 1. Setup & Installation Issues

### Q: I lost my Setup Code. How can I retrieve it?
**A**: If you haven't completed the first-run wizard, the setup code is stored in your `.env` file on the server. Run:
```sh
cd /opt/cillhub
grep CILLCORD_SETUP_CODE .env
```
If you need to generate a new setup code, edit `.env`, set `CILLCORD_SETUP_CODE=newcode123`, and restart the app with `docker compose restart app`.

### Q: Caddy fails to obtain an SSL certificate.
**A**: Let's Encrypt requires your domain name to resolve directly to your server:
1. Verify DNS: Run `dig +short chat.example.org` on your server and confirm the output matches your public server IP.
2. Ensure ports `80` and `443` are reachable from the public internet (not blocked by cloud provider security groups like AWS Security Groups, Hetzner Cloud Firewalls, or Oracle Cloud VCN ingress rules).
3. View Caddy logs:
   ```sh
   cd /opt/cillhub && docker compose logs caddy
   ```

---

## 2. Voice & Video Troubleshooting

### Q: Voice connects, but participants cannot hear each other ("RTC Connecting" or silent).
**A**: This is almost always caused by closed UDP media ports or misconfigured NAT:
1. **Check UDP Port**: Ensure port `50250/udp` (or your configured port) is open in your firewall:
   ```sh
   sudo ufw status
   sudo ufw allow 50250/udp
   ```
2. **Check Public IP**: If your server is behind NAT (AWS, GCP, home router), verify `CILLVOICE_PUBLIC_IP` in `/opt/cillhub/.env` matches your external IPv4 address. If it shows an internal IP (like `10.x.x.x` or `172.x.x.x`), update it to your public IP and restart:
   ```sh
   docker compose restart app
   ```

---

## 3. Updates & Maintenance

### Q: How do updates work?
**A**: Cillhub has an automatic updater sidecar container (`updater.mjs`).
* The updater polls the hub for cryptographically signed release manifests.
* When an update is accepted, it downloads the new Docker image, verifies its Ed25519 signature and SHA256 checksum, performs an automated database backup (`VACUUM INTO`), starts the new image, and performs a health check.
* If the health check fails, it automatically rolls back to the previous image snapshot.

### Q: How do I manually update?
**A**: To trigger an immediate manual update via Docker:
```sh
cd /opt/cillhub
docker compose pull app
docker compose up -d app
```

---

## 4. Resetting Admin Account / Password

### Q: I am locked out of the Instance Administrator account.
**A**: You can reset or create an admin user directly using the SQLite CLI:
```sh
cd /opt/cillhub
docker compose exec app sqlite3 /data/cillcord.sqlite "SELECT id, username, email, instance_admin FROM users;"
```
To grant instance administrator privileges to any user ID:
```sh
docker compose exec app sqlite3 /data/cillcord.sqlite "UPDATE users SET instance_admin = 1 WHERE id = 'YOUR_USER_ID';"
```
