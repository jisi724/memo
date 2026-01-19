# Self-Hosted Memos (NanoMemo)

This project runs [Memos](https://github.com/usememos/memos) (a Flomo alternative) on your local hardware (Mac Mini), exposed securely to the internet via Cloudflare Tunnel.

## 🚀 Quick Start (Local)

1. **Install Docker**: Ensure you have Docker Desktop or OrbStack installed.
2. **Setup Config**:
   ```bash
   cp .env.example .env
   # Edit .env and add your Cloudflare Tunnel Token (if you have one, or leave blank for local-only)
   ```
3. **Start**:
   ```bash
   docker-compose up -d
   ```
4. **Access**: Open [http://localhost:5230](http://localhost:5230)

## ☁️ Deployment (Mac Mini)

We use **GitHub** to sync this configuration to your Mac Mini.

1. **Push Code** (Local):
   ```bash
   git add .
   git commit -m "update config"
   git push
   ```
2. **Pull on Mini**:
   ```bash
   cd ~/Projects/memo
   git pull
   # Create .env with your Real Tunnel Token if not exists
   docker compose up -d
   ```

## 🔄 Maintenance & Updates

To update Memos to the latest version or apply config changes:

```bash
# On Mac Mini
cd ~/Projects/memo
git pull                 # Get latest config
docker compose pull      # Download latest Memos image
docker compose up -d     # Restart containers (only if changed)
```

## ⚡ Optimization Note
This setup forces Cloudflare Tunnel to use the **HTTP2** protocol (`--protocol http2`). This is crucial for stability in China, as the default QUIC protocol is often throttled.

## 🛠 Features

- **Privacy First**: All data stored locally in `./memos_data`.
- **Secure Access**: Cloudflare Tunnel encryption (no open ports).
- **Auto-Restart**: Services revive after reboot.

## 📂 Project Structure

- `docker-compose.yml`: Service definition (Memos + Cloudflared).
- `memos_data/`: Database and uploaded files (Gitignored).
- `.env`: Secrets (Gitignored).
