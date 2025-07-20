

## No Notifications
- Check logs: `docker logs multinotify`.
- Verify `DISCORD_WEBHOOK_URL` is correct.
- Ensure the subreddit exists and has recent posts. (Case sensitive)

## Bot Crashes
- Likely invalid tokens or missing `.env` variables.
- Confirm `.env` exists and is mounted.

## Duplicate Posts
- Ensure container has write permissions (for `posted_ids` tracking in memory).

## Test Mode
- Set `DEBUG=true` to make one run and print debug info.
