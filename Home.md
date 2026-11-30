> Source of truth: [docs/](https://github.com/EC061/yuyuko-discord/tree/main/docs) in the repo.

# Documentation

Detailed guides for running, configuring, forking, and developing **WoWS Stats Police (水表警察)**.

| Guide | What it covers |
| --- | --- |
| [Architecture](Architecture) | System components, SQLite WAL + Honker queues, EventBus/WebSockets, Playwright renderer, live radar & replay pipelines, and desktop client internals |
| [Configuration](Configuration) | Every environment variable from `src/wows_bot/config.py` and `docker-compose.yml`, grouped by subsystem with required markers |
| [Deployment](Deployment) | Self-hosting with Docker Compose, nginx/Caddy reverse proxy configs, backups, upgrades, `/healthz`, GitHub Actions SSH deploy, and optional API-only staging |
| [Desktop Client](Desktop-Client) | Building the Tauri 2 Windows app, `WOWS_DEFAULT_SERVER_URL`, in-app server URL switching, updater signing keys, and Windows CI secrets |
| [Development](Development) | Local Python/Node/Rust setup, test commands, `dev` → `main` branch model, additive schema migrations, `wows-constants`, and CI workflows |
| [Security](Security) | Account approval & admin trust model, verification boundaries, secrets hygiene, and reporting vulnerabilities |

Looking for the quick start? Return to the [README](https://github.com/EC061/yuyuko-discord/blob/main/README.md).
