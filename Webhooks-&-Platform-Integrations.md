# Webhooks & Platform Integrations 

MultiNotify can send to:
- Discord (channel via webhook, with embeds)
- Direct Discord DMs
- Any generic webhook (Slack, Mattermost, etc.)

---

## Webhook Format
- If URL contains `discord.com`, sends an embed payload.
- Otherwise, sends plain text JSON.

Example (Discord embed):
```json
{
  "embeds": [{
    "title": "Post Title",
    "url": "https://reddit.com/...",
    "description": "**Flair:** News\n\nPost snippet...",
    "footer": {"text": "Posted by u/author"}
  }]
}
```
