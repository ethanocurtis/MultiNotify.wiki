# Installation Guide

Follow these steps to set up **MultiNotify**.

---

## Requirements
- Docker and Docker Compose installed.
- A **Discord bot token** (for user DMs and in-server commands).
- A **Discord webhook URL** (for posting to channels).
- Reddit API credentials (client ID and secret).

---

## 1. Clone the Repository
```bash
git clone https://github.com/ethanocurtis/MultiNotify.git
cd MultiNotify
```

---

## 2. Set Up Reddit API
1. Visit [https://www.reddit.com/prefs/apps](https://www.reddit.com/prefs/apps).
2. Create a "script" app.
3. Record the `client_id` and `client_secret`.

---

## 3. Configure `.env`
Copy the sample file:
```bash
cp .env.example .env
```
Edit `.env` with your keys and options (see [Configuration](Configuration.md)).

Key example:
```ini
REDDIT_CLIENT_ID=abcd1234
REDDIT_CLIENT_SECRET=wxyz5678
DISCORD_BOT_TOKEN=xxxx
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
SUBREDDIT=selfhosted
CHECK_INTERVAL=300
POST_LIMIT=10
```

---

## 4. Launch the Bot
```bash
docker compose up -d
```

It will now poll Reddit and send notifications automatically.

Check logs:
```bash
docker logs multinotify
```
