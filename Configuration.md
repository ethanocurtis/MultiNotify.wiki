# Configuration 

The bot loads **all configuration from `.env`** at container start, but most settings can be updated live using Discord commands (see [Commands](Commands.md)).

---

## Environment Variables

### Required
```ini
REDDIT_CLIENT_ID=        # Reddit API client ID
REDDIT_CLIENT_SECRET=    # Reddit API client secret
DISCORD_BOT_TOKEN=       # Bot token for running commands & DMs
SUBREDDIT=selfhosted     # Subreddit to monitor (only one)
```

### Optional
```ini
DISCORD_WEBHOOK_URL=     # If set, sends notifications to this webhook (Discord, Slack, etc.)
ALLOWED_FLAIR=News,Help  # Comma-separated list; only notify for these flairs
CHECK_INTERVAL=300       # Seconds between Reddit checks (default 300)
POST_LIMIT=10            # How many posts to fetch per check (default 10)
ENABLE_DM=true/false     # Enable or disable DM notifications
DISCORD_USER_IDS=123,456 # List of users to DM when new posts appear
ADMIN_USER_IDS=123       # Only these users can use admin commands
DEBUG=true/false         # Runs one check then exits (for testing)
```

---

## How Settings Persist
- When changed via commands, the bot updates `.env` directly using the built-in `update_env_var` helper.
- This ensures all settings survive container restarts.

---

## Reloading Settings
Run:
```
!reloadenv
```
This re-reads `.env` without restarting.

---
