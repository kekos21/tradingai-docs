# Художник («Рынок Нарисован») — Telegram Mini App

The local runner starts both the web backend (`http://127.0.0.1:8080`) and the Telegram polling bot in one process. Run `./run-local.ps1` from PowerShell; press Ctrl+C to stop both.

The AI assistant runs directly over keep-alive HTTP SSE (`httpx`) against the OpenAI-compatible provider configured in `tradingai-app/.env` (`OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL`, default `gpt-6.1-sol`). It supports 3 strict modes (`learning`, `chart` Vision up to 8 MB PNG/JPEG/WebP, and `news` with fast `ddgs` web search) plus `short` / `detailed` length modes, streaming tokens immediately to the browser.

Every request is checked against signed Telegram `initData` and the SQLite whitelist (`users_whitelist`). `LOCAL_DEV_AUTH=true` permits the allowlisted test account to use a browser only while the backend binds to loopback (`127.0.0.1`, `localhost`, or `::1`); it is ignored on a public bind. Set it to `false` on a deployed server.

Keep `.env` private. It contains Telegram, model-provider, encryption (`ENCRYPTION_KEY`), and optional local exchange credentials. Per-user exchange keys (`weex`, `bingx`, `bitunix`) are stored encrypted with AES-256-GCM in SQLite (`data/hudozhnik.db`). Journal coin logos are cached in `webapp/assets/coins/` and served locally after their first download. Russian setup steps for WEEX are in [`docs/WEEX_READONLY_SETUP_RU.md`](docs/WEEX_READONLY_SETUP_RU.md).
