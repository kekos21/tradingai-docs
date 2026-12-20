# CONTEXT.md — «Художник» («Рынок Нарисован»)

Актуальный рабочий срез проекта. Секреты хранятся **только** в `.env` (никогда не выводить и не коммитить).

## 1. Карта файлов (`tradingai-app/`, git-ветка `main`)
- `backend/server.py` — HTTP API (`ThreadingHTTPServer`), auth Telegram `initData` (`403` с `telegram_id`), кэш Дневника 90д строго для **одной активной биржи** (`resolve_active_exchange`, без кэширования ошибочных/пустых ответов бирж), `GET/POST /api/settings/keys` (`validate_credentials()`), `GET/POST /api/settings/preferences` (`chart_render_mode`), `?v=<BUILD_TAG>`, `/api/admin/models`, `/api/radar/feed?filter=5m|30m|1h|24h|volume|channels|all`, `/api/chat/stream` (`mode="radar_analysis"`, `radar_event`, `image_data`, `chart_render_mode`).
- `backend/db.py` — SQLite (`data/hudozhnik.db`, `SCHEMA_VERSION=5`): `users_whitelist`, `user_exchange_keys` (1 активная непустая биржа на `telegram_id`, `int`/`str` нормализация), `manual_trades`, `radar_events`, `radar_signals`, `user_ai_usage`, `bot_chat_history`, `pending_bot_orders`, `system_settings` (вкл. `user:<uid>:chart_render_mode`: `ai_sketch` | `deterministic`), `invite_links`.
- `backend/crypto.py` — AES-256-GCM шифрование ключей бирж (`ENCRYPTION_KEY`).
- `backend/ai.py` — прямой keep-alive SSE к `gpt-6.1-sol`, `_prepare_chart_frame`, двухэтапный `render_chart_hybrid`, свежий `ddgs`-поиск (`timelimit="d"`→`"w"`, `ru-ru`), `radar_analysis` (X/Reddit/TradingView + новости 24ч + ранний SSE `annotated_image` 5m-графика), follow-up без `web_images`, очистка сырых URL в `citations`.
- `backend/prompts/{learning,chart,news,radar_analysis}.md` — системные промпты.
- `backend/chart_cropper.py` — структурная автообрезка графиков с сохранением пары+ТФ, оси времени и правой шкалы цен.
- `backend/chart_annotator.py` + `backend/chart_stylizer.py` — `render_chart_deterministic` (Этап А Pillow) + `render_chart_hybrid` (Этап А Pillow → Этап Б `/v1/images/edits` `gpt-image-2.5-flare` поверх размеченного PNG с `input_fidelity="high"`/фолбэком шлюза, контролем пропорций/аспекта и автофолбэком на `Pillow`) + `render_weex_5m_chart` (`#F3EFE6`, динамическая шкала `2/3/4/6` знаков, подпись биржи).
- `backend/bot_copilot.py` — ИИ-копилот в Telegram-чате: `asyncio.wait_for` (`12s`/`25s`, ≤2 итерации, лимит `45s`), подавление промежуточных фраз при `tool_calls`, `timeout_or_empty`, быстрый X/Twitter-поиск (`timelimit="d"`), портфель строго по активной бирже (`WEEX`/`BingX`), HTML (`<b>`) и фильтр источников (≤3).
- `backend/exchanges/{base,weex,bingx,bitunix}.py` — адаптеры бирж: `weex.py` (**криптоподпись `weex_request` не менять!**; автосброс `httpx.Client` и ретраи при `Connection reset`/TLS-таймаутах, `connect=12s`/`keepalive=15s`, `.env`-фолбэк строго для `ADMIN_TELEGRAM_IDS` при отсутствии другой активной биржи) и `bingx.py` (HMAC-SHA256, open/closed + `allOrders`/`income`, `validate_credentials`).
- `backend/icons.py` + `backend/radar.py` + `backend/radar_{state,parse,klines,market,feed}.py` — резолвер иконок и скринер Радара (`fetch_radar_5m_klines`: WEEX → BingX → Bitunix, нормализация `FIGHT/USDT`/`1000...`, фильтр `5m`); `radar.py` сохраняет обратно совместимый фасад и оркестрацию, логика разнесена по модулям (состояние/константы, парсеры Telegram, klines, рыночный снапшот, агрегация).
- `bot/main.py` — Telegram-бот (`httpx` keep-alive, `ThreadPoolExecutor(8)`, `asyncio.create_task`, `ChatAction.TYPING`, HTML + plain fallback, `/start`, `/invite [N]`, `/allow`, `/add`, `/deny`, `/del`, `/users`, `/model`, экран `403`).
- `webapp/index.html`, `webapp/css/{tokens,base,home-chat,journal,radar,modals,welcome,theme-pencil,animations}.css` — темы, экран `403`, приветственный лист и модульные стили.
- `webapp/js/{main,api,state,utils}.js` и `webapp/js/{views,modals}/*.js` — роутер CSS Grid и экраны Home/Journal/Radar; `views/welcome.js` показывает одноразовое приветствие только после успешной сессии.
- `tests/test_phase{1,2,3,6,7,8_hotfix,9,9_5,9_6a,9_7,9_7_1,9_8,9_9,9_10_backend,10_bingx,10_2_copilot,10_4_chart_ai}.py` — регрессия (`81/81`, `-W error`).

## 2. Темы и палитра «Рынок Нарисован»
- **Основная тема по умолчанию:** **«✏️ Карандашная»** (`data-theme="pencil"`), бумага `#F3EFE6`, карточки `#FAF7F0`/`#EFECE4`, текст `#1F1E1B` / `#5C5852`.
- **Вторая тема:** **«🌙 Тёмная»** (`data-theme="dark"`, Obsidian `#0D1012`).
- **Графики:** `#F3EFE6` бумага, бычьи `#D98A3C` (охра), медвежьи `#262421` (графит), риск `#C8524B` (терракота), поддержка `#3F6E52` (шалфей).

## 3. Боевой VDS-контур
- Сервер: `<VDS_IP>` (Ubuntu 24.04 LTS), каталог `/opt/projects/hudozhnik`, порт `127.0.0.1:8080` (реестр портов: `/opt/projects/PORTS.md`, `8081+` свободны), домен `https://<VDS_DOMAIN>` (отдельный Nginx конфиг `/etc/nginx/sites-available/hudozhnik` без `default_server`), SSH алиас `ssh <VDS_SSH_ALIAS>`, unit `hudozhnik.service` (`LOCAL_DEV_AUTH=false`).
- **Неприкосновенно при деплое:** `/opt/projects/hudozhnik/.env` и `/opt/projects/hudozhnik/data/hudozhnik.db` (`chmod 600`).
- **На VDS только рантайм:** `tests/`, `docs/`, `CONTEXT.md`, `README.md` удалены; в `.gitattributes` стоит `export-ignore` на `tests/`, `docs/`, `README.md`, `run-local.ps1`, `.gitignore`, `.gitattributes`, поэтому `git archive` их не включает. Документация и тесты — только в GitHub (`main`, `docs/CONTEXT.md`).

## 4. Статус и следующий этап
- **Текущий статус:** VDS приведён в порядок и переведён на мультипроектную схему (`/opt/projects/hudozhnik`, порт `127.0.0.1:8080`, реестр `/opt/projects/PORTS.md`, удалены Windows/лог-хвосты, `hudozhnik.service` + Nginx + SQLite `user_version=5` + `/api/health` HTTP 200 OK). Код на релизе 10.4 (`81/81` OK `-W error`).
- **Следующая задача:** По запросу пользователя.
