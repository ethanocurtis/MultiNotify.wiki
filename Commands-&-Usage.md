# Commands & Usage

Commands are prefixed with `!` and **only available to admin users** (`ADMIN_USER_IDS` in `.env`).

---

## Commands

### `!setsubreddit <name>`
Sets or shows the subreddit being monitored.

### `!setinterval <seconds>`
Changes how often the bot polls Reddit.

### `!setpostlimit <number>`
Sets how many posts to fetch each check.

### `!setwebhook <url>`
Changes or shows the webhook target. If unset, bot works in **DM-only mode**.

### `!setflairs <flair1,flair2>`
Sets which flairs are allowed. If no value is given, resets to all posts.

### `!enabledms true|false`
Enables or disables sending DMs.

### `!adddmuser <user_id>` / `!removedmuser <user_id>`
Manages the list of users who receive DMs.

### `!status`
Displays current configuration, last Reddit check time, DM mode, DM user list, and webhook.

### `!reloadenv`
Reloads `.env` without restarting.

### `!whereenv`
Shows the path to the `.env` file.

### `!help`
Lists all available commands.

---

## Notes
- All commands write to `.env`, so changes persist.
- `!status` uses the `make_embed` helper to present info in a Discord embed.
