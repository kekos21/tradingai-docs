# APC Gate 0 — полный экспорт чата

**Проект:** `tradingai-app`  
**Ветка:** `feat/apc-tg-shadow`  
**Коммит на момент экспорта:** `6482341`  
**Дата экспорта:** 2026-12-20 (МСК)  
**Режим:** STRICT SHADOW ONLY

> Экспортированы все ответы ассистента по шагам 0.1–0.4 Gate 0, запросы пользователя и диагностический скрипт Шага 0.3.  
> Полный текст APC ENGINEERING CONSTITUTION находится в файле `tradingai-app/docs/APC_ENGINEERING_RULES.md`.

---

# Шаг 0.1 — Проверка базового окружения и фиксация регламента

## Запрос пользователя

- Проверить ветку `feat/apc-tg-shadow`, `git status --short` и выполнить `python -m pytest -q -W error`.
- Зафиксировать точные числа `passed / subtests / failed / skipped`.
- Создать `docs/APC_ENGINEERING_RULES.md` с полным регламентом APC ENGINEERING CONSTITUTION.
- Ограничения: не изменять `backend/`, `bot/`, `webapp/`, `deploy/`, `tests/`, `.env.example`, боевой `.env`; не выполнять миграции; не открывать боевую SQLite на запись; не перезапускать `hudozhnik.service`; не выводить секреты и `*_CHAT_IDS`.

## Ответ ассистента

### ЭТАП 0 — ШАГ 0.1 выполнен

**1. Базовое окружение**

- Каталог: `tradingai-app`
- Ветка: `feat/apc-tg-shadow` ✅
- HEAD: `6482341` — `feat(apc): upgrade to v1.2.1 with 3-stage exit, reference feed, HTF/BTC filters and diagnostics`
- `git status --short` до шага: чисто
- Базовая SQLite `data/hudozhnik.db` не затронута (mtime остался `2026-12-19 02:01:02`, размер `221184`)

**2. Базовый прогон тестов**

```text
python -m pytest -q -W error
```

Результат:

- **passed: 409**
- **subtests passed: 5**
- **failed: 0**
- **skipped: 0**
- warnings as errors: ошибок нет; при финализации процесса остаётся пре-существующий `ResourceWarning: unclosed SSLSocket` (он не относится к APC и воспроизводился ранее; pytest его не засчитывает как падение)
- Время: ~58.6s

**3. Регламент зафиксирован**

Создан единственный разрешённый файл — `docs/APC_ENGINEERING_RULES.md` (621 строка, полный текст RULE 01–20 без сокращений).

`git status --short` после шага:

```text
?? docs/APC_ENGINEERING_RULES.md
```

Других изменений и созданных файлов нет; `.env`, боевая БД, `backend/`, `bot/`, `webapp/`, `deploy/`, `tests/`, `.env.example` не трогались; миграции не запускались; `hudozhnik.service` не перезапускался.

**Готов к Шагу 0.2** — аудиту исходного кода и фактической БД (root causes по отсутствию сделок будут проверяться строго по коду и данным, с присвоением статусов по RULE 02: HYPOTHESIS → CODE_CONFIRMED / DATA_CONFIRMED и т.д.).

---

# Шаг 0.2 — Read-only аудит исходного кода

## Запрос пользователя

Изучить `backend/apc/runner.py`, `market_data.py`, `engine.py`, `storage.py`, `notifier.py`, `backend/radar/__init__.py`, `state.py`, `parsing.py`, `klines.py`, `backend/db.py`, `bot/main.py` и доказательно ответить с точными `файл:строка` и именами функций по вопросам Gate 0:

1. Источник RefMid и ветки `VENUE_PRICE_DESYNC`.
2. Синхронность HTTP, `quote.ts`, `STALE_QUOTE`, `QuoteSkew`, биржевые поля времени.
3. Маппинг символов и `price_scale`.
4. Источники bid/ask, Spread% (0.00% и 0.04%), ticks против Decimal, рендеринг в notifier.
5. Жизненный цикл fast_scan и Radar-событий, поля `event_ts`, `impulse_close_ts`, `confirmation_close_ts`, `next_eval_ts`, `max_eval_ts`, `impulse_key`, анти-спам 180s.
6. Достижимость k=1, k=2, k=3 при `APC_EVENT_GRACE_SEC=185`.
7. Список rejection_reason, сохраняющих кандидата в очереди, и список немедленно завершающих наблюдение.
8. Порядок `engine.analyze()`, `VENUE_PRICE_DESYNC`, `BTC_VOLATILITY_SHOCK`, `HTF_WALL_AHEAD`; почему у `VENUE_PRICE_DESYNC` заполнены метрики; перезапись результата.
9. Выбор биржи исполнения, удержание `self._lock` во время HTTP/SQLite, судьба очереди при рестарте.

## Ответ ассистента

## Gate 0 / Шаг 0.2 — read-only аудит исходного кода

В задании указано «10 вопросов», но пронумерованы пункты 1–9. Ниже ответы по всем девяти. В рамках шага проверялся только исходный код; БД не открывалась, файлы не изменялись. Статусы: `CODE_CONFIRMED` — подтверждено чтением кода; `HYPOTHESIS` — требует проверки на данных/рантайме.

---

### 1. Источник RefMid и ветки `VENUE_PRICE_DESYNC`

**CODE_CONFIRMED.**

RefMid берётся только в `APCMarketDataProvider._fetch_reference_mid` — `market_data.py:943–983`.

- **Binance:** `BINANCE_BOOK_TICKER_URL = /fapi/v1/ticker/bookTicker`, запрос с `symbol=ref_symbol` — строки 950–958.
- **Bybit:** `BYBIT_TICKERS_URL = /v5/market/tickers`, `category=linear`, `symbol=ref_symbol` — строки 960–966.
- Поля bid/ask извлекаются только через `_extract_bid_ask_from_row` — `market_data.py:384–395`: пары `bidPrice/askPrice`, `bid1Price/ask1Price`, `bid/ask`, `bestBid/bestAsk`. Если ни одной пары нет — функция возвращает `None` (строки 979–981).
- RefMid = `((bid + ask) / Decimal(2)) * price_scale` — строка 983.
- **Fallback на `lastPrice`, `markPrice`, `candle.close` внутри `_fetch_reference_mid` отсутствует.** `lastPrice/markPrice` встречаются в других ветках: `_extract_24h_stats` — строки 466–468, `fetch_batch_market_tickers` — строки 1478–1480 (это fast-scan и статистика, не RefMid).
- Если fetch RefMid падает с `MarketDataError` и circuit-breaker не сработал, возвращается `mid=None` для текущего reference и `VENUE_PRICE_DESYNC` фактически не проверяется — строки 1066–1070. Если breaker сработал, выполняется переход к следующему reference.
- Если все reference недоступны/отключены/упали, используется fallback на свечи execution-биржи и `ref_mid_price=None` — строки 1076–1079; в runner это ветка строк 1870–1874 и 1851–1855.

В `runner.py:1803–1855` `ref_mid_price` инициализируется `None` и присваивается только из третьего элемента результата `fetch_reference_1m_candles` (строка 1831). Сравнение в `step()` — строки 1932–1951:

```text
exec_mid_price = (quote.bid + quote.ask) / 2 * meta.tick_size
desync_pct = |exec_mid_price - ref_mid_dec| / ref_mid_dec * 100
```

`quote.bid/ask` — уже целые ticks, умноженные на `meta.tick_size`; `ref_mid_dec` — `Decimal` без округления до tick execution-биржи. Порог по умолчанию `max_venue_desync_pct=0.08` — `runner.py:173` и env `APC_MAX_VENUE_DESYNC_PCT` — строка 290. Превышение выставляет только флаг `venue_desync_exceeded`; решение принимается позже, после `analyze` (см. п. 8).

---

### 2. Синхронность HTTP, `quote.ts`, `STALE_QUOTE`, `QuoteSkew`

**CODE_CONFIRMED.**

**Порядок запросов полностью последовательный**, без параллельных HTTP внутри `step()` и `fetch_reference_1m_candles`:

1. `step()` при необходимости вызывает `get_contract_meta(exchange, symbol)` — `runner.py:1809–1810`.
2. `fetch_reference_1m_candles` — `market_data.py:1033–1079`: перебор reference-бирж (`binance`, затем `bybit`), внутри `_fetch_reference_candles` — перебор вариантов символа (строки 1002–1030). Каждый вариант — последовательный HTTP за klines.
3. После получения свечей — HTTP за `ref_mid` (`_fetch_reference_mid`, строки 1061–1065).
4. Только после возврата reference-результата runner фильтрует свечи и вызывает `fetch_best_quote` — `runner.py:1889–1918`.
5. Для Bitunix при отсутствии bid/ask в tickers — второй последовательный HTTP к depth — `market_data.py:1563–1589`.

Таким образом, reference-свечи, reference-mid и execution-quote **не синхронизированы по времени** и получены разными запросами.

**`quote.ts`:**

- `_fetch_quote_row` возвращает `raw_ts` из первого присутствующего поля кортежа `_TIMESTAMP_KEYS = ("timestamp", "time", "ts", "T", "quoteTime", "quote_ts", "serverTime")` — `market_data.py:65`, `market_data.py:1541–1589`.
- `_timestamp_to_sec` распознаёт секунды/миллисекунды/микросекунды — `market_data.py:309–318`.
- `fetch_best_quote` — `market_data.py:1528–1533`: если timestamp отсутствует **или** `ts > now_sec`, подставляется локальное `now_sec`; иначе используется биржевой timestamp.
- `now_sec` — это `now`, зафиксированный в начале `step()` — `runner.py:1739`, и переданный в провайдер (строка 1917). Фактическое время завершения HTTP не измеряется.

**Проверка свежести:**

- `engine.analyze` требует `confirmation.ts <= quote.ts <= now` иначе `INVALID_QUOTE_TIME`; далее `now - quote.ts > max_quote_age_sec` → `STALE_QUOTE` — `engine.py:913–916`.
- В runner `max_quote_age_sec` по умолчанию **5** (`APC_MAX_QUOTE_AGE_SEC`) — `runner.py:144`, `runner.py:218`.
- Следствие: при отсутствии биржевого timestamp или будущем timestamp `quote.ts = now`, поэтому `STALE_QUOTE` фактически не срабатывает и сетевая задержка/расхождение часов маскируются. При наличии старого timestamp `STALE_QUOTE` может сработать и является **не retryable** (см. п. 7).

**`QuoteSkew` в миллисекундах не вычисляется вообще:** в коде нет полей/функций `quote_skew`, `request_sent_ts`, `response_received_ts`, `network_rtt`, `quote_age`, `exchange_event_ts`, `timestamp_reliability`; `Quote` содержит только `ts`, `bid`, `ask` — `engine.py:136–142`.

**Какие timestamp-поля реально читаются:**

| Биржа / роль | Что читается |
|---|---|
| Binance (reference) | Время свечей — open time из строки kline (`row[0]` / `_KLINE_TS_KEYS`, `market_data.py:329–353`); у `bookTicker` для RefMid timestamp не читается и наружу не возвращается. |
| Bybit (reference) | Время свечей — open time; у `tickers` timestamp для RefMid не читается. |
| WEEX (execution) | `bookTicker`; timestamp ищется по общему `_TIMESTAMP_KEYS` через `_pick` — `market_data.py:1550`. Тест подтверждает поле `"time"` — `test_apc_market_data.py:257–283`. |
| BingX (execution) | `ticker`; timestamp ищется по `_TIMESTAMP_KEYS` (строка 1561). Тест подтверждает `"timestamp"` и fallback в `now` для будущего значения — `test_apc_market_data.py:286–315`. |
| Bitunix (execution) | `tickers` — timestamp по `_TIMESTAMP_KEYS` (строка 1571); depth — timestamp только из `depth_payload["data"]`, если это dict (строки 1583–1588). В тестах timestamp отсутствует → `now` (строки 318–387). |
| Batch tickers fast-scan | Timestamp не читается; `event_ts=received_ts=now` — `runner.py:2452–2453`. |
| Radar | `created_at` из Telegram-поста (или `utc_now_iso()`), для market-событий — `now_iso` — `parsing.py:45`, `market.py:138–204`. |

---

### 3. Маппинг символов и `price_scale`

**CODE_CONFIRMED (механизм).** Специальной таблицы соответствий для `BTWUSDT`, `JELLYJELLYUSDT`, `OUSDT` и т.п. нет.

- Нормализация execution-символа: верхний регистр, удаление `CMT_` и не-алфавитно-цифровых символов, добавление `USDT`, если нет суффикса `_QUOTES` — `market_data.py:101–109`; аналогично runner — `runner.py:302–310`.
- Разбиение base/quote перебирает `("USDT", "USDC", "USD")` — `market_data.py:112–116`.
- `_api_symbol` добавляет формат `BASE-QUOTE` только для BingX — строки 557–561. Для метаданных контракта символ также сопоставляется через `_normalize_symbol` — `market_data.py:689–700`.
- Reference-варианты формируются эвристикой `_reference_variants` — `market_data.py:495–503`:
  - всегда сначала пробуется сам compact-символ со scale `1`;
  - если base начинается с `1000` и длина > 4 — пробуется base без префикса с scale `1000`;
  - иначе пробуется `1000<base><quote>` с scale `0.001`.
- Порядок попыток: сначала cached resol, затем `_reference_variants`. Берётся первый вариант, вернувший непустые свечи — `market_data.py:996–1030`.

**Применение scale:**

- К свечам: в `_parse_kline_row` каждое OHLC `Decimal` умножается на `price_scale`, затем переводится в ticks execution-биржи через `price_to_ticks(..., meta.tick_size)` — `market_data.py:360–369`. `price_to_ticks` использует `ROUND_HALF_UP` — `engine.py:317–329`. Volume не масштабируется.
- К `ref_mid`: тот же `scale` передаётся в `_fetch_reference_mid` и умножает уже усреднённую `Decimal`-цену bid/ask — `market_data.py:979–983`, `market_data.py:1061–1065`.
- Resolved reference symbol/scale кэшируется на `spec_ttl_sec` (3600) — строки 996–1030.

**Риски точности (`CODE_CONFIRMED`, влияние на статистику пока `HYPOTHESIS`):**

1. **Потеря точности на ticks:** все OHLC свечей и execution bid/ask округляются до `exec_meta.tick_size` (`ROUND_HALF_UP`); RefMid не округляется до tick. Для дешёвых монет с крупным tick это даёт шаг цены и может влиять на паттерн, ATR и spread.
2. **Опасность неверного reference-варианта:** первым всегда пробуется одноимённый контракт со scale `1`. Если на reference одновременно есть, например, `PEPEUSDT` и `1000PEPEUSDT`, будет выбран первый успешный вариант, и scale может не соответствовать execution-контракту. Тест подтверждает корректный сценарий `PEPEUSDT` → `1000PEPEUSDT` со scale `0.001` — `test_apc_market_data.py:758–824` — но это не гарантирует отсутствие обоих контрактов на всех биржах.
3. **Эвристика `1000`:** любое имя, начинающееся с `1000`, трактуется как префикс множителя; для имён вида `10000...` это может дать некорректный stripped-вариант. Для `BTWUSDT`, `JELLYJELLYUSDT`, `OUSDT` работает только базовая нормализация и generic-попытка `1000...`.
4. `ref_mid` и execution mid сравниваются после округления bid/ask до ticks, поэтому `desync_pct` может содержать ошибку до половины tick на каждую сторону.

---

### 4. Источники bid/ask, Spread%, отображение 0.00% / 0.04%

**CODE_CONFIRMED.**

**Эндпоинты и поля `Quote(ts, bid, ask)`:**

- **WEEX:** `WEEX_BOOK_TICKER_URL` = `/capi/v3/market/ticker/bookTicker` — `market_data.py:22`, `market_data.py:1541–1550`. bid/ask извлекаются `_extract_bid_ask_from_row`, поддерживаются `bidPrice/askPrice`, `bid1Price/ask1Price`, `bid/ask`, `bestBid/bestAsk`.
- **BingX:** `BINGX_TICKER_URL` = `/openApi/swap/v2/quote/ticker` — `market_data.py:28`, `market_data.py:1552–1561`; те же поля.
- **Bitunix:** сначала `BITUNIX_TICKERS_URL` = `/api/v1/futures/market/tickers` — `market_data.py:33`, `market_data.py:1563–1571`. Если в ticker нет bid/ask, **явный fallback** идёт в `BITUNIX_DEPTH_URL` = `/api/v1/futures/market/depth?limit=5` — строки 1573–1589; из стакана берутся max bids и min asks (`_depth_best_prices`, строки 418–450).

**Fallback на `lastPrice`/`markPrice` в пути `fetch_best_quote` отсутствует.** Если bid/ask нет, выбрасывается `MISSING_BID_ASK` — `market_data.py:1508–1527`. `lastPrice` и `markPrice` в `_QUOTE_KEYS` (строки 60–63) используются только для распознавания контейнеров payload, а не как bid/ask.

**Схлопывание в ticks:** `fetch_best_quote` переводит сырые `Decimal` bid/ask в ticks через `price_to_ticks` (`ROUND_HALF_UP`) и проверяет только `bid_ticks <= 0 or ask_ticks < bid_ticks` — строки 1514–1527. Равенство `bid_ticks == ask_ticks` допускается. Следовательно, если сырые цены не лежат на сетке tick или спред меньше tick, возможны одинаковые ticks и `spread_pct = 0.0%` (а также locked raw bid==ask).

**Spread в engine:**

- В начале `analyze`: `spread_pct = (200.0 * (quote.ask - quote.bid)) / (quote.ask + quote.bid)` — `engine.py:889–890`.
- В `compute_entry_and_friction` то же самое по ticks — `engine.py:456–471`.
- Считается **по integer ticks**, не по сырому Decimal; **до сравнения не округляется**. Сравнение: `spread_pct > config.max_spread_pct`; равно порогу (`0.04`) — проходит, потому что проверка строгая `>`. Дефолт `0.04` — `runner.py:138`, `runner.py:220`.

**Отображение в notifier:**

- Для сигнала: `spread_text = f"{float(spread_pct):.2f}%"` — `notifier.py:274–275`, строка 330.
- Для последних оценок: `f"{float(spread):.2f}%"` — `notifier.py:753–754`.

Поэтому **0.00%** может означать: реальный спред < половины отображаемого шага (или равные ticks), а **0.04%** может быть как проходным значением ровно у порога, так и округлением 0.035–0.044% — отображаемый процент не равен точному значению для сравнения. В `apc_evaluations` сохраняется неокруглённый float `spread_pct` — `runner.py:1662`, `storage.py:91`.

---

### 5. Жизненный цикл событий fast_scan и Радара

**CODE_CONFIRMED.**

**Где запускается:** в `bot/main.py` при включённом APC создаётся и стартует `APCBackgroundWorker` — `bot/main.py:1027–1037`. Цикл воркера — `notifier.py:1086–1089`, `run_once` — `notifier.py:1054–1084` выполняет **последовательно**: `sync_from_radar_db` → (если прошло `fast_scan_interval_sec`, по умолчанию 10 с) `fast_scan_market` → `step` → `poll_open_trades`. `APC_POLL_INTERVAL_SEC` по умолчанию 2 с — `runner.py:286`.

**Fast_scan (`runner.py:2367–2466`):**

1. Забирает batch tickers через `fetch_batch_market_tickers` — `market_data.py:1421–1495`; используются `last_price` (из `lastPrice/last/close/markPrice/price`) и `vol_24h_usd`.
2. Хранит снимки в `_fast_scan_snapshots` до 90 с; для события ищет **самый ранний** снимок в окне 10–60 с (`refs[0]`) — `runner.py:2406–2432`.
3. Условия: `vol >= ref_vol`, `abs(move_pct) >= fast_scan_min_move_pct` (1.20%), троттлинг `_fast_scan_last_emit` — **180 с на символ, только в памяти процесса** — `runner.py:2437–2443`.
4. Формирует `event_type=PRICE_IMPULSE_UP/DOWN`, `direction=LONG/SHORT`, `event_ts=received_ts=now`, `source="apc_fast_scan"` — строки 2444–2458; вызывает `ingest_candidates(selected, now_ts=now)` — строка 2466.

**Radar (`sync_from_radar_db`, `runner.py:919–1074`):**

1. Читает `radar_events` с `id > _last_seen_radar_event_id`, лимит 500, и обновляет `_last_seen_radar_event_id` — `runner.py:925–948`.
2. `event_ts` = `_parse_ts(row["created_at"])`, `received_ts = now` — `runner.py:957–960`, `runner.py:1048–1055`. Событие отбрасывается, если `event_ts < now - max(lookback_sec=180, context 900)` или `> now`.
3. Из `meta_json` читаются OI/funding/vol/change — строки 962–1012. Контекстные события (`BUY_SPIKE`, `SELL_SPIKE`, `LIQUIDATION`, `OI_SPIKE`) пишутся в `_symbol_context` на 900 с — строки 1014–1030, 1071.
4. Триггерные типы: `PUMP/DUMP/VOLUME_SURGE` при `window_seconds is None or <= 300`; `BUY_SPIKE/SELL_SPIKE` только при `window_seconds <= 180` — строки 1034–1044.
5. Создаёт candidate с `event_id` из `external_id` или `radar:<id>`, `symbol`, `event_type`, `event_ts`, `received_ts=now`, `venue`, `exchange` из meta при наличии; вызывает `ingest_candidates` — строки 1046–1074.
6. Сами `radar_events` создаются: market-события в `market.py:135–206` с `created_at=now_iso` (порог `vol_ratio>=2.0` или движения 5m/30m/1h/24h), канальные — из Telegram-постов с `created_at` даты поста или `utc_now_iso()` — `parsing.py:45` и др.; запись — `db.py:1177–1230`. Kline-метрики Радара считаются в `klines.py:20–116`.

**Общий ingest (`runner.py:731–917`):**

- `event_ts` берётся из `event_ts`/`ts`/`created_at`, иначе `now`; `received_ts` из `received_ts`, иначе `now` — строки 752–763.
- `impulse_close_ts = _impulse_close_ts(event_ts, grace)` — `runner.py:463–467`:

```python
if grace_sec > 0 and (event_ts % 60) < grace_sec:
    return (event_ts // 60) * 60
return ((event_ts // 60) + 1) * 60
```

- `next_eval_ts, max_eval_ts = _eval_schedule(event_ts, now)` — `runner.py:709–729`:
  - `minute_floor = (event_ts // 60) * 60`;
  - `base_min_ts = minute_floor` если секунда события `<5`, иначе `minute_floor + 60`;
  - при `grace >= 60`: если `now - minute_floor <= entry_ttl_sec` (`30`), то `next_eval_ts = minute_floor`, иначе `minute_floor + 60`;
  - `max_eval_ts = base_min_ts + 60 * (1 + max_pullback_candles)` — по умолчанию `+240 с`.
- `impulse_key = f"APC:{APC_VERSION}:{exchange}:{symbol}:{impulse_close_ts}"` — строки 850–856; проверка дублей: same key или same `symbol + impulse_close_ts` в `_pending`, затем `storage.has_evaluated_impulse(impulse_key)` — строки 850–860 и 907–915.
- `event_id` сохраняется через `storage.save_market_event` с `INSERT OR IGNORE` — строки 824–845; `storage.py:19–58`.
- Запись в `_pending` (в памяти): строки 862–915. Поля entry: `event_ts`, `received_ts`, `impulse_key`, `impulse_close_ts`, `confirmation_close_ts=next_eval_ts`, `next_eval_ts`, `max_eval_ts`.
- В `step()` выбираются записи с `now >= next_eval_ts` — `runner.py:1740–1746`.

**Anti-spam:** только:

1. 180-секундный троттлинг fast_scan per-symbol (память, сбрасывается при рестарте);
2. dedupe pending по `impulse_key`/`symbol+impulse_close_ts`;
3. `has_evaluated_impulse` по БД;
4. окна Радара: lookback 180 с и `window_seconds` ограничения.

---

### 6. Достижимость k=1, k=2, k=3 и расписание проверок

**CODE_CONFIRMED; фактическое поведение рантайма требует проверки по БД/логам.**

Пример: fast_scan генерирует событие в **12:00:22**, `APC_EVENT_GRACE_SEC=185`, `max_pullback_candles=3`, `APC_POLL_INTERVAL_SEC=2`:

- `ingest`: `event_ts=12:00:22`, `impulse_close_ts = 12:00:00`, так как `22 < 185` — `runner.py:463–467`.
- `_eval_schedule`: секунда 22 ≥ 5 → `base_min_ts=12:01`; `now - minute_floor = 22 <= ttl 30` → **`next_eval_ts=12:00:00`**, `max_eval_ts=12:01 + 240 = 12:05:00` — `runner.py:709–729`.
- В том же цикле `run_once` после fast_scan вызывается `step`; `now=12:00:22 >= 12:00:00`, поэтому **первая проверка возможна сразу в ~12:00:22**, а не в следующую минуту — `notifier.py:1070–1078`, `runner.py:1738–1746`.
- `fetch_reference_1m_candles` запрашивает `limit=28` (внутренний `request_limit=30`) и возвращает последние 28 закрытых свечей с `close_ts <= now` — `market_data.py:1033–1060`, `market_data.py:1005–1030`. На 12:00:22 последняя закрытая свеча имеет **`ts=12:00:00`** (минута 11:59–12:00).
- Runner фильтрует `candle.ts <= next_eval_ts` — `runner.py:1889–1894`; поэтому `filtered_candles[-1]` = свеча с `ts=12:00:00`.
- В `engine.analyze` для k=1..3 `impulse = window[-(k+2)]`, `confirmation = window[-1]`; условие привязки события:
  `impulse.ts - 60 <= event.ts < min(confirmation.ts + 1, impulse.ts + grace)` — `engine.py:944–955`.
  При `confirmation.ts=12:00:00` верхняя граница равна `12:00:01` для всех k (k=1: impulse 11:58, k=2: 11:57, k=3: 11:56, но `confirmation+1` всё равно 12:00:01). Событие `12:00:22` в неё не попадает → **все k дают `EVENT_CANDLE_MISMATCH`**.
- Это retryable-код, поэтому `next_eval_ts` становится `12:01`, затем `12:02` и т.д. — `runner.py:2002–2011`.

**Когда достижимы k:**

- при проверке на подтверждении `ts=12:01` (событие 12:00:22):
  - k=1: impulse `11:59`, upper `min(12:01:01, 12:02:05)=12:01:01`, условие выполнено;
  - k=2: impulse `11:58`, upper `min(12:01:01, 12:01:05)=12:01:01`, выполнено;
  - k=3: impulse `11:57`, upper `min(12:01:01, 12:00:05)=12:00:05`, событие 12:00:22 не проходит.
- на подтверждении `12:02`: k=1, k=2, k=3 все могут пройти условие (для k=3 impulse `11:58`, upper `min(12:02:01, 12:01:05)=12:01:05`).

**Хватает ли `limit=28`:**

- `analyze` требует минимум 24 свечи и строит `window = candles[-max_window:]`, где `max_window = 21 + max_pullback_candles + 2 = 26`; `max_k = min(max_pullback_candles, len(window) - 23)` — `engine.py:880–885`, `engine.py:944–948`.
- Для k=3 нужны 21 историческая свеча H + impulse + 3 pullback + confirmation = **26** свечей. Runner запрашивает 28 закрытых свечей — запас 2, при нормальной выдаче биржи **хватает**. Если биржа вернёт <24 свечей — `NOT_ENOUGH_CANDLES` (не retryable); при 24–25 свечах k=3 недоступен (`max_k <=2`).

**TTL / max_eval:**

- `max_eval_ts=12:05` даёт оценки в 12:00, 12:01, 12:02, 12:03, 12:04, 12:05; k=3 доступен на подтверждениях 12:02–12:05. Формально **max_eval_ts не съедает** окно k=3 при номинальном 2-секундном цикле.
- Но `entry_ttl_sec=30` проверяется в engine как `now - confirmation.ts > entry_ttl_sec` — `engine.py:911–912`. Если `step` выполнится позже чем через 30 с после закрытия свечи (блокировка цикла, долгий HTTP), будет `SIGNAL_EXPIRED` — **не retryable**, наблюдение завершается. Это риск при последовательных HTTP и большом числе кандидатов.
- Первая проверка в 12:00:22 тратит один retry-шаг и всегда даёт mismatch для события после закрытия свечи; при нормальном цикле это не уничтожает k=2/k=3, но уменьшает число попыток.

---

### 7. Какие отказы сохраняют кандидата, а какие завершают наблюдение

**CODE_CONFIRMED.**

**Кандидат остаётся в `_pending`, `next_eval_ts += 60`**, только если `decision.status == "REJECTED"`/`signal is None`, `decision.reason` входит в `_RETRYABLE_REJECT_REASONS` **и** `next_eval_ts < max_eval_ts` — `runner.py:71–81`, `runner.py:2002–2011`. Полный список ровно 9 кодов:

1. `EVENT_CANDLE_MISMATCH`
2. `NO_CONFIRMATION`
3. `LOW_CONFIRMATION_VOLUME`
4. `INVALID_PULLBACK`
5. `PULLBACK_OUT_OF_RANGE`
6. `LOW_RELATIVE_VOLUME`
7. `WEAK_IMPULSE_BODY`
8. `NO_BREAKOUT`
9. `IMPULSE_OUT_OF_RANGE`

Отдельная ветка **CANDLE_DELAY**: если нужная свеча ещё не пришла и `now <= next_eval_ts + entry_ttl_sec`, entry возвращается в `_pending` **без изменения `next_eval_ts`** — `runner.py:1894–1900`. Если TTL истёк — финальный `CANDLE_DELAY_TIMEOUT` (строки 1901–1913).

**Немедленно завершают наблюдение и пишут финальный `REJECTED`:**

1. **На ingest:**
   - `LOW_LIQUIDITY_24H` — `runner.py:896–899`;
   - `SIGNAL_EXPIRED` при `now > next_eval_ts + entry_ttl_sec` — строки 901–905.
2. **Risk-проверки в step:** `APC_PAUSED`, `LOSS_STREAK_COOLDOWN`, `SYMBOL_COOLDOWN`, `MAX_OPEN_POSITIONS`, `MAX_ASSET_POSITIONS`, `MAX_DAILY_TRADES`, `MAX_DAILY_LOSS` — `runner.py:1708–1736`, обработка в 1749–1762.
3. **Liquidity повторно:** `LOW_LIQUIDITY_24H` — строки 1776–1791.
4. **Любой `MarketDataError.code`** на этапах meta/reference/execution candles/quote:
   - meta — строки 1809–1822;
   - reference candles/reference feed — 1836–1849, fallback exec candles — 1856–1869, disabled refs — 1870–1886;
   - quote — 1915–1930.
   Коды, выбрасываемые провайдером: `SYMBOL_NOT_FOUND`, `MISSING_CONTRACT_SPEC`, `UNSUPPORTED_EXCHANGE`, `EXCHANGE_HTTP_ERROR`, `INVALID_EXCHANGE_PAYLOAD`, `MISSING_BID_ASK` — см. `market_data.py:703–711`, `market_data.py:1508–1527` и `_get_json` 600–648.
5. **`CANDLE_DELAY_TIMEOUT`** — строки 1901–1913.
6. **`VENUE_PRICE_DESYNC`** — независимо от результата engine, строки 1982–2001.
7. **Неретраябельные причины `engine.analyze`:**
   `INVALID_CONFIG`, `NOT_ENOUGH_CANDLES`, `INVALID_CANDLE`, `INVALID_QUOTE`, `INVALID_EVENT_DIRECTION`, `INVALID_EVENT_TIME`, `CANDLE_GAP`, `FUTURE_CANDLE`, `SIGNAL_EXPIRED`, `INVALID_QUOTE_TIME`, `STALE_QUOTE`, `SPREAD_TOO_HIGH`, `NO_SETUP`, `INVALID_ATR`, `ATR_OUT_OF_RANGE`, `INVALID_BASE_VOLUME`, `INVALID_IMPULSE`, `DIRECTION_CONFLICT`, `EXCESS_PULLBACK_VOLUME`, `INVALID_PRICE`, `ENTRY_TOO_FAR`, `INVALID_STOP`, `STOP_OUT_OF_RANGE`, `STOP_DOMINATED_BY_FRICTION`, `TARGET_TOO_FAR`, `INVALID_TARGET`, `SCORE_BELOW_MIN_EXECUTION` — `engine.py:19–64`, `engine.py:866–1267`. `INSUFFICIENT_NET_RR` определён в enum, но в текущем `analyze` ни разу не возвращается.
8. **Retryable-код, но `next_eval_ts >= max_eval_ts`:** финальный `REJECTED` с `final_decision` (часто лучшим по progress/метрикам) — строки 2012–2035.
9. **После найденного сигнала:** `BTC_VOLATILITY_SHOCK` (2047–2067), `FUNDING_OVERHEATED` (2070–2097), `BTC_ADVERSE_MOVE` (2099–2127), `HTF_WALL_AHEAD` (2129–2155), `INVALID_POSITION_SIZE` (2157–2180 и 2207–2230).

**Отдельно — «тихие» ветки без строки `REJECTED`:**
- `storage.has_evaluated_impulse(impulse_key)` после сигнала → `continue` без записи — строки 2041–2042;
- не прошёл `_resolve_exchange` при инжесте → `continue` без записи — строки 819–822;
- дубликат события/pending/evaluated impulse → `continue` — 846–860;
- `save_market_event` вернул `False` (событие уже есть в `apc_market_events`) — 833–847.

---

### 8. Порядок `analyze`, `VENUE_PRICE_DESYNC`, `BTC_VOLATILITY_SHOCK`, `HTF_WALL_AHEAD`

**CODE_CONFIRMED.** В `step()`:

1. `_update_btc_shock(now)` **до цикла** по кандидатам — `runner.py:1748`, функция 1278–1300.
2. Risk cooldown/лимиты — 1749–1762.
3. Liquidity — 1766–1791.
4. Метаданные, reference-свечи + `ref_mid_price` — 1799–1886; ожидание нужной свечи — 1889–1913.
5. `fetch_best_quote` — 1915–1930.
6. **Расчёт флага `venue_desync_exceeded`** — 1932–1951 (сигнал/отказ ещё не фиксируется).
7. `Event`, context features, `lot_spec` — 1953–1972.
8. **`analyze(...)`** — 1973–1981.
9. **Только после этого** — если флаг desync истинен, фиксируется `REJECTED VENUE_PRICE_DESYNC` с `signal=decision.signal, metrics=decision.metrics, meta=meta` — 1982–2001.
10. Разбор `decision` (retry/final) — 2002–2035.
11. При наличии сигнала — пересчёт `impulse_close_ts/impulse_key` — 2037–2045.
12. **`BTC_VOLATILITY_SHOCK`** — 2047–2067.
13. `FUNDING_OVERHEATED` — 2070–2097.
14. `BTC_ADVERSE_MOVE` — 2099–2127.
15. **`HTF_WALL_AHEAD`** — 2129–2155.
16. Проверка плана и размеров позиции, открытие virtual trade — 2157–2287.

**Почему у `VENUE_PRICE_DESYNC` заполнены ATR%, RVOL, Impulse ATR:** потому что `analyze` вызывается **до** решения по desync, и в `_record_evaluation` передаются `signal=decision.signal` и `metrics=decision.metrics` — строки 1983–1990. Если `analyze` вернул `SIGNAL`, `_record_evaluation` заполняет метрики из `signal` — `runner.py:1640–1685`; если `analyze` вернул отказ на стадии ATR/RVOL/impulse — метрики уже частично рассчитаны и передаются через `metrics`.

**Перезаписывает ли `VENUE_PRICE_DESYNC` другой результат:** да. Проверка `if venue_desync_exceeded` выполняется **раньше** `if decision.status == "REJECTED" or decision.signal is None`, поэтому:
- уже найденный `SIGNAL` превращается в `REJECTED VENUE_PRICE_DESYNC`;
- уже полученный свечной отказ (например, `EVENT_CANDLE_MISMATCH`, `STALE_QUOTE`, `SPREAD_TOO_HIGH`) заменяется причиной `VENUE_PRICE_DESYNC` в `apc_evaluations` и уведомлении.
- Исключение при расчёте desync (`except Exception`) не приводит к отказу — флаг остаётся `False` (строки 1950–1951).

---

### 9. Выбор биржи исполнения, `self._lock`, рестарт

**CODE_CONFIRMED.**

**Выбор биржи:**

- Происходит **на ingest**, в `_resolve_exchange` — `runner.py:666–689`:
  порядок кандидатов: `candidate["exchange"]`, затем cached `self._symbol_exchange[symbol]`, затем `preferred_exchanges` (`("bingx", "bitunix", "weex")`, `runner.py:171`).
  Для каждого вызывается `get_contract_meta`; первый успешный становится биржей. Качество стакана/спред/ликвидность при выборе **не сравниваются**.
- В выбранную биржу записываются `_symbol_exchange[symbol]` и поле `entry["exchange"]` — строки 683–685, 862–865. Далее все оценки и virtual trade используют зафиксированный `exchange`.
- При `low_liquidity` на ingest биржа выбирается без `get_contract_meta`: requested или первый preferred — строки 810–817.
- Многобиржевого TradePlan и выбора по глубине стакана в текущем коде нет.

**`self._lock` и I/O:**

- `self._lock = threading.Lock()` создаётся в `__init__` — `runner.py:524`.
- **Сетевые HTTP-запросы и SQLite-вызовы в основных путях выполняются вне `self._lock`.** Лок используется только для коротких операций с памятью:
  - `_resolve_exchange` — только чтение/запись `_symbol_exchange` (668, 683, 686), HTTP `get_contract_meta` — вне lock;
  - ingest — lock вокруг проверки/записи `_pending` (851, 907), `save_market_event` и `has_evaluated_impulse` — вне lock;
  - `sync_from_radar_db` — lock только для `_last_seen_radar_event_id` (925–926, 946–948), `db.connect` — вне;
  - `step` — lock вокруг извлечения `eligible` (1740–1746), постановки обратно (1897, 2009), чтения shock времени (2047) и обновления daily счётчиков (2288); все HTTP/`storage.*` — вне;
  - `fast_scan_market` — lock вокруг циклов по `_fast_scan_snapshots`/last_emit (2406–2463), сам batch HTTP — до lock (2378);
  - `poll_open_trades` — сеть и `storage` вне lock, lock в конце при обновлении cooldown/daily (2774).
- **Однако атомарности проверки risk-условий и открытия позиции под одним lock нет:** `_risk_rejection_reason` читает `storage.get_open_virtual_trades()` вне lock (1716–1726), а `open_virtual_trade` вызывается позже вне lock (2242–2287). Это оставляет окно гонки при нескольких потоках/экземплярах runner (`HYPOTHESIS` для текущего рантайма, механизм `CODE_CONFIRMED`).
- SQLite: каждое обращение открывает своё соединение, `PRAGMA journal_mode=WAL`, `busy_timeout=15000` — `db.py:51–64`; долгих транзакций поверх HTTP нет.

**Рестарт процесса:**

- `_pending` — обычный dict в памяти — `runner.py:525`; `self._last_seen_radar_event_id = 0` — строка 533.
- `_restore_state()` при старте восстанавливает только cooldowns/loss streak из последних закрытых сделок (`get_recent_closed_trades(limit=20)`) — `runner.py:550–593`. Очередь кандидатов из БД не восстанавливается.
- После рестарта `sync_from_radar_db` снова читает `radar_events` с `id > 0` (лимит 500), но `save_market_event` для уже сохранённых `event_id` возвращает `False` (`INSERT OR IGNORE`), поэтому они пропускаются (`if not is_new_event: continue`, строки 833–847). Следовательно, **неоценённые pending-кандидаты теряются при рестарте**, если для них не придёт новое событие с другим `event_id`.
- `_fast_scan_snapshots` и `_fast_scan_last_emit` также только в памяти — сбрасываются при рестарте (нет персистентности).

---

### Итоговая сводка подтверждённых по коду фактов (Gate 0)

- RefMid берётся из `bookTicker` Binance / `tickers` Bybit, **без** fallback на `lastPrice/markPrice`; при падении или отключении reference `ref_mid_price=None`, desync не проверяется.
- Reference-свечи, RefMid и execution-quote запрашиваются **последовательно** и не синхронизированы; `QuoteSkew`/RTT/request-response timestamp не вычисляются.
- `quote.ts` при отсутствии или будущем биржевом timestamp подменяется локальным `now`; `STALE_QUOTE` может не сработать; при старом timestamp — срабатывает необратимо.
- Spread% считается по **integer ticks** без округления до сравнения; отображение `%.2f` может показывать `0.00%`/`0.04%`, не отражая точное значение порога; равенство bid/ask после округления в ticks допускается.
- `_RETRYABLE_REJECT_REASONS` — ровно 9 кодов; `VENUE_PRICE_DESYNC`, `SPREAD_TOO_HIGH`, `STALE_QUOTE`, `LOW_LIQUIDITY_24H`, `CANDLE_DELAY_TIMEOUT`, любые `MarketDataError` и остальные отказы не retryable.
- `engine.analyze()` вызывается **до** проверки `VENUE_PRICE_DESYNC`; desync перезаписывает как SIGNAL, так и любой свечной отказ; этим объясняется заполненность ATR%/RVOL/Impulse ATR в таких строках.
- При fast-scan событии внутри минуты (например 12:00:22) первая проверка идёт почти сразу, `candles[-1]=12:00`, все k дают `EVENT_CANDLE_MISMATCH`; k=2 достижим с 12:01, k=3 — с 12:02; `limit=28` достаточно для 26 свечей k=3; при номинальном цикле `max_eval=12:05` не режет k=3, но TTL 30с и неретраябельные отказы могут уничтожить кандидата до формирования k=2/k=3.
- Биржа исполнения выбирается и фиксируется на ingest по `get_contract_meta`, без сравнения стакана; `self._lock` не удерживается во время HTTP/SQLite; pending-очередь не переживает рестарт процесса.

---

# Шаг 0.3 — Безопасная read-only выгрузка статистики боевой SQLite с VPS

## Запрос пользователя

Подключиться по SSH к VPS `<VDS_IP>` и выполнить read-only Python-скрипт, открывающий `/opt/projects/hudozhnik/data/hudozhnik.db` в режиме `?mode=ro`, учитывающий реальные имена/типы столбцов, читающий только белый список несекретных параметров `APC_*` / `RADAR_*` и собирающий статистику за последние 24 часа и за весь период `strategy_version = '1.2.1'`. Полный текст скрипта приведён в Приложении A.

## Ответ ассистента

## Шаг 0.3 выполнен — read-only выгрузка с VPS

Подключение: `root@<VDS_IP>`. Скрипт выполнен без изменений, БД открыта как `?mode=ro`.

**Снимок:** `2026-12-20T14:17:15+00:00` (17:17:15 МСК)  
**Сервис:** `hudozhnik.service` — `active`  
**Схема БД:** `user_version = 12`  
**Секреты:** в вывод попали только белые ключи `APC_*` / `RADAR_*`; токены, ключи и `*_CHAT_IDS` не выводились.

> БД живая: во время аудита таблица `apc_evaluations` продолжила пополняться. Ниже — снимок первичного запуска скрипта; повторное read-only чтение чуть позже уже дало +2 строки (`VENUE_PRICE_DESYNC` 135, `LOW_LIQUIDITY_24H` 124), поэтому числа являются срезом на указанный момент.

### Фактические параметры APC на VPS

Из безопасного белого списка:

- `APC_ENABLED=true`
- `APC_POLL_INTERVAL_SEC=2`
- `APC_EVENT_GRACE_SEC=185`
- `APC_ENTRY_TTL_SEC=30`
- **`APC_MAX_QUOTE_AGE_SEC=3`** (не code-default 5)
- `APC_MAX_SPREAD_PCT=0.04`
- `APC_MAX_ATR_PCT=2.20`
- `APC_MIN_VOL_24H_USD=15000000`
- `APC_MAX_ABS_FUNDING_PCT=0.05`
- `APC_MAX_VENUE_DESYNC_PCT=0.08`
- `APC_REFERENCE_EXCHANGES=binance,bybit`
- `APC_MIN_STOP_TO_FRICTION_RATIO=4.0` (не code-default 2.2)
- `APC_MIN_EXECUTION_SCORE=70`
- `APC_TRADE_TIMEOUT_SEC=1200`
- `APC_SHADOW_MAX_OPEN_POSITIONS=8`
- `APC_SHADOW_MAX_TRADES_PER_DAY=50`
- `APC_FAST_SCAN_INTERVAL_SEC=10`
- `APC_FAST_SCAN_MIN_MOVE_PCT=1.20`
- `APC_HTF_WALL_TP1_RATIO=0.85`
- `APC_BTC_SHOCK_5M_PCT=0.90`
- `APC_BTC_SHOCK_1M_RANGE_PCT=0.50`
- `APC_BTC_SHOCK_COOLDOWN_SEC=300`

### 1. `radar_events` за 24 часа — 2457 событий

| Источник | Тип | Кол-во | Уникальных символов |
|---|---|---:|---:|
| market | PUMP | 978 | 63 |
| market | DUMP | 894 | 42 |
| market | VOLUME_SURGE | 294 | 41 |
| binanceliquidations | LIQUIDATION | 191 | 19 |
| bybitliquidations | LIQUIDATION | 66 | 3 |
| cryptoarsenal | BUY_SPIKE | 24 | 20 |
| cryptoarsenal | SELL_SPIKE | 8 | 8 |
| cryptoarsenal | LIQUIDATION | 1 | 1 |
| cryptoarsenal | OI_SPIKE | 1 | 1 |

### 2. `apc_market_events` — 713 событий, все в пределах 24 ч

- Всего за всё время: **713**
- За 24 ч: **713**, уникальных символов **63**
- Распределение по бирже (из breakdown):
  - `bingx`: **645**
  - `bitunix`: **64**
  - `weex`: **4**
- Основные источники: `market` (PUMP/DUMP/VOLUME_SURGE), `apc_fast_scan` (PRICE_IMPULSE_UP/DOWN), `cryptoarsenal` (BUY_SPIKE/SELL_SPIKE).

### 3. `apc_evaluations` — все версии

| Версия | Статус | Кол-во | Символов | Первый eval | Последний eval |
|---|---|---:|---:|---:|---:|
| 1.0.0 | REJECTED | 178 | 30 | 1797715624 | 1797744124 |
| 1.1.0 | REJECTED | 148 | 24 | 1797744451 | 1797762483 |
| 1.2.1 | REJECTED | **352** | **49** | 1797762601 | 1797776221 |

Все **678** записей имеют статус `REJECTED`. Статусов `SIGNAL` нет ни у одной версии.

Версия `1.2.1` работает с ~`2026-12-20 10:30:01 UTC` по `14:17:01 UTC`; все её 352 оценки попадают в последние 24 часа, поэтому **`v121_24h` и `v121_all` полностью совпали**.

### 4. Причины отказов v1.2.1 (352 оценки)

| Статус | Причина | Оценок | Солей | Доля |
|---|---|---:|---:|---:|
| REJECTED | **VENUE_PRICE_DESYNC** | **134** | 17 | **38.07%** |
| REJECTED | **LOW_LIQUIDITY_24H** | **122** | 25 | **34.66%** |
| REJECTED | SPREAD_TOO_HIGH | 30 | 7 | 8.52% |
| REJECTED | SIGNAL_EXPIRED | 24 | 21 | 6.82% |
| REJECTED | LOW_RELATIVE_VOLUME | 19 | 11 | 5.40% |
| REJECTED | EXCHANGE_HTTP_ERROR | 9 | 4 | 2.56% |
| REJECTED | ATR_OUT_OF_RANGE | 7 | 2 | 1.99% |
| REJECTED | WEAK_IMPULSE_BODY | 4 | 4 | 1.14% |
| REJECTED | IMPULSE_OUT_OF_RANGE | 1 | 1 | 0.28% |
| REJECTED | INVALID_PULLBACK | 1 | 1 | 0.28% |
| REJECTED | PULLBACK_OUT_OF_RANGE | 1 | 1 | 0.28% |

По биржам (v1.2.1):
- `bingx`: **330** оценок
- `bitunix`: **22**
- `weex`: **0**

### 5. Достигнутые метрики и воронка

По 352 оценкам v1.2.1:

| Показатель | Кол-во |
|---|---:|
| Всего оценок | 352 |
| Есть `spread_pct` | 221 |
| `spread_pct` ровно 0 | **0** |
| `spread_pct > 0.04` | 58 |
| Есть `atr_pct` | 153 |
| `atr_pct` в [0.05; 2.20] | 140 |
| Есть `rvol` | 89 |
| `rvol >= 2.0` | 19 |
| Есть `impulse_atr` | 89 |
| `impulse_atr` в [1.8; 6.0] по скрипту | 10 |
| Есть `pullback_ratio` | **2** |
| Есть `stop_pct` | **0** |
| Есть `score` | **2** |
| `score >= 70` | **1** |
| `VENUE_PRICE_DESYNC` с pullback/score | **1** |
| Финальных `SIGNAL` | **0** |

Важно: скриптовый фильтр `impulse_atr in [1.8; 6.0]` шире фактического диапазона движка (`min_impulse_atr=1.8`, `max_impulse_atr=4.5`), поэтому 10 — не точное число прошедших фильтр. Показатель `pullback_candles` встречается 141 раз, но это только номер проверяемой k-гипотезы внутри `analyze`, а не факт валидного отката.

Квантили метрик v1.2.1:

| Метрика | N | min | p10 | median | p90 | p95 | max |
|---|---:|---:|---:|---:|---:|---:|---:|
| `spread_pct` | 221 | 0.000212 | 0.004273 | 0.008163 | 0.065927 | 0.074212 | 0.228885 |
| `atr_pct` | 153 | 0.04893 | 0.181419 | 0.961188 | 2.129891 | 2.637858 | 3.522664 |
| `rvol` | 89 | 0.246036 | 0.489971 | 1.234547 | 4.707652 | 10.540706 | 49.734619 |
| `impulse_atr` | 89 | 0.0 | 0.049941 | 0.440578 | 1.961646 | 2.349425 | 16.219042 |
| `pullback_ratio` | 2 | 0.349315 | — | 0.488090 | — | — | 0.626866 |
| `pullback_candles` | 141 | 1 | 1 | 1 | 2 | 2 | 3 |
| `stop_pct` | 0 | — | — | — | — | — | — |
| `score` | 2 | 65 | — | 70 | — | — | 75 |

Полей `desync_pct`, `venue_desync_pct`, `basis_pct`, `ref_mid`, `exec_mid`, `quote_skew_ms` в текущей схеме `apc_evaluations` нет — выгрузка вернула `NOT_AVAILABLE_IN_CURRENT_SCHEMA`.

### 6. Виртуальные сделки

`virtual_trades_by_version` — пустой список: таблица `apc_virtual_trades` пуста. Ни одной виртуальной сделки нет ни по одной версии.

### 7. Что подтверждено данными

1. **DATA_CONFIRMED:** сделок нет из-за каскада финальных отказов; `apc_virtual_trades` пуста, статусов `SIGNAL` в `apc_evaluations` нет ни у одной версии.
2. **DATA_CONFIRMED:** для v1.2.1 доминируют `VENUE_PRICE_DESYNC` (134/352, 38.07%) и `LOW_LIQUIDITY_24H` (122/352, 34.66%).
3. **DATA_CONFIRMED:** только 2 оценки дошли до расчёта `pullback_ratio`/`score`; единственная запись с `score>=70`, попавшая под `VENUE_PRICE_DESYNC`, — `RIVERUSDT` (score 75, grade B, pullback_ratio 0.349). У неё `stop_pct=null`, то есть движок не дошёл до этапа stop/friction; `VENUE_PRICE_DESYNC` перезаписал финальную причину по коду runner.
4. **DATA_CONFIRMED:** `spread_pct` ровно 0 среди 221 записи нет. Значит, отображение `0.00%` в Telegram — следствие форматирования `%.2f` (минимум 0.000212%), а не схлопывания bid==ask в зафиксированных оценках.
5. **DATA_CONFIRMED + CODE_CONFIRMED:** из 58 строк с `spread_pct > 0.04` финальную причину `SPREAD_TOO_HIGH` имеют только 30. Повторный read-only cross-tab показал: 30 `SPREAD_TOO_HIGH`, 22 `VENUE_PRICE_DESYNC`, 6 `SIGNAL_EXPIRED`. Это согласуется с порядком проверок в коде: `SIGNAL_EXPIRED` проверяется раньше spread, а `VENUE_PRICE_DESYNC` перезаписывает результат после `analyze`.
6. **DATA_CONFIRMED:** `SIGNAL_EXPIRED` — 24 финальных отказа (6.82%, 21 символ). Это не retryable-код; факт истечения TTL подтверждён, но причины задержки (сеть/цикл/очередь) в БД не записаны.
7. **DATA_CONFIRMED:** 131 строка без `spread_pct` = 122 `LOW_LIQUIDITY_24H` + 9 `EXCHANGE_HTTP_ERROR`; это соответствует отказам до входа в `engine.analyze`.
8. **Ограничение наблюдаемости:** `event_multiplicity` показывает 352 строки на 352 различных `event_id`, 0 событий с несколькими строками. Промежуточные retry-попытки в `apc_evaluations` не сохраняются — таблица фиксирует только финальный результат, поэтому по ней нельзя посчитать число попыток k=1/k=2/k=3.

### 8. Что пока остаётся гипотезой

- **HYPOTHESIS:** являются ли 134/135 `VENUE_PRICE_DESYNC` реальным расхождением цен или артефактом несогласованных по времени RefMid/Quote и маппинга `price_scale`. В БД нет `ref_mid`, `exec_mid`, `desync_pct`, `quote_ts`, RTT — проверить величину и источник расхождения по текущей схеме нельзя.
- **HYPOTHESIS:** значительная часть отказов происходит до формирования полноценного сетапа: 133 из 134 desync-строк не имеют `pullback_ratio`/`score`; однако из-за перезаписи причины нельзя утверждать, что все они стали бы сигналом без desync-фильтра.
- **HYPOTHESIS:** вклад `SIGNAL_EXPIRED` связан с задержкой последовательных HTTP-запросов/цикла; в БД нет `loop latency`/`request_sent_ts`, поэтому причина не измерена.
- **HYPOTHESIS:** возможные проблемы reference-маппинга для `BTWUSDT`, `JELLYJELLYUSDT`, `OUSDT`, `1000PEPEUSDT` не подтверждены и не опровергнуты данными — в схеме отсутствуют reference symbol/scale.

**Изменений на VPS не вносилось:** миграций нет, сервис не перезапускался, БД открывалась только на чтение.

---

# Шаг 0.4 — GATE 0 — ROOT CAUSE REPORT

## Запрос пользователя

Подготовить подробный структурированный отчёт GATE 0 — ROOT CAUSE REPORT:

1. Baseline Environment & Tests.
2. Code Audit Answers (Items 1–9).
3. Production SQLite Evidence (24h & full v1.2.1).
4. Root Cause Registry строго по RULE 02.
5. Gate 0 Status: готовность к Этапу 1 (v1.2.2 — Price Synchronization) и список узлов для v1.2.2 и v1.2.3.
После выдачи отчёта остановиться и ждать подтверждения перед любыми изменениями рабочего кода.

## Ответ ассистента

# GATE 0 — ROOT CAUSE REPORT

**Проект:** `tradingai-app`  
**Ветка:** `feat/apc-tg-shadow`  
**Режим:** STRICT SHADOW ONLY  
**Статус Gate 0:** аудит завершён, изменения кода не вносились, ожидается подтверждение перед Этапом 1.

---

## 1. Baseline Environment & Tests

| Параметр | Фактическое значение |
|---|---|
| Ветка | `feat/apc-tg-shadow` |
| HEAD | `6482341` |
| `git status --short` | `?? docs/APC_ENGINEERING_RULES.md` |
| `python -m pytest -q -W error` | **409 passed, 5 subtests passed** |
| failed | 0 |
| skipped | 0 |
| время прогона | ~50.8 s |
| новых тестов в Gate 0 | 0 (код не менялся) |

Примечание: при финализации процесса остаётся пре-существующий `ResourceWarning: unclosed SSLSocket` вне APC-тестов; он не приводит к падению прогона.

Рабочее дерево содержит только разрешённый файл регламента. Боевой `.env`, БД, сервис, `backend/`, `bot/`, `webapp/`, `deploy/`, `tests/` не изменялись.

**SQLite-снимок для отчёта:** `2026-12-20T14:22:05+00:00` (17:22:05 МСК), `hudozhnik.service = active`, `PRAGMA user_version = 12`. Дополнительный read-only cross-tab выполнен в `14:23:05 UTC`; БД живая, поэтому счётчики между снимками могут отличаться на 1–2 строки.

---

## 2. Code Audit Answers (Items 1–9)

### 2.1 Источник RefMid и `VENUE_PRICE_DESYNC`

**CODE_CONFIRMED.**

- RefMid формируется в `APCMarketDataProvider._fetch_reference_mid` — `market_data.py:943–983`:
  - Binance: `GET /fapi/v1/ticker/bookTicker?symbol=ref_symbol` — строки 950–958.
  - Bybit: `GET /v5/market/tickers?category=linear&symbol=ref_symbol` — строки 960–966.
  - bid/ask берутся только `_extract_bid_ask_from_row` — `market_data.py:384–395`: пары `bidPrice/askPrice`, `bid1Price/ask1Price`, `bid/ask`, `bestBid/bestAsk`.
  - Формула RefMid:
    ```python
    ((bid + ask) / Decimal(2)) * price_scale
    ```
    строка 983.
  - Fallback на `lastPrice`, `markPrice` или `candle.close` в `_fetch_reference_mid` **отсутствует**; при отсутствии bid/ask возвращается `None` — строки 979–981.
- В runner `ref_mid_price` инициализируется `None` и присваивается только из третьего элемента `fetch_reference_1m_candles` — `runner.py:1803–1855`, строка 1831. Fallback execution-свечей обнуляет `ref_mid_price` — строка 1855.
- Проверка desync — `runner.py:1932–1951`:
  ```python
  exec_mid_price = (quote.bid_ticks + quote.ask_ticks) / 2 * meta.tick_size
  desync_pct = abs(exec_mid_price - ref_mid_dec) / ref_mid_dec * 100
  ```
  `exec_mid_price` считается по **целым ticks**, уже округлённым `ROUND_HALF_UP` при получении quote; `ref_mid_dec` не округляется до тика execution-биржи.
- Порог по умолчанию: `max_venue_desync_pct=0.08` — `runner.py:173`, env `APC_MAX_VENUE_DESYNC_PCT` — строка 290. В production установлено `APC_MAX_VENUE_DESYNC_PCT=0.08`.
- Если RefMid получить не удалось, проверка desync фактически пропускается (`ref_mid_price=None`).
- Отдельно: при ошибке RefMid без срабатывания circuit-breaker возвращается `mid=None` с текущими reference-свечами — `market_data.py:1066–1070`. При срабатывании breaker — переход к следующей reference-бирже.

### 2.2 Синхронность HTTP, `quote.ts`, `STALE_QUOTE`, `QuoteSkew`

**CODE_CONFIRMED.**

Порядок запросов полностью последовательный:

1. `get_contract_meta(exchange, symbol)` при необходимости — `runner.py:1809–1810`.
2. `fetch_reference_1m_candles` — reference-свечи по перебору `binance → bybit` и вариантов символа: `market_data.py:1033–1079`, `market_data.py:996–1030`.
3. После свечей — HTTP RefMid: `market_data.py:1061–1065`.
4. Затем runner фильтрует свечи и вызывает `fetch_best_quote` — `runner.py:1889–1918`.
5. Для Bitunix при отсутствии bid/ask в tickers — второй последовательный HTTP к depth — `market_data.py:1563–1589`.

Параллельных HTTP-запросов внутри `step()` и `fetch_reference_1m_candles` нет. Reference-свечи, RefMid и execution-quote не синхронизированы по времени.

**`quote.ts`:**

- `_fetch_quote_row` возвращает значение первого присутствующего поля из `_TIMESTAMP_KEYS = ("timestamp", "time", "ts", "T", "quoteTime", "quote_ts", "serverTime")` — `market_data.py:65`, `market_data.py:1541–1589`.
- `_timestamp_to_sec` переводит секунды/миллисекунды/микросекунды — `market_data.py:309–318`.
- `fetch_best_quote` — `market_data.py:1528–1533`:
  ```python
  ts = _timestamp_to_sec(raw_ts)
  if ts is None or ts > now_sec:
      quote_ts = now_sec
  else:
      quote_ts = ts
  ```
- `now_sec` — локальное `now`, зафиксированное в начале `step()`; фактическое время завершения HTTP не измеряется. При отсутствии timestamp или будущем timestamp локальное время подменяет биржевое.
- `Quote` содержит только `ts`, `bid`, `ask` — `engine.py:136–142`. `QuoteSkew` в миллисекундах **не вычисляется вообще**; полей `request_sent_ts`, `response_received_ts`, `network_rtt`, `quote_age`, `quote_time_skew`, `exchange_event_ts`, `timestamp_reliability` в коде нет.
- Проверка в `engine.analyze` — `engine.py:913–916`:
  ```python
  if not (confirmation.ts <= quote.ts <= now):
      return _reject("INVALID_QUOTE_TIME", early_metrics)
  if now - quote.ts > config.max_quote_age_sec:
      return _reject("STALE_QUOTE", early_metrics)
  ```
- Default в runner: 5 с; production env: **`APC_MAX_QUOTE_AGE_SEC=3`**.
- Следствие: при отсутствии/будущем timestamp `quote.ts = now` и `STALE_QUOTE` фактически не срабатывает; сетевая задержка и skew маскируются. При старом timestamp `STALE_QUOTE` является не retryable-отказом (см. п. 2.7).

**Биржевые timestamp-поля (фактически читаемые кодом):**

| Биржа / роль | Что читается |
|---|---|
| Binance / reference | Время свечей — open time из kline (`row[0]` / `_KLINE_TS_KEYS`), `market_data.py:329–353`; у `bookTicker` timestamp для RefMid не читается. |
| Bybit / reference | Время свечей — open time; у `tickers` timestamp для RefMid не читается. |
| WEEX / execution | `bookTicker`; timestamp ищется через общий `_TIMESTAMP_KEYS` — `market_data.py:1550`. Тест подтверждает поле `"time"`. |
| BingX / execution | `ticker`; timestamp ищется через `_TIMESTAMP_KEYS` — `market_data.py:1561`. Тест подтверждает `"timestamp"` и fallback в `now` для будущего значения. |
| Bitunix / execution | `tickers` — timestamp по `_TIMESTAMP_KEYS`; depth — только из `depth_payload["data"]` — `market_data.py:1570–1588`. В тестах timestamp отсутствует → `now`. |
| Batch tickers fast-scan | Timestamp не читается; `event_ts=received_ts=now` — `runner.py:2452–2453`. |

### 2.3 Маппинг символов и `price_scale`

**CODE_CONFIRMED (механизм).**

- Нормализация execution-символа: верхний регистр, удаление `CMT_` и не-алфавитно-цифровых символов, добавление `USDT` при отсутствии суффикса — `market_data.py:101–109`; аналогично в runner — `runner.py:302–310`.
- Специальной таблицы соответствий для `BTWUSDT`, `JELLYJELLYUSDT`, `OUSDT` и др. нет.
- `_api_symbol` добавляет формат `BASE-QUOTE` только для BingX — `market_data.py:557–561`.
- `_reference_variants` — `market_data.py:495–503`:
  ```python
  variants = [(compact, Decimal("1"))]
  base, quote = _split_pair(compact)
  if base.startswith("1000") and len(base) > 4:
      variants.append((f"{base[4:]}{quote}", Decimal("1000")))
  else:
      variants.append((f"1000{base}{quote}", Decimal("0.001")))
  ```
- Порядок попыток: cached resolution, затем variants; берётся первый вариант с непустыми свечами — `market_data.py:996–1030`. Разрешённые reference symbol/scale кэшируются на `spec_ttl_sec` (3600).
- `price_scale` применяется:
  - к OHLC свечей в `_parse_kline_row` до перевода в ticks — `market_data.py:360–369`;
  - к RefMid после усреднения bid/ask — `market_data.py:979–983`;
  - volume не масштабируется.
- `price_to_ticks` использует `ROUND_HALF_UP` — `engine.py:317–329`. Все свечи и execution bid/ask округляются до `exec_meta.tick_size`; RefMid остаётся Decimal без tick-квантования.

**Риски (`CODE_CONFIRMED` механизм, влияние `HYPOTHESIS`):**

1. При наличии на reference одновременно `PEPEUSDT` и `1000PEPEUSDT` первым выбирается прямое имя со scale `1`; это может не соответствовать execution-контракту. Тест подтверждает корректный сценарий `PEPEUSDT → 1000PEPEUSDT` со scale `0.001`, но не гарантирует отсутствие обоих контрактов.
2. Эвристика `1000` применима к любому имени, начинающемуся с `1000`, включая возможные `10000...`-инструменты.
3. Округление OHLC и bid/ask до tick execution-биржи даёт потерю точности; для дешёвых монет с крупным tick это может влиять на ATR, паттерн и `desync_pct`.
4. `ref_mid` не округляется до tick, а execution mid округляется через `quote.bid/ask` ticks; сравнение выполняется в разных точностях.

### 2.4 Источники bid/ask и Spread%

**CODE_CONFIRMED.**

- WEEX: `/capi/v3/market/ticker/bookTicker` — `market_data.py:22`, `market_data.py:1541–1550`.
- BingX: `/openApi/swap/v2/quote/ticker` — `market_data.py:28`, `market_data.py:1552–1561`.
- Bitunix: `/api/v1/futures/market/tickers`, при отсутствии bid/ask — `/api/v1/futures/market/depth?limit=5` — `market_data.py:33–34`, `market_data.py:1563–1589`.
- Во всех случаях bid/ask извлекаются `_extract_bid_ask_from_row`. Скрытого fallback на `lastPrice`/`markPrice` в пути `fetch_best_quote` нет: при отсутствии пары выбрасывается `MISSING_BID_ASK` — `market_data.py:1508–1527`. `lastPrice`/`markPrice` в `_QUOTE_KEYS` используются для распознавания payload, а не как bid/ask.
- Bid/ask переводятся в integer ticks `price_to_ticks` (`ROUND_HALF_UP`) — `market_data.py:1514–1527`. Проверка допускает `ask_ticks == bid_ticks`: отклоняется только `bid_ticks <= 0 or ask_ticks < bid_ticks`. Схлопывание в одинаковые ticks возможно.
- Spread в `engine.analyze` считается по integer ticks:
  ```python
  spread_pct = (200.0 * (quote.ask - quote.bid)) / (quote.ask + quote.bid)
  ```
  `engine.py:889–890`; то же в `compute_entry_and_friction` — `engine.py:456–471`.
- До сравнения spread не округляется. Условие отказа: `spread_pct > max_spread_pct`; равенство `0.04` проходит, так как проверка строгая `>`.
- В production `APC_MAX_SPREAD_PCT=0.04`.
- В notifier отображение — `f"{float(spread_pct):.2f}%"` — `notifier.py:274–275`, `notifier.py:753–754`. Поэтому `0.00%` может быть форматированием малого положительного значения, а `0.04%` — как значением у порога, так и округлением.

**DATA_CONFIRMED:** в снимке v1.2.1 среди 228 записей с `spread_pct` нет ни одного точного нуля (`zero_count=0`); минимум `0.000212%` отображается как `0.00%`. В production-выборке гипотеза «0.00% = схлопывание ticks в БД» данными не подтверждается; форматирование — подтверждённая причина отображения `0.00%`.

### 2.5 Жизненный цикл fast_scan и Radar-событий

**CODE_CONFIRMED.**

- Worker стартует в `bot/main.py:1027–1037`; цикл — `notifier.py:1086–1089`; `run_once` — `notifier.py:1054–1084`:
  1. `sync_from_radar_db`
  2. `fast_scan_market` раз в `fast_scan_interval_sec=10`
  3. `step`
  4. `poll_open_trades`
  
  `APC_POLL_INTERVAL_SEC=2` — `runner.py:286`.

**Fast_scan** — `runner.py:2367–2466`:

- Batch tickers через `market_data.py:1421–1495`; используется `last_price` (в т.ч. fallback на `last/close/markPrice/price`) для детекции события, не для execution quote.
- Снимки хранятся 90 с, событие формируется при движении от самого раннего снимка в окне 10–60 с — `runner.py:2406–2432`.
- Условия: `vol >= ref_vol`, `abs(move_pct) >= 1.20%`, троттлинг `_fast_scan_last_emit` — **180 с на символ в памяти процесса** — `runner.py:2437–2443`.
- Создаётся `PRICE_IMPULSE_UP/DOWN`, `event_ts=received_ts=now`, `source=apc_fast_scan` — строки 2444–2458; передаётся в `ingest_candidates` — строка 2466.

**Radar sync** — `runner.py:919–1074`:

- `radar_events` читаются с `id > _last_seen_radar_event_id`, лимит 500 — строки 925–948.
- `event_ts = _parse_ts(created_at)`, `received_ts = now` — строки 957–960, 1048–1055.
- Lookback 180 с, контекст 900 с; события старше cutoff отбрасываются — строки 950–960, 1014–1044.
- Триггерные типы: `PUMP/DUMP/VOLUME_SURGE` при `window_seconds is None or <=300`; `BUY_SPIKE/SELL_SPIKE` только при `window_seconds <=180` — строки 1034–1044.
- Market-события Радара формируются в `market.py:135–206` с `created_at=now_iso`; канальные — из Telegram-постов с датой поста или `utc_now_iso()` — `parsing.py:45`; запись — `db.py:1177–1230`.

**ingest_candidates** — `runner.py:731–917`:

- `event_ts` из `event_ts/ts/created_at`, иначе `now`; `received_ts` из `received_ts`, иначе `now` — строки 752–763.
- `impulse_close_ts` — `runner.py:463–467`:
  ```python
  if grace_sec > 0 and (event_ts % 60) < grace_sec:
      return (event_ts // 60) * 60
  return ((event_ts // 60) + 1) * 60
  ```
- `next_eval_ts, max_eval_ts = _eval_schedule(event_ts, now)` — `runner.py:709–729`:
  - `minute_floor = (event_ts // 60) * 60`;
  - `base_min_ts = minute_floor` при секунде события `<5`, иначе `minute_floor + 60`;
  - при `grace >= 60`: если `now - minute_floor <= entry_ttl_sec` (30), `next_eval_ts = minute_floor`, иначе `minute_floor + 60`;
  - `max_eval_ts = base_min_ts + 60 * (1 + max_pullback_candles)` (по умолчанию `+240 с`).
- `impulse_key = f"APC:{APC_VERSION}:{exchange}:{symbol}:{impulse_close_ts}"` — строки 850–856.
- Дедупликация: same `impulse_key`/same symbol+impulse_close в `_pending` либо `storage.has_evaluated_impulse` — строки 850–860, 907–915.
- `save_market_event` с `INSERT OR IGNORE` — `storage.py:19–58`; entry в `_pending` хранит `event_ts`, `received_ts`, `impulse_key`, `impulse_close_ts`, `confirmation_close_ts=next_eval_ts`, `next_eval_ts`, `max_eval_ts` — строки 862–915.
- `step()` выбирает записи с `now >= next_eval_ts` — `runner.py:1740–1746`.

**Анти-спам:** 180-секундный per-symbol троттлинг fast_scan (в памяти, не персистентный); dedupe pending по `impulse_key`/`symbol+impulse_close_ts`; `has_evaluated_impulse` по БД; окна Radar `lookback 180` и `window_seconds`.

### 2.6 Достижимость k=1, k=2, k=3

**CODE_CONFIRMED (номинальный сценарий).**

Для события fast_scan в **12:00:22** при `APC_EVENT_GRACE_SEC=185`, `max_pullback_candles=3`, `TTL=30`:

1. `ingest`: `impulse_close_ts = 12:00:00` (22 < 185) — `runner.py:463–467`.
2. `_eval_schedule`: `base_min_ts=12:01`; `now - minute_floor = 22 <= 30` → **`next_eval_ts=12:00:00`**, `max_eval_ts=12:01+240=12:05:00`. В том же цикле `run_once` сразу вызывается `step`; условие `now >= next_eval_ts` выполнено → **первая проверка возможна в ~12:00:22** — `runner.py:709–729`, `runner.py:1738–1746`.
3. `fetch_reference_1m_candles(limit=28)` запрашивает 28 закрытых свечей (внутренний `request_limit=30`) с `close_ts <= now`. На 12:00:22 последняя закрытая свеча — **`ts=12:00:00`** (минута 11:59–12:00) — `market_data.py:1005–1030`.
4. Runner фильтрует `candle.ts <= next_eval_ts` → `filtered_candles[-1]` = 12:00:00 — `runner.py:1889–1894`.
5. В `engine.analyze`:
   ```python
   event_upper = min(confirmation.ts + 1, impulse.ts + grace)
   if not (impulse.ts - 60 <= event.ts < event_upper): reject EVENT_CANDLE_MISMATCH
   ```
   `engine.py:944–955`.
   При `confirmation.ts=12:00:00` верхняя граница `12:00:01` для всех k; событие `12:00:22` не попадает → **все k=1,2,3 дают `EVENT_CANDLE_MISMATCH`**.
6. Код `EVENT_CANDLE_MISMATCH` retryable → `next_eval_ts += 60` → 12:01, 12:02, … — `runner.py:2002–2011`.

Достижимость по подтверждениям:
- 12:01: k=1 и k=2 проходят проверку привязки события; k=3 — нет (`impulse=11:57`, `impulse+grace=12:00:05`, событие 12:00:22 позже).
- 12:02: k=1, k=2, k=3 могут пройти; для k=3 `impulse=11:58`, `event_upper=min(12:02:01, 12:01:05)=12:01:05`, событие 12:00:22 попадает в окно.

**Ограничение свечей:** `analyze` требует `len(candles)>=24`; `window` = последние `21+max_pullback_candles+2 = 26` свечей; `max_k = min(max_pullback_candles, len(window)-23)` — `engine.py:880–885`, `engine.py:944–948`. Для k=3 нужно 26 свечей (21 H + impulse + 3 pullback + confirmation); `limit=28` даёт запас 2. **Гипотеза «28 свечей не хватает» опровергается кодом** при нормальной выдаче биржи.

**TTL / max_eval:**
- `max_eval_ts=12:05` допускает проверки 12:00…12:05; k=3 доступен на 12:02–12:05. max_eval не съедает окно k=3 при номинальном 2-секундном цикле.
- `engine` проверяет `now - confirmation.ts > entry_ttl_sec` → `SIGNAL_EXPIRED` — `engine.py:911–912`. Если step выполняется позже 30 с после закрытия подтверждающей свечи, кандидат окончательно умирает (не retryable).
- При отсутствии нужной свечи runner возвращает entry в pending без изменения `next_eval_ts`, если `now <= next_eval_ts + TTL`; иначе фиксирует `CANDLE_DELAY_TIMEOUT` — `runner.py:1894–1913`.

### 2.7 Отказы, сохраняющие кандидата, и отказы, завершающие наблюдение

**CODE_CONFIRMED.**

Кандидат остаётся в `_pending` с `next_eval_ts += 60`, только если `decision.status == "REJECTED"`/`signal is None`, `decision.reason` входит в `_RETRYABLE_REJECT_REASONS` **и** `next_eval_ts < max_eval_ts` — `runner.py:71–81`, `runner.py:2002–2011`. Список ровно из 9 кодов:

1. `EVENT_CANDLE_MISMATCH`
2. `NO_CONFIRMATION`
3. `LOW_CONFIRMATION_VOLUME`
4. `INVALID_PULLBACK`
5. `PULLBACK_OUT_OF_RANGE`
6. `LOW_RELATIVE_VOLUME`
7. `WEAK_IMPULSE_BODY`
8. `NO_BREAKOUT`
9. `IMPULSE_OUT_OF_RANGE`

Дополнительно: ветка `CANDLE_DELAY` возвращает entry в pending **без изменения** `next_eval_ts` при `now <= next_eval_ts + TTL` — строки 1894–1900.

**Немедленно завершают наблюдение и пишут финальный `REJECTED`:**

1. На ingest:
   - `LOW_LIQUIDITY_24H` — `runner.py:896–899`;
   - `SIGNAL_EXPIRED` при `now > next_eval_ts + TTL` — строки 901–905.
2. Risk-проверки: `APC_PAUSED`, `LOSS_STREAK_COOLDOWN`, `SYMBOL_COOLDOWN`, `MAX_OPEN_POSITIONS`, `MAX_ASSET_POSITIONS`, `MAX_DAILY_TRADES`, `MAX_DAILY_LOSS` — `runner.py:1708–1736`.
3. Повторный `LOW_LIQUIDITY_24H` — строки 1776–1791.
4. Любой `MarketDataError.code` на этапах meta/reference/execution candles/quote:
   - meta — 1809–1822;
   - reference candles или fallback — 1836–1886;
   - quote — 1915–1930.
   Коды провайдера: `SYMBOL_NOT_FOUND`, `MISSING_CONTRACT_SPEC`, `UNSUPPORTED_EXCHANGE`, `EXCHANGE_HTTP_ERROR`, `INVALID_EXCHANGE_PAYLOAD`, `MISSING_BID_ASK`.
5. `CANDLE_DELAY_TIMEOUT` — строки 1901–1913.
6. `VENUE_PRICE_DESYNC` — строки 1982–2001.
7. Неретраябельные причины `engine.analyze`: `INVALID_CONFIG`, `NOT_ENOUGH_CANDLES`, `INVALID_CANDLE`, `INVALID_QUOTE`, `INVALID_EVENT_DIRECTION`, `INVALID_EVENT_TIME`, `CANDLE_GAP`, `FUTURE_CANDLE`, `SIGNAL_EXPIRED`, `INVALID_QUOTE_TIME`, `STALE_QUOTE`, `SPREAD_TOO_HIGH`, `NO_SETUP`, `INVALID_ATR`, `ATR_OUT_OF_RANGE`, `INVALID_BASE_VOLUME`, `INVALID_IMPULSE`, `DIRECTION_CONFLICT`, `EXCESS_PULLBACK_VOLUME`, `INVALID_PRICE`, `ENTRY_TOO_FAR`, `INVALID_STOP`, `STOP_OUT_OF_RANGE`, `STOP_DOMINATED_BY_FRICTION`, `TARGET_TOO_FAR`, `INVALID_TARGET`, `SCORE_BELOW_MIN_EXECUTION` — `engine.py:19–64`, `engine.py:866–1267`. (`INSUFFICIENT_NET_RR` объявлен в enum, но в текущем `analyze` не возвращается.)
8. Retryable-код при `next_eval_ts >= max_eval_ts` → финальный `REJECTED` с лучшим `best_decision` — строки 2012–2035.
9. После найденного сигнала: `BTC_VOLATILITY_SHOCK` (2047–2067), `FUNDING_OVERHEATED` (2070–2097), `BTC_ADVERSE_MOVE` (2099–2127), `HTF_WALL_AHEAD` (2129–2155), `INVALID_POSITION_SIZE` (2157–2180, 2207–2230).

**«Тихие» ветки без строки `REJECTED`:**
- `has_evaluated_impulse(impulse_key)` после сигнала → `continue` — строки 2041–2042;
- `_resolve_exchange` не нашёл контракт → `continue` — 819–822;
- дубликат события/pending/evaluated impulse → `continue` — 846–860;
- `save_market_event` вернул `False` (событие уже есть) → 833–847.

### 2.8 Порядок проверок

**CODE_CONFIRMED.**

В `step()`:

1. `_update_btc_shock(now)` до цикла по кандидатам — `runner.py:1748`, функция 1278–1300.
2. Risk cooldown/лимиты — 1749–1762.
3. Liquidity — 1766–1791.
4. Meta/reference candles + `ref_mid_price` — 1799–1886; ожидание свечи — 1889–1913.
5. `fetch_best_quote` — 1915–1930.
6. **Расчёт флага `venue_desync_exceeded`** — 1932–1951 (отказ ещё не фиксируется).
7. `Event`, context features, `lot_spec` — 1953–1972.
8. **`analyze(...)`** — 1973–1981.
9. Если desync-флаг истинен — фиксируется `REJECTED VENUE_PRICE_DESYNC` с `signal=decision.signal, metrics=decision.metrics, meta=meta` — 1982–2001.
10. Разбор `decision` (retry/final) — 2002–2035.
11. Пересчёт `impulse_key` при наличии сигнала — 2037–2045.
12. `BTC_VOLATILITY_SHOCK` — 2047–2067.
13. `FUNDING_OVERHEATED` — 2070–2097.
14. `BTC_ADVERSE_MOVE` — 2099–2127.
15. `HTF_WALL_AHEAD` — 2129–2155.
16. Проверка плана/размера, открытие virtual trade — 2157–2287.

**Почему у `VENUE_PRICE_DESYNC` заполнены ATR%/RVOL/Impulse ATR:** `analyze` уже выполнен до проверки desync; `_record_evaluation` получает `signal=decision.signal` and `metrics=decision.metrics` (строки 1983–1990). Если analyze вернул `SIGNAL`, метрики берутся из signal; если rejection — из metrics, рассчитанных до стадии отказа.

**Перезаписывает ли `VENUE_PRICE_DESYNC` другой результат:** да. Проверка `if venue_desync_exceeded` выполняется раньше разбора `decision`:
- найденный `SIGNAL` превращается в `REJECTED VENUE_PRICE_DESYNC`;
- свечной отказ (например, `SPREAD_TOO_HIGH`, `EVENT_CANDLE_MISMATCH`, `STALE_QUOTE`) заменяется причиной `VENUE_PRICE_DESYNC` в `apc_evaluations` и уведомлении.
- Исключение при расчёте desync оставляет флаг `False` — строки 1950–1951.

### 2.9 Выбор биржи, `self._lock`, рестарт

**CODE_CONFIRMED.**

- Биржа исполнения выбирается **на ingest** в `_resolve_exchange` — `runner.py:666–689`. Порядок: `candidate["exchange"]` → cached `_symbol_exchange[symbol]` → `preferred_exchanges=("bingx","bitunix","weex")`. Для каждого вызывается `get_contract_meta`; первый успешный фиксируется в `_symbol_exchange` и `entry["exchange"]`. Качество стакана/спред не сравниваются.
- При `low_liquidity` на ingest биржа выбирается без `get_contract_meta`: requested или первый preferred — строки 810–817.
- `self._lock = threading.Lock()` создаётся в `__init__` — `runner.py:524–533`.
- В основных путях **HTTP и SQLite выполняются вне `self._lock`**: lock используется для коротких операций с памятью (`_pending`, `_symbol_exchange`, `_last_seen_radar_event_id`, fast-scan snapshots, cooldown/daily counters) — см. строки 668, 683–686, 851, 907, 925–948, 1740–1746, 1897, 2009, 2047, 2288, 2406–2463, 2774.
- Механизм неатомарен: `_risk_rejection_reason` читает `storage.get_open_virtual_trades()` вне lock (1716–1726), `open_virtual_trade` вызывается позже вне lock (2242–2287). При нескольких потоках/экземплярах runner возможна гонка при проверке лимитов и открытии (impact — HYPOTHESIS).
- SQLite: каждое обращение открывает соединение, `journal_mode=WAL`, `busy_timeout=15000` — `db.py:51–64`; долгих SQLite-транзакций поверх HTTP нет.
- `_pending` — in-memory dict; `_last_seen_radar_event_id=0`; `_restore_state()` восстанавливает только cooldowns/loss streak из последних закрытых сделок (`get_recent_closed_trades(limit=20)`) — `runner.py:525–593`. Pending-очередь при рестарте не восстанавливается. Повторный `sync_from_radar_db` читает `radar_events` с id>0, но уже сохранённые `event_id` игнорируются через `save_market_event` (`INSERT OR IGNORE`), поэтому неоценённые pending-кандидаты теряются. Fast-scan snapshots/last_emit также теряются.

---

## 3. Production SQLite Evidence (24h & full v1.2.1)

Источник: `/opt/projects/hudozhnik/data/hudozhnik.db`, открытие `file:...?mode=ro`.  
Снимок: `2026-12-20T14:22:05+00:00`.  
`PRAGMA user_version = 12`; код `db.py:37` — `SCHEMA_VERSION = 12`.  
`hudozhnik.service = active`.

### 3.1 Фактическая схема таблиц

**`radar_events`:**

```text
id, source, external_id, symbol, event_type, direction, price,
change_pct, spike_vol_usd, vol_24h_usd, window_label, meta_json, created_at
```

**`apc_market_events`:**

```text
id, event_id, exchange, symbol, market, event_type, direction,
event_ts, received_ts, source, raw_payload_json, created_at
```

**`apc_evaluations`:**

```text
id, event_id, impulse_key, impulse_close_ts, signal_id, strategy_version,
config_hash, exchange, symbol, side, eval_ts, status, rejection_reason,
atr, atr_pct, rvol, impulse_atr, pullback_ratio, spread_pct, cost_ticks,
tick_size, oi_change_pct, funding_rate_pct, score, grade, data_coverage,
entry_price, stop_loss_price, take_profit_price, net_rr, pullback_candles,
stop_pct, total_friction_ticks, cost_stop_ticks, cost_tp_ticks,
tp1_price, tp2_price, sl_stage1_price, be_trigger_price,
lot_split_degraded, lot_step_distortion
```

**`apc_virtual_trades`:**

```text
id, signal_id, event_id, exchange, symbol, side, tick_size,
entry_ticks, stop_loss_ticks, take_profit_ticks, exit_ticks,
signal_ts, entry_ts, exit_ts, planned_entry, actual_entry, actual_exit,
stop_loss, take_profit, quantity, notional_usd, fee_bps_per_side,
gross_pnl_usd, commission_usd, net_pnl_usd, initial_risk_usd,
result_r, mae_pct, mfe_pct, duration_sec, status, exit_reason,
tp1_ticks, be_stop_ticks, tp1_price, be_stop_price, tp1_fraction,
tp1_hit, tp1_exit_ticks, tp1_exit_price, tp1_exit_ts,
strategy_version, score, grade, stop_pct, risk_pct, pullback_candles,
exit_stage, current_sl, sl_armed_ts, sl_stage1, be_trigger, tp2,
qty_step, tp1_steps, tp2_steps, runner_steps, remaining_steps,
tp2_exit_price, tp2_exit_ticks, tp2_exit_ts,
realized_gross_pnl_usd, realized_commission_usd,
lot_split_degraded, lot_step_distortion, last_trail_candle_ts, atr_ticks
```

### 3.2 Воронка входа (счётчики сущностей)

Это счётчики разных сущностей, а не строгое преобразование 1:1.

| Уровень | 24 часа | Всё время | Примечание |
|---|---:|---:|---|
| `radar_events` | **2465** | — | 24h breakdown ниже |
| `apc_market_events` | **723** | **723** | 63 уникальных символа |
| `apc_evaluations` v1.2.1 | **362** | **362** | v1.2.1 стартовала 10:30 UTC, все строки в 24h |
| `apc_evaluations` все версии | — | **688** | 178 + 148 + 362 |
| `apc_virtual_trades` | **0** | **0** | ни одной сделки |

**`radar_events` за 24 часа (2465):**

| source | event_type | count | uniq_sym |
|---|---|---:|---:|
| market | PUMP | 985 | 63 |
| market | DUMP | 894 | 43 |
| market | VOLUME_SURGE | 295 | 41 |
| binanceliquidations | LIQUIDATION | 191 | 19 |
| bybitliquidations | LIQUIDATION | 66 | 3 |
| cryptoarsenal | BUY_SPIKE | 24 | 20 |
| cryptoarsenal | SELL_SPIKE | 8 | 8 |
| cryptoarsenal | LIQUIDATION | 1 | 1 |
| cryptoarsenal | OI_SPIKE | 1 | 1 |

**`apc_market_events` 723:**

Разбивка по `source / event_type / exchange / direction`:

| source | event_type | exchange | direction | cnt |
|---|---|---|---|---:|
| market | PUMP | bingx | LONG | 143 |
| market | DUMP | bingx | SHORT | 127 |
| market | VOLUME_SURGE | bingx | SHORT | 117 |
| apc_fast_scan | PRICE_IMPULSE_DOWN | bingx | SHORT | 102 |
| market | VOLUME_SURGE | bingx | LONG | 93 |
| apc_fast_scan | PRICE_IMPULSE_UP | bingx | LONG | 69 |
| market | DUMP | bitunix | SHORT | 19 |
| market | PUMP | bitunix | LONG | 18 |
| apc_fast_scan | PRICE_IMPULSE_DOWN | bitunix | SHORT | 14 |
| apc_fast_scan | PRICE_IMPULSE_UP | bitunix | LONG | 8 |
| market | PUMP | weex | LONG | 3 |
| market | VOLUME_SURGE | bitunix | SHORT | 3 |
| cryptoarsenal | BUY_SPIKE | bingx | LONG | 2 |
| cryptoarsenal | SELL_SPIKE | bingx | SHORT | 2 |
| market | VOLUME_SURGE | bitunix | LONG | 2 |
| market | DUMP | weex | SHORT | 1 |

Итог по биржам в `apc_market_events`: **bingx 655, bitunix 64, weex 4**.

### 3.3 Оценки по версиям

| strategy_version | status | cnt | uniq_sym | first_ts | last_ts |
|---|---|---:|---:|---:|---:|
| 1.0.0 | REJECTED | 178 | 30 | 1797715624 | 1797744124 |
| 1.1.0 | REJECTED | 148 | 24 | 1797744451 | 1797762483 |
| 1.2.1 | REJECTED | **362** | **49** | 1797762601 | 1797776520 |

Других статусов (`SIGNAL`, `EXPIRED`) нет.

### 3.4 Полное распределение `rejection_reason` v1.2.1

Одинаково для `24h` и `all` (все 362 строки v1.2.1 в пределах 24 часов):

| status | reason | evaluations | unique_symbols | % |
|---|---|---:|---:|---:|
| REJECTED | VENUE_PRICE_DESYNC | 137 | 17 | 37.85% |
| REJECTED | LOW_LIQUIDITY_24H | 125 | 25 | 34.53% |
| REJECTED | SPREAD_TOO_HIGH | 30 | 7 | 8.29% |
| REJECTED | SIGNAL_EXPIRED | 24 | 21 | 6.63% |
| REJECTED | LOW_RELATIVE_VOLUME | 23 | 12 | 6.35% |
| REJECTED | EXCHANGE_HTTP_ERROR | 9 | 4 | 2.49% |
| REJECTED | ATR_OUT_OF_RANGE | 7 | 2 | 1.93% |
| REJECTED | WEAK_IMPULSE_BODY | 4 | 4 | 1.10% |
| REJECTED | IMPULSE_OUT_OF_RANGE | 1 | 1 | 0.28% |
| REJECTED | INVALID_PULLBACK | 1 | 1 | 0.28% |
| REJECTED | PULLBACK_OUT_OF_RANGE | 1 | 1 | 0.28% |

### 3.5 Разбивка по биржам (v1.2.1)

| exchange | outcome | cnt | uniq_sym |
|---|---|---:|---:|
| bingx | LOW_LIQUIDITY_24H | 125 | 25 |
| bingx | VENUE_PRICE_DESYNC | 124 | 16 |
| bingx | SPREAD_TOO_HIGH | 24 | 6 |
| bingx | LOW_RELATIVE_VOLUME | 23 | 12 |
| bingx | SIGNAL_EXPIRED | 21 | 19 |
| bitunix | VENUE_PRICE_DESYNC | 13 | 1 |
| bingx | EXCHANGE_HTTP_ERROR | 9 | 4 |
| bingx | ATR_OUT_OF_RANGE | 7 | 2 |
| bitunix | SPREAD_TOO_HIGH | 6 | 1 |
| bingx | WEAK_IMPULSE_BODY | 4 | 4 |
| bitunix | SIGNAL_EXPIRED | 3 | 2 |
| bingx | IMPULSE_OUT_OF_RANGE | 1 | 1 |
| bingx | INVALID_PULLBACK | 1 | 1 |
| bingx | PULLBACK_OUT_OF_RANGE | 1 | 1 |

Итого: **bingx 340**, **bitunix 22**, **weex 0**.

### 3.6 Оценки по часам UTC (v1.2.1)

| hour_utc | evaluations | unique_symbols |
|---|---:|---:|
| 2026-12-20 10:00 | 33 | 15 |
| 2026-12-20 11:00 | 81 | 20 |
| 2026-12-20 12:00 | 81 | 16 |
| 2026-12-20 13:00 | 104 | 30 |
| 2026-12-20 14:00 | 63 | 39 |

### 3.7 Топ символов (v1.2.1)

| symbol | exchange | evaluations | distinct_reasons |
|---|---|---:|---:|
| BTWUSDT | bingx | 75 | 4 |
| CYSUSDT | bingx | 26 | 2 |
| POWERUSDT | bingx | 25 | 5 |
| JELLYJELLYUSDT | bitunix | 21 | 3 |
| USELESSUSDT | bingx | 17 | 6 |
| AKEUSDT | bingx | 14 | 4 |
| SKYAIUSDT | bingx | 14 | 1 |
| MMTUSDT | bingx | 13 | 3 |
| RIVERUSDT | bingx | 12 | 2 |
| OUSDT | bingx | 10 | 4 |
| PHAROSUSDT | bingx | 10 | 1 |
| JELLYJELLYUSDT | bingx | 8 | 1 |
| BLUAIUSDT | bingx | 7 | 1 |
| BTCUSDT | bingx | 7 | 4 |
| ETHUSDT | bingx | 7 | 5 |
| HUSDT | bingx | 7 | 1 |
| NEARUSDT | bingx | 7 | 3 |
| DOGEUSDT | bingx | 6 | 3 |
| FRAXUSDT | bingx | 6 | 1 |
| SNDKUSDT | bingx | 6 | 1 |
| ALGOUSDT | bingx | 4 | 1 |
| HANAUSDT | bingx | 4 | 1 |
| RESOLVUSDT | bingx | 4 | 1 |
| SOLUSDT | bingx | 4 | 2 |
| TRUSTUSDT | bingx | 4 | 1 |

Причины по топ-символам: `BTWUSDT` — `ATR_OUT_OF_RANGE`, `VENUE_PRICE_DESYNC`, `EXCHANGE_HTTP_ERROR`, `LOW_RELATIVE_VOLUME`; `POWERUSDT` — 5 причин, включая `LOW_LIQUIDITY_24H` и `SIGNAL_EXPIRED`; `USELESSUSDT` — 6 причин; `JELLYJELLYUSDT` (bitunix) — `VENUE_PRICE_DESYNC`, `SPREAD_TOO_HIGH`, `SIGNAL_EXPIRED`.

**Повторные оценки `event_id`:**

```text
total_eval_rows = 362
distinct_event_ids = 362
events_with_multiple_evals = 0
```

Вывод: в `apc_evaluations` сохраняется одна финальная строка на `event_id`. Это не доказывает отсутствие retry-попыток: intermediate-решения в `_pending` не пишутся в БД.

### 3.8 Квантили метрик v1.2.1

| metric | N | zero_count | min | p10 | median | p90 | p95 | max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `spread_pct` | 228 | 0 | 0.000212 | 0.002458 | 0.008099 | 0.065927 | 0.074212 | 0.228885 |
| `atr_pct` | 159 | 0 | 0.048930 | 0.181419 | 0.961188 | 2.129891 | 2.637858 | 3.522664 |
| `rvol` | 95 | 0 | 0.246036 | 0.489971 | 1.222251 | 4.561929 | 10.540706 | 49.734619 |
| `impulse_atr` | 95 | 4 | 0.000000 | 0.032294 | 0.413101 | 1.857426 | 2.349425 | 16.219042 |
| `pullback_ratio` | 2 | 0 | 0.349315 | 0.349315 | 0.488090 | 0.626866 | 0.626866 | 0.626866 |
| `pullback_candles` | 148 | 0 | 1 | 1 | 1 | 2 | 2 | 3 |
| `score` | 2 | 0 | 65 | 65 | 70 | 75 | 75 | 75 |
| `data_coverage` | 2 | 0 | 0.5714 | 0.5714 | 0.5714 | 0.5714 | 0.5714 | 0.5714 |
| `stop_pct` | 0 | — | — | — | — | — | — | — |
| `total_friction_ticks` | 0 | — | — | — | — | — | — | — |
| `cost_stop_ticks` | 0 | — | — | — | — | — | — | — |
| `cost_tp_ticks` | 0 | — | — | — | — | — | — | — |

**Спред:**

- ровно нулевых `spread_pct`: **0 из 228**;
- `spread_pct > 0.04`: **58**;
- минимум `0.000212%` → отображается как `0.00%`;
- медиана `0.008099%` → отображается как `0.01%`.

Дополнительный cross-tab на `2026-12-20T14:23:05+00:00` (значения чуть отличаются из-за live-записи):

- из 58 строк с `spread_pct > 0.04`: **30** `SPREAD_TOO_HIGH`, **22** `VENUE_PRICE_DESYNC`, **6** `SIGNAL_EXPIRED`.
  Это соответствует коду: `SIGNAL_EXPIRED` проверяется раньше spread, а `VENUE_PRICE_DESYNC` перезаписывает результат после `analyze`.

### 3.9 Стадии геометрии v1.2.1

Наличие метрик в финальных строках `apc_evaluations`:

| Стадия / признак | Кол-во |
|---|---:|
| Всего оценок | 362 |
| Есть `spread_pct` | 228 |
| `spread_pct == 0` | 0 |
| `spread_pct > 0.04` | 58 |
| Есть `atr_pct` | 159 |
| `atr_pct` в [0.05; 2.20] | 146 |
| Есть `rvol` | 95 |
| `rvol >= 2.0` | 19 |
| Есть `impulse_atr` | 95 |
| `impulse_atr` в [1.8; 6.0] по скрипту | 10 |
| `rvol >= 2.0` и impulse в [1.8; 6.0] | 10 |
| Есть `pullback_ratio` | **2** |
| Есть `stop_pct` | **0** |
| Есть `score` | **2** |
| `score >= 70` | **1** |
| `VENUE_PRICE_DESYNC` с pullback или score | **1** |
| Финальных `SIGNAL` | **0** |

Оговорки:
- `impulse_atr` в скрипте проверяется в диапазоне [1.8; 6.0], тогда как движок использует `max_impulse_atr=4.5`; поэтому 10 — не точное число прошедших фильтр движка.
- `pullback_candles` заполнен в 148 строках, но это лишь номер проверяемой k-гипотезы внутри `analyze`, а не факт валидного отката.
- 228 записей с `spread_pct` = 362 − 125 `LOW_LIQUIDITY_24H` − 9 `EXCHANGE_HTTP_ERROR`: эти 134 отказа произошли до входа в `engine.analyze`.

**Есть ли структурные сетапы, заблокированные исключительно условиями исполнения?**

В текущей БД **подтверждённых полных структурных сетапов нет**:

- `SIGNAL`-строк — 0;
- `stop_pct`/`total_friction_ticks` — 0 строк, то есть до стадии stop/friction не дошла ни одна оценка;
- только 2 строки имеют `pullback_ratio`/`score`:
  - `AKEUSDT` (id 476): `PULLBACK_OUT_OF_RANGE`, `pullback_ratio=0.6269`, `score=65`, grade C — структурный отказ;
  - `RIVERUSDT` (id 558): `VENUE_PRICE_DESYNC`, `pullback_ratio=0.3493`, `score=75`, grade B, но `stop_pct=null` — это кандидат, у которого финальная причина перезаписана desync, а фактическая причина отказа движка неизвестна; полный исполнимый сетап не подтверждён.
- **HYPOTHESIS:** условиями исполнения могли быть заблокированы будущие валидные сетапы, но данных для подтверждения нет; `VENUE_PRICE_DESYNC` перезаписывает до 137 финальных строк, из которых 136 не дошли до pullback/score.

### 3.10 Метрики со статусом `NOT_AVAILABLE_IN_CURRENT_SCHEMA`

- `desync_pct`
- `venue_desync_pct`
- `basis_pct`
- `ref_mid`
- `exec_mid`
- `quote_skew_ms`

Дополнительно в схеме нет `exchange_event_ts`, `request_sent_ts`, `response_received_ts`, `network_rtt`, `quote_age`, `quote_time_skew`, `timestamp_source`, `timestamp_reliability`, а также полей для версионирования политики исполнения/кандидатов и промежуточных retry-попыток.

---

## 4. Root Cause Registry (по RULE 02)

### RC-01 — Reference-свечи, RefMid и execution-quote не синхронизированы

**Статус: CODE_CONFIRMED**  
**Файлы/функции/строки:**
- `APCShadowRunner.step` — `runner.py:1799–1829`, `runner.py:1915–1951`
- `APCMarketDataProvider.fetch_reference_1m_candles` — `market_data.py:1033–1079`
- `APCMarketDataProvider._fetch_reference_mid` — `market_data.py:943–983`
- `fetch_best_quote` — `market_data.py:1497–1533`

**Ожидаемое:** RefMid и execution bid/ask получены/валидированы как согласованный временной срез; сохраняются `exchange_event_ts`, `request_sent_ts`, `response_received_ts`, `network_rtt`, `quote_age`, `quote_skew`.  
**Фактическое:** klines reference, затем RefMid, затем execution-quote выполняются последовательно, без timestamp/RTT у RefMid; RefMid не имеет времени; `entry["candle_source"]` фиксируется, но continuity reference между оценками не удерживается.  
**Влияние на отсутствие сделок:** нельзя отделить реальное ценовое расхождение от временной десинхронизации/задержки; `VENUE_PRICE_DESYNC` — доминирующий финальный отказ (137/362, 37.85%). Прямая причинность «desync убил валидные сетапы» остаётся **HYPOTHESIS**, поскольку magnitude не сохраняется.

**Regression coverage:** существующие тесты проверяют получение RefMid и desync-отказ (`test_fetch_reference_1m_candles_*`, `test_venue_price_desync_rejected_with_metrics`), но не синхронность/временные поля. Новые тесты в Gate 0 не добавлялись.

---

### RC-02 — `VENUE_PRICE_DESYNC` перезаписывает другой результат и завершает наблюдение

**Статус: DATA_CONFIRMED**  
**Файлы/функции/строки:**
- `APCShadowRunner.step` — `runner.py:1973–2001`
- `APCShadowRunner._record_evaluation` — `runner.py:1630–1706`

**Ожидаемое:** отказ исполнения не подменяет структурный/аналитический отказ без сохранения исходной причины; валидный структурный сетап не уничтожается временной проверкой до его формирования.  
**Фактическое:** `analyze` вызывается до проверки desync; при `venue_desync_exceeded` фиксируется `REJECTED VENUE_PRICE_DESYNC` с `signal`/`metrics`, независимо от того, был ли это `SIGNAL` или иной отказ.  
**Evidence:**
- 137/362 финальных отказов v1.2.1 — `VENUE_PRICE_DESYNC`;
- только 1 из них имеет `pullback_ratio`/`score` (136 — до стадии геометрии);
- cross-tab: 22 строки с `spread_pct > 0.04` имеют финальную причину `VENUE_PRICE_DESYNC`, хотя engine по коду вернул бы `SPREAD_TOO_HIGH`;
- из 58 строк с широким spread только 30 сохранили `SPREAD_TOO_HIGH`.
**Влияние:** финальная статистика причин не отражает первичный отказ engine; часть кандидатов могла быть остановлена до формирования сетапа; доминирование VENUE в отчётах частично является артефактом порядка/перезаписи.

**Regression coverage:** `test_venue_price_desync_rejected_with_metrics` подтверждает текущий контракт (метрики при desync); теста приоритета причин/неперезаписи нет.

---

### RC-03 — RefMid берётся из bookTicker/tickers, а не из last/mark/close

**Статус: REFUTED_BY_CODE**  
(проверялась гипотеза о fallback RefMid на candle.close / lastPrice / markPrice)

**Файлы/функции/строки:**
- `_fetch_reference_mid` — `market_data.py:943–983`
- `_extract_bid_ask_from_row` — `market_data.py:384–395`

**Ожидаемое при гипотезе:** fallback на `lastPrice`/`markPrice`/`close` в RefMid.  
**Фактическое:** только bid/ask (`bidPrice/askPrice`, `bid1Price/ask1Price`, `bid/ask`, `bestBid/bestAsk`); при отсутствии пары — `None`. `lastPrice/markPrice` используются в 24h stats и fast-scan, не в RefMid.  
**Влияние:** гипотеза не является причиной отсутствия сделок; но отсутствие fallback означает, что при отсутствии bid/ask `ref_mid_price=None` и `VENUE_PRICE_DESYNC` может не проверяться вовсе.

---

### RC-04 — `0.00%` спред в Telegram: форматирование, а не точный ноль в БД

**Статус: REFUTED_BY_DATA**  
(проверялась гипотеза «0.00% = схлопывание bid/ask в ticks или нулевой спред в БД»)

**Файлы/функции/строки:**
- `engine.analyze` — `engine.py:889–890`
- `compute_entry_and_friction` — `engine.py:456–471`
- notifier — `notifier.py:274–275`, `notifier.py:753–754`

**Ожидаемое при гипотезе:** `spread_pct == 0` в сохранённых оценках.  
**Фактическое:** у v1.2.1 `non_null_count=228`, `zero_count=0`, минимум `0.000212%`. Отображение `%.2f` округляет его до `0.00%`. Код в целом допускает `ask_ticks == bid_ticks` (после `ROUND_HALF_UP`), но в production-выборке это не наблюдалось.  
**Влияние:** не является причиной отсутствия сделок; важно не путать отображаемый `0.00%` с фактическим нулевым спредом. `spread_pct > 0.04` встречается в 58 строках, из них 30 финально `SPREAD_TOO_HIGH`.

---

### RC-05 — Ранние неретраябельные отказы и узкий retry-набор могут уничтожать k=2/k=3

**Статус: CODE_CONFIRMED**  
**Файлы/функции/строки:**
- `APCShadowRunner.step` — `runner.py:1982–2035`
- `_RETRYABLE_REJECT_REASONS` — `runner.py:71–81`
- `engine.analyze` — `engine.py:911–916`

**Ожидаемое:** до формирования структурного сетапа кандидат не уничтожается временным/жидкостным/исполнительным отказом; k=2/k=3 остаются достижимыми.  
**Фактическое:** retryable только 9 кодов; `SPREAD_TOO_HIGH`, `STALE_QUOTE`, `VENUE_PRICE_DESYNC`, `LOW_LIQUIDITY_24H`, `MarketDataError`, `SIGNAL_EXPIRED`, `CANDLE_DELAY_TIMEOUT` сразу финальны. Первая проверка события внутри минуты даёт `EVENT_CANDLE_MISMATCH` (тратит retry), а TTL=30 с может убить оценку при задержке цикла.  
**Data-подтверждение:** 24 `SIGNAL_EXPIRED` (6.63%, 21 символ); до `pullback_ratio`/`score` дошли только 2 из 362; `LOW_LIQUIDITY_24H` 125 (34.53%).  
**Влияние:** механизм подтверждён; вклад конкретных временных отказов в отсутствие сделок — **HYPOTHESIS**, поскольку промежуточные попытки и причины задержек не сохраняются.

**Regression coverage:** есть тесты ingest/rejection/dedupe; теста на сохранение кандидата при не-«сетевых» отказах до формирования k=2/k=3 недостаточно.

---

### RC-06 — Гипотеза «limit=28 / max_eval делают k=3 недостижимым» опровергнута кодом

**Статус: REFUTED_BY_CODE**  
**Файлы/функции/строки:**
- `APCShadowRunner.step` — `runner.py:1824–1831` (`limit=28`)
- `engine.analyze` — `engine.py:880–885`, `engine.py:944–955`
- `_eval_schedule` — `runner.py:709–729`

**Ожидаемое при гипотезе:** для k=3 не хватает 21 исторической свечи или `max_eval_ts` закрывает окно k=2/k=3.  
**Фактическое:** k=3 требует 26 свечей (21 H + impulse + 3 pullback + confirmation), запрашиваются 28; `max_eval_ts=base_min+240` допускает проверки до 12:05 для события 12:00:22, а k=3 достижим с подтверждения 12:02.  
**Оговорка:** номинальная достижимость не отменяет риск TTL 30 с при задержке `step` и риск неретраябельных отказов (RC-05).

---

### RC-07 — Маппинг reference-символов и `price_scale` не имеет явной таблицы соответствий

**Статус: HYPOTHESIS**  
**Файлы/функции/строки:**
- `_reference_variants` — `market_data.py:495–503`
- `_parse_kline_row` — `market_data.py:321–381`
- `_fetch_reference_mid` — `market_data.py:943–983`
- `_resolve_exchange` — `runner.py:666–689`

**Ожидаемое:** однозначный маппинг execution-контракта на reference-контракт и масштаб, с контролем непрерывности reference.  
**Фактическое:** только нормализация и эвристика `1000` (scale 1000/0.001); прямое имя пробуется первым; cache — по `(ref, compact)` на 3600 с; continuity между оценками не хранится.  
**Влияние:** для `BTWUSDT`, `JELLYJELLYUSDT`, `OUSDT`, `1000PEPEUSDT` и др. возможен неверный reference-контракт/масштаб → ложный `VENUE_PRICE_DESYNC` или искажение паттерна. Данными не подтверждено: в `apc_evaluations` нет reference symbol/scale/ref_mid/desync_pct.

---

### RC-08 — `quote.ts` маскирует время: локальный fallback, нет QuoteSkew/RTT

**Статус: CODE_CONFIRMED**  
**Файлы/функции/строки:**
- `fetch_best_quote` — `market_data.py:1528–1533`
- `_fetch_quote_row` — `market_data.py:1541–1589`
- `_timestamp_to_sec` — `market_data.py:309–318`
- `engine.analyze` — `engine.py:913–916`

**Ожидаемое:** использовать подтверждённый биржевой timestamp, измерять RTT/quote_age/quote_time_skew и явно помечать надёжность.  
**Фактическое:** при отсутствии/будущем timestamp `quote.ts = now`; сетевое время не измеряется; `Quote` состоит только из `ts/bid/ask`; `STALE_QUOTE` для fallback-случая фактически не срабатывает. В production порог `APC_MAX_QUOTE_AGE_SEC=3`.  
**Влияние:** возможны пропуск устаревших котировок или неверный `INVALID_QUOTE_TIME`/`STALE_QUOTE`; в текущей выборке v1.2.1 финальных `STALE_QUOTE` нет (0 строк), но это не доказывает корректность timestamp.

---

### RC-09 — Биржа исполнения выбирается на ingest по ContractMeta, без качества стакана

**Статус: CODE_CONFIRMED**  
**Файлы/функции/строки:**
- `_resolve_exchange` — `runner.py:666–689`
- low-liq branch — `runner.py:810–817`

**Ожидаемое по RULE 11:** выбор venue по доступности, ликвидности, глубине, комиссиям, capital/margin.  
**Фактическое:** при ingest выбирается первый успешный контракт из `requested → cached → preferred(bingx, bitunix, weex)`; quote/orderbook quality не сравниваются; после выбора биржа фиксирована в entry.  
**Data:** v1.2.1 оценки: bingx 340, bitunix 22, weex 0; many events на bingx. **Влияние:** ограничение множества исполнимых возможностей/концентрация на bingx; связь с нулём сделок — `HYPOTHESIS`, не доказано.

---

### RC-10 — Pending-очередь не переживает рестарт

**Статус: CODE_CONFIRMED**  
**Файлы/функции/строки:**
- `APCShadowRunner.__init__` — `runner.py:524–533`
- `_restore_state` — `runner.py:550–593`
- `ingest_candidates` — `runner.py:833–847`
- `sync_from_radar_db` — `runner.py:925–948`

**Ожидаемое:** candidate state survives process restart (RULE 06).  
**Фактическое:** `_pending` в памяти; восстанавливаются только cooldown/loss streak; `_last_seen_radar_event_id=0`; уже сохранённые event_id игнорируются `INSERT OR IGNORE`.  
**Влияние:** при рестарте неоценённые кандидаты теряются; количественно по БД не измеримо.

---

### RC-11 — Риск-проверка и открытие позиции не атомарны

**Статус: CODE_CONFIRMED**  
(механизм; практическое проявление — HYPOTHESIS, пока сделок нет)

**Файлы/функции/строки:**
- `_risk_rejection_reason` — `runner.py:1708–1736`
- `step` open — `runner.py:2240–2287`
- `self._lock` — `runner.py:524–533`

**Ожидаемое:** атомарная проверка лимитов/риска и резервирование ресурсов (RULE 13).  
**Фактическое:** `get_open_virtual_trades()` читается вне lock, затем `open_virtual_trade` выполняется позже вне lock; `self._lock` не удерживается во время HTTP/SQLite.  
**Влияние:** при конкурентных потоках/нескольких runner возможны гонки лимитов; к текущему нулю сделок прямого отношения не имеет.

---

### RC-12 — Наблюдаемость фиксирует только финальные оценки; промежуточные попытки и цена расхождения не сохраняются

**Статус: DATA_CONFIRMED**  
**Файлы/функции/строки:**
- `_record_evaluation` — `runner.py:1630–1706`
- `apc_evaluations` schema — `db.py:279–311`
- retry — `runner.py:2002–2011`

**Ожидаемое:** раздельные события MARKET_EVENT/CANDIDATE/EVALUATION/EXECUTION_ATTEMPT и сохранение всех попыток.  
**Фактическое:** в `apc_evaluations` пишется финальное решение; 362 строки / 362 event_id / 0 multi; в схеме нет desync_pct/ref_mid/exec_mid/quote_skew/RTT.  
**Влияние:** невозможно посчитать retries, отделить первичный отказ от перезаписанного, измерить величину desync; Root Cause Registry вынужденно разделяет CODE_CONFIRMED и HYPOTHESIS.

---

### RC-13 — `LOW_LIQUIDITY_24H` — крупнейший не-desync фильтр

**Статус: DATA_CONFIRMED**  
**Файлы/функции/строки:**
- `ingest_candidates` low-liq — `runner.py:804–817`, `runner.py:896–899`
- `step` low-liq — `runner.py:1766–1791`
- production `APC_MIN_VOL_24H_USD=15000000`

**Ожидаемое:** фильтр intentionally отсекает низколиквидные инструменты.  
**Фактическое:** 125/362 (34.53%, 25 символов) финально отклонены `LOW_LIQUIDITY_24H`.  
**Влияние:** существенное сокращение кандидатов; это не подтверждённый баг. Согласно RULE 05, порог нельзя снижать только из-за малого числа сделок без отдельного research-профиля и доказательств.

---

## 5. Gate 0 Status

### Итог

**Gate 0: PASSED / ГОТОВ К ПЕРЕХОДУ НА ЭТАП 1 (v1.2.2 — Price Synchronization)** при условии сохранения strict shadow и выполнения обязательных исправлений ниже.  
Изменения рабочего кода не вносились; миграции не выполнялись; сервис не перезапускался; боевые данные не изменялись. Ожидается явное подтверждение человека перед стартом Этапа 1.

### Подтверждённые узлы для v1.2.2 — Price Synchronization

1. **RC-01 / RC-08:** ввести единый временной контракт для market snapshots: `exchange_event_ts`, `request_sent_ts`, `response_received_ts`, `network_rtt`, `quote_age`, `quote_time_skew`, `timestamp_source`, `timestamp_reliability`; не подменять биржевой timestamp локальным без маркировки.
2. **RC-01:** получать RefMid и execution quote как согласованный snapshot; фиксировать reference exchange/symbol/scale и проверять continuity между оценками одного паттерна.
3. **RC-01 / RC-03:** не смешивать точности: RefMid и execution mid должны сравниваться в предсказуемом Decimal/ticks контракте; не округлять spread/basis до threshold checks.
4. **RC-02:** устранить перезапись первичной причины отказа `VENUE_PRICE_DESYNC`; определить момент проверки desync относительно `analyze` и сохранять обе причины при необходимости.
5. **RC-07:** проверить/закрепить маппинг reference symbol/scale для проблемных тикеров (`BTWUSDT`, `JELLYJELLYUSDT`, `OUSDT`, `1000PEPEUSDT` и др.) и добавить тесты на неоднозначные пары.
6. **RC-04:** сохранить и отображать достаточно точное значение spread; не принимать отображаемое `%.2f` за факт для логики; проверить tick-квантование bid/ask на дешёвых монетах.
7. **Observability:** добавить в БД/диагностику `ref_mid`, `exec_mid`, `desync_pct`, timestamp/RTT поля — иначе невозможно закрыть гипотезы по desync.

### Подтверждённые узлы для v1.2.3 — Candidate Lifecycle / Execution Retry / Observability

1. **RC-05 / RC-06:** пересмотреть набор retryable-отказов и жизненный цикл кандидата; не уничтожать k=2/k=3 из-за временного `SPREAD_TOO_HIGH`/`VENUE_PRICE_DESYNC`/`STALE_QUOTE`/`LOW_LIQUIDITY_24H`/MarketDataError до формирования валидного структурного сетапа.
2. **RC-05:** согласовать TTL, `next_eval_ts`, `max_eval_ts`, event grace и фактическую задержку последовательных HTTP; отделить freshness подтверждения от окна формирования k-гипотез.
3. **RC-12:** писать все оценки/попытки исполнения и причины отдельно (EVALUATION vs EXECUTION_ATTEMPT), включая retry-историю и reason precedence.
4. **RC-10:** обеспечить персистентность pending-кандидатов и восстановление состояния после рестарта.
5. **RC-09 / RC-11:** выбор venue и атомарная проверка/резервирование портфельного риска — по RULE 11/13; не ослаблять baseline-параметры без отдельного research-профиля (RULE 05).

**Текущее ограничение Gate 0:** 136 из 137 `VENUE_PRICE_DESYNC`-строк не дошли до стадии `pullback_ratio`/`score`; подтверждённых полных структурных сетапов (`SIGNAL`) нет. Поэтому v1.2.2 должна в первую очередь сделать исполнение наблюдаемым и синхронизированным, а не менять торговые пороги.

---

**Остановлен. Рабочий код не изменялся. Жду подтверждения перед началом Этапа 1.**

---

# Приложение A — диагностический скрипт Шага 0.3

```python
import contextlib
import datetime as dt
import json
import pathlib
import sqlite3
import statistics
import subprocess
import time

DB_PATH = pathlib.Path("/opt/projects/hudozhnik/data/hudozhnik.db")
ENV_PATH = pathlib.Path("/opt/projects/hudozhnik/.env")

ALLOWED_ENV_KEYS = {
    "APC_ENABLED", "APC_POLL_INTERVAL_SEC", "APC_ENTRY_TTL_SEC",
    "APC_MAX_QUOTE_AGE_SEC", "APC_MAX_SPREAD_PCT", "APC_MIN_ATR_PCT",
    "APC_MAX_ATR_PCT", "APC_EVENT_GRACE_SEC", "APC_MIN_VOL_24H_USD",
    "APC_MAX_ABS_FUNDING_PCT", "APC_BTC_MAX_ADVERSE_5M_PCT",
    "APC_PAPER_EQUITY_USD", "APC_MAX_OPEN_POSITIONS",
    "APC_SHADOW_MAX_OPEN_POSITIONS", "APC_LIVE_MAX_OPEN_POSITIONS",
    "APC_SHADOW_MAX_TRADES_PER_DAY", "APC_TRADE_TIMEOUT_SEC",
    "APC_REFERENCE_EXCHANGES", "APC_MAX_VENUE_DESYNC_PCT",
    "APC_HTF_WALL_TP1_RATIO", "APC_BTC_SHOCK_5M_PCT",
    "APC_BTC_SHOCK_1M_RANGE_PCT", "APC_BTC_SHOCK_COOLDOWN_SEC",
    "APC_FAST_SCAN_INTERVAL_SEC", "APC_FAST_SCAN_MIN_MOVE_PCT",
    "APC_MIN_STOP_TO_FRICTION_RATIO", "APC_MIN_EXECUTION_SCORE",
    "RADAR_ENABLED_CHANNELS", "RADAR_MIN_LIQUIDATION_USD",
    "RADAR_CHANNEL_POLL_INTERVAL_SEC",
}

def pick_col(cols, *candidates):
    for c in candidates:
        if c in cols:
            return c
    return None

def quantiles_dict(vals):
    if not vals:
        return {"non_null_count": 0}
    s = sorted(vals)
    n = len(s)
    return {
        "non_null_count": n,
        "zero_count": sum(1 for x in s if x == 0.0),
        "min": round(s[0], 6),
        "p10": round(s[min(n - 1, int(0.10 * n))], 6),
        "median": round(statistics.median(s), 6),
        "p90": round(s[min(n - 1, int(0.90 * n))], 6),
        "p95": round(s[min(n - 1, int(0.95 * n))], 6),
        "max": round(s[-1], 6),
    }

now_ts = int(time.time())
since_24h_ts = now_ts - 86400
since_24h_iso = dt.datetime.fromtimestamp(since_24h_ts, tz=dt.timezone.utc).strftime("%Y-%m-%d %H:%M:%S")

report = {
    "now_ts": now_ts,
    "now_utc": dt.datetime.fromtimestamp(now_ts, tz=dt.timezone.utc).isoformat(),
    "since_24h_ts": since_24h_ts,
}

try:
    svc = subprocess.run(
        ["systemctl", "is-active", "hudozhnik.service"],
        capture_output=True, text=True, timeout=5
    )
    report["service_status"] = svc.stdout.strip()
except Exception as exc:
    report["service_status_error"] = str(exc)

if ENV_PATH.exists():
    safe_env = {}
    for raw_line in ENV_PATH.read_text(encoding="utf-8", errors="replace").splitlines():
        line = raw_line.strip()
        if not line or line.startswith("#") or "=" not in line:
            continue
        k, v = line.split("=", 1)
        k = k.strip()
        if k in ALLOWED_ENV_KEYS:
            safe_env[k] = v.strip()
    report["safe_apc_env"] = safe_env

uri = DB_PATH.resolve().as_uri() + "?mode=ro"
with contextlib.closing(sqlite3.connect(uri, uri=True, timeout=5.0)) as conn:
    conn.row_factory = sqlite3.Row
    report["schema_user_version"] = conn.execute("PRAGMA user_version").fetchone()[0]

    tables = ["radar_events", "apc_market_events", "apc_evaluations", "apc_virtual_trades"]
    table_ddl = {}
    table_cols = {}
    for t in tables:
        row = conn.execute(
            "SELECT sql FROM sqlite_master WHERE type='table' AND name=?", (t,)
        ).fetchone()
        table_ddl[t] = row["sql"] if row else None
        table_cols[t] = [r["name"] for r in conn.execute(f"PRAGMA table_info({t})").fetchall()] if row else []
    report["table_columns"] = table_cols
    report["table_ddl"] = table_ddl

    # Helper to build a safe 24h WHERE filter regardless of INTEGER vs TEXT timestamp storage
    def build_24h_clause(table_name, ts_col):
        sample = conn.execute(
            f"SELECT typeof({ts_col}) AS tp FROM {table_name} WHERE {ts_col} IS NOT NULL LIMIT 1"
        ).fetchone()
        if sample and sample["tp"] == "text":
            return f"datetime({ts_col}) >= datetime(?)", (since_24h_iso,)
        if sample and sample["tp"] in ("integer", "real"):
            val = conn.execute(f"SELECT MAX({ts_col}) FROM {table_name}").fetchone()[0]
            if val and val > 10_000_000_000:
                return f"{ts_col} >= ?", (since_24h_ts * 1000,)
        return f"{ts_col} >= ?", (since_24h_ts,)

    # 1. radar_events (24h)
    r_cols = set(table_cols["radar_events"])
    r_ts = pick_col(r_cols, "created_at", "event_ts", "ts")
    if r_ts:
        clause, params = build_24h_clause("radar_events", r_ts)
        report["radar_events_24h_by_source"] = [
            dict(r) for r in conn.execute(
                f"""
                SELECT source, event_type, COUNT(*) AS cnt, COUNT(DISTINCT symbol) AS uniq_sym
                FROM radar_events
                WHERE {clause}
                GROUP BY source, event_type
                ORDER BY cnt DESC
                """,
                params,
            ).fetchall()
        ]

    # 2. apc_market_events (all-time & 24h)
    m_cols = set(table_cols["apc_market_events"])
    m_ts = pick_col(m_cols, "received_ts", "created_at", "created_ts", "event_ts", "ts")
    if m_cols:
        report["apc_market_events_total_all_time"] = conn.execute(
            "SELECT COUNT(*) FROM apc_market_events"
        ).fetchone()[0]
    if m_ts:
        clause, params = build_24h_clause("apc_market_events", m_ts)
        report["apc_market_events_24h_summary"] = dict(conn.execute(
            f"""
            SELECT COUNT(*) AS total_events, COUNT(DISTINCT symbol) AS unique_symbols
            FROM apc_market_events
            WHERE {clause}
            """,
            params,
        ).fetchone())
        grp_fields = [c for c in ("source", "event_type", "exchange", "direction") if c in m_cols]
        if grp_fields:
            g_sql = ", ".join(grp_fields)
            report["apc_market_events_24h_breakdown"] = [
                dict(r) for r in conn.execute(
                    f"""
                    SELECT {g_sql}, COUNT(*) AS cnt, COUNT(DISTINCT symbol) AS uniq_sym
                    FROM apc_market_events
                    WHERE {clause}
                    GROUP BY {g_sql}
                    ORDER BY cnt DESC
                    """,
                    params,
                ).fetchall()
            ]

    # 3. apc_evaluations (by version + full v1.2.1 & 24h v1.2.1 analysis)
    e_cols = set(table_cols["apc_evaluations"])
    e_ts = pick_col(e_cols, "eval_ts", "created_ts", "created_at", "ts")
    e_reason = pick_col(e_cols, "rejection_reason", "reject_reason", "reason")
    e_ver = pick_col(e_cols, "strategy_version", "version")

    if e_cols and e_ts and e_ver:
        report["evaluations_by_version"] = [
            dict(r) for r in conn.execute(
                f"""
                SELECT {e_ver} AS strategy_version, status, COUNT(*) AS cnt,
                       COUNT(DISTINCT symbol) AS uniq_sym,
                       MIN({e_ts}) AS first_ts, MAX({e_ts}) AS last_ts
                FROM apc_evaluations
                GROUP BY {e_ver}, status
                ORDER BY {e_ver}, cnt DESC
                """
            ).fetchall()
        ]

        clause_24h, params_24h = build_24h_clause("apc_evaluations", e_ts)
        scopes = {
            "v121_24h": (f"{e_ver} = '1.2.1' AND {clause_24h}", params_24h),
            "v121_all": (f"{e_ver} = '1.2.1'", ()),
        }
        scoped_stats = {}
        for scope_name, (where_sql, where_params) in scopes.items():
            s_data = {}
            s_data["reasons"] = [
                dict(r) for r in conn.execute(
                    f"""
                    SELECT status,
                           COALESCE({e_reason}, 'NONE') AS reason,
                           COUNT(*) AS evaluations,
                           COUNT(DISTINCT symbol) AS unique_symbols,
                           ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) AS pct
                    FROM apc_evaluations
                    WHERE {where_sql}
                    GROUP BY status, {e_reason}
                    ORDER BY evaluations DESC
                    """,
                    where_params,
                ).fetchall()
            ]

            ex_cols = [c for c in ("exchange", "reference_exchange", "ref_exchange") if c in e_cols]
            if ex_cols:
                ex_sql = ", ".join(ex_cols)
                s_data["by_exchange"] = [
                    dict(r) for r in conn.execute(
                        f"""
                        SELECT {ex_sql}, COALESCE({e_reason}, status) AS outcome,
                               COUNT(*) AS cnt, COUNT(DISTINCT symbol) AS uniq_sym
                        FROM apc_evaluations
                        WHERE {where_sql}
                        GROUP BY {ex_sql}, outcome
                        ORDER BY cnt DESC
                        """,
                        where_params,
                    ).fetchall()
                ]

            s_data["by_hour_utc"] = [
                dict(r) for r in conn.execute(
                    f"""
                    SELECT strftime('%Y-%m-%d %H:00', {e_ts}, 'unixepoch') AS hour_utc,
                           COUNT(*) AS evaluations,
                           COUNT(DISTINCT symbol) AS unique_symbols
                    FROM apc_evaluations
                    WHERE {where_sql}
                    GROUP BY hour_utc
                    ORDER BY hour_utc
                    """,
                    where_params,
                ).fetchall()
            ]

            s_data["top_symbols"] = [
                dict(r) for r in conn.execute(
                    f"""
                    SELECT symbol, exchange, COUNT(*) AS evaluations,
                           COUNT(DISTINCT {e_reason}) AS distinct_reasons,
                           GROUP_CONCAT(DISTINCT COALESCE({e_reason}, status)) AS reasons
                    FROM apc_evaluations
                    WHERE {where_sql}
                    GROUP BY symbol, exchange
                    ORDER BY evaluations DESC
                    LIMIT 25
                    """,
                    where_params,
                ).fetchall()
            ]

            if "event_id" in e_cols:
                s_data["event_multiplicity"] = dict(conn.execute(
                    f"""
                    SELECT COUNT(*) AS total_eval_rows,
                           COUNT(DISTINCT event_id) AS distinct_event_ids,
                           SUM(CASE WHEN cnt > 1 THEN 1 ELSE 0 END) AS events_with_multiple_evals
                    FROM (
                        SELECT event_id, COUNT(*) AS cnt
                        FROM apc_evaluations
                        WHERE {where_sql}
                        GROUP BY event_id
                    )
                    """,
                    where_params,
                ).fetchone())

            metric_list = [
                "spread_pct", "atr_pct", "rvol", "impulse_atr",
                "pullback_ratio", "pullback_candles", "stop_pct",
                "score", "data_coverage", "total_friction_ticks",
                "cost_stop_ticks", "cost_tp_ticks",
                "desync_pct", "venue_desync_pct", "basis_pct",
                "ref_mid", "exec_mid", "quote_skew_ms",
            ]
            m_out = {}
            for m in metric_list:
                if m not in e_cols:
                    m_out[m] = "NOT_AVAILABLE_IN_CURRENT_SCHEMA"
                else:
                    vals = [
                        float(r[0]) for r in conn.execute(
                            f"SELECT {m} FROM apc_evaluations WHERE {where_sql} AND {m} IS NOT NULL",
                            where_params,
                        ).fetchall()
                    ]
                    m_out[m] = quantiles_dict(vals)
            s_data["metrics_quantiles"] = m_out

            stop_check = "stop_pct IS NOT NULL" if "stop_pct" in e_cols else "0"
            score_check = "score IS NOT NULL" if "score" in e_cols else "0"
            score70_check = "score >= 70" if "score" in e_cols else "0"
            pb_check = "pullback_ratio IS NOT NULL" if "pullback_ratio" in e_cols else "0"
            s_data["stage_reach_counts"] = dict(conn.execute(
                f"""
                SELECT COUNT(*) AS total_evaluations,
                       COUNT(DISTINCT symbol) AS unique_symbols,
                       SUM(CASE WHEN spread_pct IS NOT NULL THEN 1 ELSE 0 END) AS has_spread,
                       SUM(CASE WHEN spread_pct IS NOT NULL AND spread_pct == 0 THEN 1 ELSE 0 END) AS spread_exact_zero,
                       SUM(CASE WHEN spread_pct IS NOT NULL AND spread_pct > 0.04 THEN 1 ELSE 0 END) AS spread_gt_004,
                       SUM(CASE WHEN atr_pct IS NOT NULL THEN 1 ELSE 0 END) AS has_atr,
                       SUM(CASE WHEN atr_pct >= 0.05 AND atr_pct <= 2.20 THEN 1 ELSE 0 END) AS atr_in_005_220,
                       SUM(CASE WHEN rvol IS NOT NULL THEN 1 ELSE 0 END) AS has_rvol,
                       SUM(CASE WHEN rvol >= 2.0 THEN 1 ELSE 0 END) AS rvol_ge_2,
                       SUM(CASE WHEN impulse_atr IS NOT NULL THEN 1 ELSE 0 END) AS has_impulse_atr,
                       SUM(CASE WHEN impulse_atr >= 1.8 AND impulse_atr <= 6.0 THEN 1 ELSE 0 END) AS impulse_atr_in_range,
                       SUM(CASE WHEN rvol >= 2.0 AND impulse_atr >= 1.8 AND impulse_atr <= 6.0 THEN 1 ELSE 0 END) AS rvol_and_impulse_pass,
                       SUM(CASE WHEN {pb_check} THEN 1 ELSE 0 END) AS has_pullback_ratio,
                       SUM(CASE WHEN {stop_check} THEN 1 ELSE 0 END) AS has_stop_pct,
                       SUM(CASE WHEN {score_check} THEN 1 ELSE 0 END) AS has_score,
                       SUM(CASE WHEN {score70_check} THEN 1 ELSE 0 END) AS score_ge_70,
                       SUM(CASE WHEN {e_reason} = 'VENUE_PRICE_DESYNC' AND ({pb_check} OR {stop_check} OR {score_check}) THEN 1 ELSE 0 END) AS desync_with_pullback_or_score,
                       SUM(CASE WHEN status = 'SIGNAL' THEN 1 ELSE 0 END) AS signals
                FROM apc_evaluations
                WHERE {where_sql}
                """,
                where_params,
            ).fetchone())

            scoped_stats[scope_name] = s_data
        report["scoped_evaluation_stats"] = scoped_stats

        preview_cols = [
            c for c in (
                "id", e_ts, "event_id", "exchange", "symbol", "side", "status",
                e_reason, "spread_pct", "atr_pct", "rvol", "impulse_atr",
                "pullback_ratio", "pullback_candles", "stop_pct", "score", "grade",
                "entry_price", "stop_loss_price", "tp1_price", "tp2_price",
            ) if c and c in e_cols
        ]
        report["last_30_evaluations_v121"] = [
            dict(r) for r in conn.execute(
                f"""
                SELECT {", ".join(preview_cols)}
                FROM apc_evaluations
                WHERE {e_ver} = '1.2.1'
                ORDER BY id DESC
                LIMIT 30
                """
            ).fetchall()
        ]

    # 4. apc_virtual_trades
    vt_cols = set(table_cols["apc_virtual_trades"])
    if vt_cols:
        vt_ver = pick_col(vt_cols, "strategy_version", "version")
        if vt_ver:
            report["virtual_trades_by_version"] = [
                dict(r) for r in conn.execute(
                    f"""
                    SELECT COALESCE({vt_ver}, 'pre_v12') AS strategy_version,
                           status, COUNT(*) AS cnt
                    FROM apc_virtual_trades
                    GROUP BY COALESCE({vt_ver}, 'pre_v12'), status
                    """
                ).fetchall()
            ]
        else:
            report["virtual_trades_total"] = conn.execute(
                "SELECT COUNT(*) FROM apc_virtual_trades"
            ).fetchone()[0]

print(json.dumps(report, ensure_ascii=False, indent=2))
```

---

# Служебное примечание

После Шага 0.4 пользователь попросил выгрузить все ответы чата в один `.md` файл.  
Файл создан по пути:

`/storage/emulated/0/Projects/TRADINGAI/APC_GATE0_CHAT_FULL.md`

Рабочий код и боевая SQLite при экспорте не изменялись.

