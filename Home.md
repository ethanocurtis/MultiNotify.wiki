# MultiNotify Wiki

Welcome to the **MultiNotify Wiki**, the official documentation for the self-hosted notification bot that monitors subreddits and automatically sends new posts (optionally filtered by flair) to Discord, Mattermost, Slack, and other services via webhooks — with optional Discord direct messages.

MultiNotify is lightweight, **fully Dockerized**, and supports management through `.env` configuration or in-bot commands.

---

## What Is MultiNotify?
MultiNotify is designed for communities, teams, and individuals who want to:
- **Monitor subreddits** for new posts automatically.
- **Filter posts by flair** (for more relevant notifications).
- **Send notifications** to multiple platforms: Discord, Mattermost, Slack, or any webhook-based system.
- **Optionally DM users in Discord** when new posts are found.
- **Easily configure settings** via `.env` or directly through bot commands.
- **Deploy easily with Docker**, ready to run out-of-the-box.

---

## Key Features
- Subreddit monitoring with **optional flair filtering**.
- Supports **Discord (channels + DMs)**, **Mattermost**, **Slack**, and any other webhook.
- Full `.env`-based configuration (or live updates with commands).
- Remembers posts even after restarts (no duplicate spam).
- Lightweight and easy to run on a VPS, Raspberry Pi, or any Docker host.
- Supports **multiple bots and webhooks** for different subreddits.

---

## Quick Links
- [Installation Guide](Installation.md)
- [Configuration Details](Configuration.md)
- [Commands & Usage](Commands.md)
- [Webhook & Platform Integrations](Integrations.md)
- [Docker Deployment](Docker.md)
- [Troubleshooting & FAQ](Troubleshooting.md)
- [Contributing](Contributing.md)

---
