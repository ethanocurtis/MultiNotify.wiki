# MultiNotify Wiki

Welcome to the **MultiNotify Wiki** — the comprehensive documentation for the MultiNotify notification bot.

This bot polls Reddit for new posts in a specified subreddit, optionally filters by flair, and sends notifications to:
- A **Discord channel via webhook, slack and others.**
- **Direct messages (DMs) to configured users**
- Or both

It is **fully configurable at runtime** via `.env` and Discord commands, and runs as a **Docker container** for easy deployment.

---

## Key Features
- Monitors a single subreddit (configurable live).
- Filters posts by allowed flairs (or sends all posts if none set).
- Sends notifications to a Discord webhook (with rich embeds).
- Optionally sends DMs to a configurable list of Discord users.
- Dynamic configuration updates via Discord commands.
- Writes changes to `.env` so they persist after restarts.
- Polls Reddit at a set interval and remembers posted IDs to avoid duplicates.
- Debug mode for testing (stops after one loop).

---

## Quick Links
- [Installation Guide](Installation.md)
- [Configuration Details](Configuration.md)
- [Commands & Usage](Commands.md)
- [How It Works (Internal Flow)](HowItWorks.md)
- [Webhook & Platform Integrations](Integrations.md)
- [Docker Deployment](Docker.md)
- [Troubleshooting & FAQ](Troubleshooting.md)
- [Contributing](Contributing.md)

---
