# Installation Guide

This page will guide you through setting up **MultiNotify** from scratch.

---

## Prerequisites
- A machine running Linux, macOS, or Windows (Docker installed).
- A **Discord bot token** (for sending messages to channels and DMs).
- A **Reddit API key** (to read posts from subreddits).
- (Optional) Webhook URLs for Discord, Mattermost, Slack, etc.

---

## 1. Clone the Repository
```bash
git clone https://github.com/ethanocurtis/MultiNotify.git
cd MultiNotify
```

---

## 2. Create a Reddit App
1. Go to [Reddit Apps](https://www.reddit.com/prefs/apps).
2. Create a new "script" app.
3. Copy the `client_id` and `client_secret`.

---

## 3. Configure the `.env` File
Copy the example `.env`:
```bash
cp .env.example .env
```
Edit it with your details:
```ini
DISCORD_TOKEN=your_bot_token_here
REDDIT_CLIENT_ID=your_id
REDDIT_CLIENT_SECRET=your_secret
SUBREDDITS=example1,example2
WEBHOOK_URL=https://your.webhook.url
```

More details: [Configuration](Configuration.md).

---

## 4. Start with Docker
```bash
docker compose up -d
```

The bot will now start monitoring your configured subreddits.

---
