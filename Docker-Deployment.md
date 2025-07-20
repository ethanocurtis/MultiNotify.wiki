# Docker Deployment

The bot is built to run **entirely in Docker**.

---

## docker-compose.yml Overview
- Mounts `.env` at `/app/.env`.
- Starts the bot as a single container.

---

## Running
```bash
docker compose up -d
```

Logs:
```bash
docker logs multinotify
```

Restart after config change:
```bash
docker compose restart
```
