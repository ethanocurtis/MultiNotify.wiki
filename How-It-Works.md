# How It Works (Internal Flow)

This page explains the **inner workings** of MultiNotify.

---

## Components
1. **Reddit API (PRAW)** – Used to fetch the latest posts from a subreddit.
2. **Discord Bot (discord.py)** – Runs with a command prefix `!` for configuration and DMs users.
3. **Webhook Handler** – Posts to a Discord webhook (or any webhook) with formatted payloads.

---

## Startup
1. Loads `.env` from `/app/.env`.
2. Initializes Reddit and Discord API clients.
3. Starts `reddit_loop()` as a background task.

---

## Reddit Polling Loop
- Runs every `CHECK_INTERVAL` seconds.
- Fetches up to `POST_LIMIT` newest posts.
- Filters by `ALLOWED_FLAIRS` if set.
- Skips posts already sent (tracked in `posted_ids`).
- Sends notifications via webhook (rich embed for Discord) and optionally DMs all configured users.

If `DEBUG=true`, the loop only runs once.

---

## Notifications
- **Discord Webhook:** Posts a JSON payload with an embed (title, URL, flair, snippet, author).
- **DMs:** Sends a simple text message to each `DISCORD_USER_ID`.

---

## Dynamic Updates
- Commands like `!setsubreddit` call `update_env_var()` to edit `.env`.
- `reload_env()` reloads `.env` into live variables.

---

## Error Handling
- Errors during Reddit fetch, DM sending, or webhook post are logged.
- `docker logs` shows full output for debugging.
