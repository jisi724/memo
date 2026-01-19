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

1. **Push Code**:
   ```bash
   git init
   git add .
   git commit -m "Initial config"
   # git remote add origin <your-repo-url>
   # git push -u origin main
   ```
2. **Pull on Mini**:
   - Clone the repo.
   - Create `.env` with your **Real Tunnel Token**.
   - Run `docker-compose up -d`.

## 🛠 Features

- **Privacy First**: All data stored locally in `./memos_data`.
- **Secure Access**: Cloudflare Tunnel encryption (no open ports).
- **Auto-Restart**: Services revive after reboot.

## 📂 Project Structure

- `docker-compose.yml`: Service definition.
- `memos_data/`: Database and uploaded files (Gitignored).
- `.env`: Secrets (Gitignored).
