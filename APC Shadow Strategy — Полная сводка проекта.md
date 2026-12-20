# APC Shadow Strategy (Anomaly Pullback Continuation) — Полная сводка проекта

Данный документ объединяет все ключевые требования, архитектурные решения, инженерные правила, историю итераций (от `v1.0` до `v1.2.4`) и дорожную карту исследовательской торговой стратегии **APC**, обсуждавшиеся в блокноте проекта `tradingai-app` (ветка `feat/apc-tg-shadow`).

---

## 1. Общие требования, ограничения и Definition of Done

### 1.1. Целевые метрики и отчётность
Система должна рассчитывать и формировать отчёты по каждому инструменту, бирже и источнику событий:
* **Воронка и исполнение:** `Total Events`, `Accepted Signals`, `Rejected Signals`, `Rejection Reasons Distribution`, `Signal Expiration Rate`, `Entry Fill Rate`, `Total Trades`.
* **Финансовые метрики:** `Win Rate`, `Average Win`, `Average Loss`, `Profit Factor`, `Expectancy`, `Net Profit`, `Gross Profit`, `Total Fees`, `Slippage Cost`, `Funding Cost`.
* **Риски и динамика:** `Maximum Drawdown`, `Maximum Losing Streak`, `Average Holding Time`, `Median Holding Time`, `MAE`, `MFE`, `Average R`, `Cumulative R`.

**Принципы честности:** не заявлять прибыльность без реальных измерений; при отсутствии исторических данных явно указывать, что бэктест не выполнен.

### 1.2. Ограничения реализации (Strict Shadow Only)
* **Запрещено:** отправлять реальные торговые ордера, изменять настройки биржевых аккаунтов, включать автоторговлю автоматически, создавать API-ключи, выводить секреты в логи.
* **Чистота данных:** не использовать случайно сгенерированные результаты как доказательство эффективности; не заменять отсутствующие данные искусственными без явной маркировки.
* **Безопасность проекта:** не удалять существующие детекторы аномалий; не менять существующие стратегии без согласования; все новые возможности должны отключаться через конфигурацию (`APC_ENABLED`).

### 1.3. Definition of Done (базовый контур)
1. Интеграция стратегии в проект и единый формат событий.
2. Подключение существующих детекторов аномалий (LONG и SHORT).
3. Проверка рыночных данных, модель расходов, риск-менеджмент и дедупликация.
4. `Shadow Mode`, сопровождение виртуальных позиций, сохранение статистики, уведомления.
5. Автоматические тесты (фактически запущенные) при сохранении зелёных старых тестов проекта.
6. Механизм исторического replay, документация, выключенная автоторговля и список ограничений.

### 1.4. Исследовательская таблица эффективности источников
Вместо поиска универсального индикатора система нацелена на измерение вклада каждого детектора (`Impulse Bot`, `Large Buy Bot`, `Volume Bot`, `Liquidation Bot`, `OI Bot`, `Cross Exchange`) и их комбинаций (`Импульс + объём`, `Импульс + покупки`, `Импульс + покупки + OI`, `Импульс на трёх биржах`, `Импульс + откат + покупки`).

---

## 2. Архитектура системы (актуальное состояние `v1.2.1` – `v1.2.4`)

**Strategy ID:** `APC` (Anomaly Pullback Continuation)  
**Режим:** `SHADOW` (виртуальные сделки, без отправки реальных ордеров)  
**Пакет:** `backend/apc/` (`engine.py`, `market_data.py`, `runner.py`, `storage.py`, `notifier.py`, `lifecycle.py`)  
**БД:** SQLite (эволюция схем от `v10` до `SCHEMA_VERSION = 15`)

### 2.1. Схема потока данных

```text
[Источники аномалий]
  ├── Быстрый сканер рынка (fast_scan, каждые 10 сек, batch-тикеры)
  ├── Внутренний 5m-сканер Радара (каждые 60 сек)
  └── Публичные Telegram-каналы t.me/s/... (каждые 15 сек)
            │
            ▼
   [SQLite: radar_events]  +  [15-минутный буфер контекста]
            │
            ▼
   [APCShadowRunner (backend/apc/runner.py)]
     ├── Нормализация тикера к BASEUSDT и дедупликация по impulse_key
     ├── Предварительные фильтры: ликвидность ($15M SHADOW / $25M Live), BTC shock, кулдауны
     └── Персистентная машина состояний кандидатов (apc_candidates, k = 1..3 свечи отката)
            │
            ▼
   [Двухконтурный фид: APCMarketDataProvider (backend/apc/market_data.py)]
     ├── Reference Feed (1m/1H свечи, RVOL, ATR, монетный OI): Binance -> Bybit -> fallback
     └── Execution Venue (ContractMeta, tick_size, qty_step, BestBid/BestAsk): BingX -> Bitunix -> WEEX
            │
            ▼
   [Ядро расчётов: engine.py (целочисленные ticks)]
     ├── Геометрия импульса, отката (k=1..3) и подтверждения C (тела/тени/CLV)
     ├── Экономика трения (spread + entry_slip + stop_slip + Maker/Taker)
     ├── Скоринг качества (60–100, Grade C/B/A/A+) и каскад дробления лота (LotSpec)
     └── Построение TradePlan (TP1, Stage1 SL, BE Trigger, TP2, Runner)
            │
            ▼
   [SHADOW-симулятор (poll_open_trades, приоритет №1)]
     ├── До 8 параллельных позиций на разных базовых активах
     ├── High/Low Audit по 1m-свечам (с защитой от фантомного стопа и Pessimistic Fill Rule)
     └── 3-ступенчатый автомат ExitStage (50/25/25 или 70/30/0)
            │
            ▼
   [SQLite: apc_evaluations, apc_virtual_trades, apc_candidates] + [Telegram-бот (только админ)]
```

### 2.2. Источники событий и кэши

| Источник | Периодичность | Типы событий | Роль в APC |
|---|---|---|---|
| `apc_fast_scan` | 10 сек | `PRICE_IMPULSE_UP/DOWN` (`>= 1.20%` за 10–60 сек, `vol_24h >= $15M`) | Быстрый триггер входа (анти-спам 180 сек/символ) |
| `market` (Радар) | 60 сек | `PUMP`, `DUMP`, `VOLUME_SURGE` | Триггер анализа (окно до 300 сек) |
| `cryptoarsenal` | 15 сек | `BUY_SPIKE`, `SELL_SPIKE`, `LIQUIDATION`, `#OIAlerts` | Быстрый триггер (`<= 180` сек) или бустер Score |
| `skrenner` / `scriner31` | 15 сек | `PUMP`, `DUMP` | Триггер и межбиржевое подтверждение |
| `oiscreener` | 15 сек | `OI_SPIKE` | Бустер `oi_confirmed` (+5 к Score) |
| `binanceliquidations` / `bybitliquidations` | 15 сек | `LIQUIDATION` (`>= $50,000`) | Контекст выноса стопов (не открывает сделку сам) |

*Информационные переводы (`WHALE_TRANSFER`, `EXCHANGE_DEPOSIT`, `EXCHANGE_WITHDRAWAL`) игнорируются.*  
*Отказ от Telethon/Pyrogram:* вместо MTProto-юзербота осознанно используется связка 10s-сканера и 15s опроса лент `t.me/s/`.  
*TTL кэшей:* снимки `fast_scan_market` — `90s`; `24h`-тикеры и монетный `OI` — `60s`; `1H`-свечи — `600s`; `ContractMeta` — `3600s`.

### 2.3. Двухконтурный фид и синхронизация котировок (`v1.2.2`)
* **Reference Feed (`Binance Futures -> Bybit Linear`):** эталонные закрытые `1m` и `1H` свечи, монетный OI (`openInterestHist`), Circuit Breaker на `900s` при HTTP `403/418/429/451` или таймауте, учёт `1000`-префиксов (`PEPEUSDT` ↔ `1000PEPEUSDT`, защита `1000` vs `10000`).
* **Execution Venue (`BingX -> Bitunix -> WEEX`):** `ContractMeta` и живой стакан `BestBid / BestAsk` без фолбэка на `lastPrice` / `markPrice`.
* **Конкурентный срез котировок (`fetch_synchronized_quotes`):** единый миллисекундный контракт времени (`request_sent_ts_ms`, `response_received_ts_ms`, `network_rtt_ms`, `quote_age_ms`, `clock_offset_ms`, `timestamp_source`, `timestamp_reliability`), проверка базиса и спреда строго в `Decimal` до округлений:
  $$\frac{|\text{Mid}_{\text{exec}} - \text{Mid}_{\text{ref}}|}{\text{Mid}_{\text{ref}}} \times 100\% \le 0.08\%$$

---

## 3. Ключевая математика, выходы и метрики

### 3.1. Двухступенчатый выход (`v1.1.0`) и `Stage1 SL`
* `tp1_net_rr = 1.00` (60% объёма на `TP1`), перенос стопа в `be_stop` (`entry ± cost_ticks`), остаток 40% до `TP2` (`min_net_rr = 1.50`).
* В `v1.2.x` эволюционировал в 3-ступенчатый автомат `ExitStage` (`50/25/25` или `70/30/0`).
* Зеркальная формула `Stage1 SL` для `SHORT`:
  $$\text{SHORT:}\quad \text{SL}_{\text{stage1}} = \min\left(\text{SL}_{\text{init}},\; \max\left(\text{Entry},\; \min\left(C.\text{high} + \text{buf},\; \text{Entry} + \lfloor 0.35 \cdot D_{\text{ticks}} \rfloor\right)\right)\right)$$
  где $\text{buf} = \max(1,\; \lceil 0.10 \cdot \text{ATR}_{14} \rceil)$.

### 3.2. `MFE`, `MAE`, `Result R` и ограничения позиций
* **Плечо и маржа:** `max_leverage = 3x`, режим маржи `isolated`; усреднение (`averaging down`) и мартингейл запрещены.
* **Полнота данных в `Score`:** отсутствующие признаки сохраняются как `None`, не штрафуют балл и отражаются в `data_coverage`. `Score` — аналитический рейтинг качества, а не вероятность прибыли.
* **Формулы экскурсий (неотрицательные `%` от `Entry` по `Bid` для LONG / `Ask` для SHORT):**
  $$\text{LONG:}\quad \text{MFE\%} = \max\left(0,\; \frac{P_{\max} - \text{Entry}}{\text{Entry}} \times 100\right), \qquad \text{MAE\%} = \max\left(0,\; \frac{\text{Entry} - P_{\min}}{\text{Entry}} \times 100\right)$$
  $$\text{SHORT:}\quad \text{MFE\%} = \max\left(0,\; \frac{\text{Entry} - P_{\min}}{\text{Entry}} \times 100\right), \qquad \text{MAE\%} = \max\left(0,\; \frac{P_{\max} - \text{Entry}}{\text{Entry}} \times 100\right)$$
  $$\text{Result R} = \frac{\text{NetPnL}_{\text{USD}}}{\text{InitialRisk}_{\text{USD}}}$$

### 3.3. Порог ликвидности и технические коды отказа
* **Ликвидность:** `SHADOW` — минимум `$15M` (`APC_MIN_VOL_24H_USD=15000000`); будущий автоматический `LIVE` — рекомендовано `$25M`.
* **Технические коды валидации ядра:** `INVALID_CONFIG`, `INVALID_CANDLE`, `INVALID_QUOTE`, `INVALID_EVENT_DIRECTION`, `INVALID_EVENT_TIME`, `INVALID_ATR`, `INVALID_BASE_VOLUME`, `INVALID_IMPULSE`, `INVALID_PRICE`, `INVALID_STOP`, `INVALID_TARGET`, `INSUFFICIENT_NET_RR`.
* **Коды синхронизации котировок (`v1.2.2`):** `STALE_REFERENCE_QUOTE`, `STALE_EXECUTION_QUOTE`, `QUOTE_TIME_SKEW`, `INVALID_REFERENCE_QUOTE`, `INVALID_EXECUTION_QUOTE`, `INVALID_SYMBOL_MAPPING`, `INVALID_PRICE_SCALE`, `VENUE_PRICE_DESYNC`, `REFERENCE_CONTINUITY_BROKEN`.

### 3.4. SQL-запрос для диагностики `grade × stop_bucket`
```sql
SELECT
    grade,
    CASE
        WHEN stop_pct < 0.45 THEN '1_ultra_tight (<0.45%)'
        WHEN stop_pct < 0.90 THEN '2_normal (0.45-0.90%)'
        WHEN stop_pct < 1.80 THEN '3_medium (0.90-1.80%)'
        ELSE '4_wide (>=1.80%)'
    END AS stop_bucket,
    COUNT(*) AS trades_cnt,
    ROUND(100.0 * SUM(CASE WHEN result_r > 0 THEN 1 ELSE 0 END) / COUNT(*), 1) AS win_rate_pct,
    ROUND(AVG(result_r), 3) AS expectancy_r,
    ROUND(SUM(net_pnl_usd), 2) AS total_net_pnl_usd,
    ROUND(AVG(mfe_pct), 3) AS avg_mfe_pct,
    ROUND(AVG(mae_pct), 3) AS avg_mae_pct,
    SUM(CASE WHEN exit_reason = 'TIMEOUT' THEN 1 ELSE 0 END) AS timeouts_cnt
FROM apc_virtual_trades
WHERE status = 'CLOSED'
GROUP BY grade, stop_bucket
ORDER BY grade DESC, stop_bucket ASC;
```

---

## 4. Персистентный жизненный цикл кандидата (`APC v1.2.3`)

Главная идея: **событие запускает наблюдение за инструментом, а не немедленную попытку открыть сделку.**

```text
MARKET EVENT -> REGISTER_CANDIDATE -> WAIT_IMPULSE_CLOSE -> VALIDATE_IMPULSE
  -> WAIT_PULLBACK (k=1, k=2, k=3) -> WAIT_CONFIRMATION -> VALIDATE_SETUP
  -> CHECK_EXECUTION -> SIGNAL / REJECTED / EXPIRED
```

* **Состояния (`CandidateState`):** `DETECTED`, `WAIT_IMPULSE_CLOSE`, `WAIT_PULLBACK`, `WAIT_CONFIRMATION`, `SETUP_READY`, `EXECUTION_PENDING`, `SIGNAL`, `REJECTED`, `EXPIRED`.
* **Расчёт закрытия подтверждения:** `confirmation_close_ts = impulse_close_ts + (k + 1) * 60` (`k ∈ {1, 2, 3}`). Неудача на `k=1` не завершает наблюдение, если свеча может стать частью отката для `k=2` или `k=3`.
* **Ключевые параметры:** `APC_CANDIDATE_TTL_SEC=420`, `APC_MAX_PULLBACK_CANDLES=3`, `APC_CANDIDATE_REEVALUATE_ON_CLOSE=true`, `APC_CANDIDATE_PERSIST_ENABLED=true`, `APC_CANDIDATE_MERGE_EVENTS=true`, `APC_MIN_CLOSED_CANDLES=30`, `APC_ENTRY_TTL_SEC=30`.
* **Частичные исполнения и TIMEOUT:** `TP1_PENDING -> TP1_PARTIALLY_FILLED -> TP1_FILLED` (аналогично `TP2`); защита `Stage1` активируется только после полного исполнения запланированного `TP1_qty`. Время `TIMEOUT` (`20/30/45/60` мин) отсчитывается **строго от первоначального входа**.

---

## 5. Ключевые инженерные правила (APC Engineering Constitution)

* **RULE 12 — Realistic Fill Accounting:** касание лимитной цены не гарантирует исполнение; учёт `requested_qty`, `filled_qty`, `remaining_qty`, `average_fill_price`, `realized_fees`, `realized_pnl`, `unrealized_pnl`; идемпотентность обработки филов; отсутствие данных не трактуется как несрабатывание стопа.
* **RULE 13 — Atomic Portfolio Risk:** перед созданием виртуальной позиции атомарно проверяются слоты, экспозиция по символу, капитал, маржа, открытый риск, дневной бюджет, направленная и коррелированная экспозиция; управление открытыми позициями имеет приоритет над поиском кандидатов.
* **RULE 14 — Observability:** разделять сущности `MARKET_EVENT`, `CANDIDATE`, `SETUP_HYPOTHESIS`, `EVALUATION`, `EXECUTION_ATTEMPT`, `STRUCTURAL_SIGNAL`, `EXECUTABLE_SIGNAL`, `OPENED_POSITION`. Статусы проверок: `PASS`, `FAIL`, `NOT_EVALUATED`, `INSUFFICIENT_DATA`. Технические сбои считать отдельно от рыночных отказов.
* **RULE 15 — Reproducibility:** детерминированный результат при одинаковых снапшотах, конфиге, состоянии портфеля и времени. Сохранять `strategy_version`, `signal_model_version`, `candidate_policy_version`, `execution_policy_version`, `fill_model_version`, `risk_model_version`, `profile_id`, `config_hash`, `build_commit` (без секретов).
* **RULE 16 — Research Methodology:** разделять этапы `TECHNICAL_VALIDATION`, `DISCOVERY`, `CONFIGURATION_FREEZE`, `OUT_OF_SAMPLE_VALIDATION`, `EXECUTION_VALIDATION`. Не менять baseline только из-за высокого исторического expectancy; использовать парные сравнения.

---

## 6. Хронология выполненных шагов и текущий статус

* **Шаг 5 (`backend/apc/runner.py`):** создан `RunnerConfig`, потокобезопасный `APCShadowRunner`, дедупликация, кулдауны (`900s` / `1800s` / `7200s`), `sync_from_radar_db`. Тесты: `305 passed`.
* **Шаг 6 (`backend/apc/notifier.py`, `bot/main.py`):** добавлена защита от задержки свечи (`CANDLE_DELAY_TIMEOUT`), plain-text форматтеры Telegram, `APCBackgroundWorker`, команды `/apc`, `/apc_status`, `/apc_stats`, `/apc_last`, `/apc_pause`, `/apc_resume` (строго для `APC_ADMIN_CHAT_IDS` / `get_env_admin_ids()`).
* **Шаг 7 (Деплой на VPS `<VDS_IP>`):** локальный коммит `feat/apc-tg-shadow`, чистый архив `git archive`, горячий бэкап БД, настройка `.env` с `APC_ENABLED=true`, запуск `hudozhnik.service`.
* **Шаги 10–11 (`APC v1.1.0`):** расширен `engine.py` (`EvalMetrics` даже при `REJECTED`, откат 1–3 свечи, `TP1 -> BE -> TP2`), `SCHEMA_VERSION = 11`, фильтры ликвидности/фандинга/BTC, `parsing.py` для `scriner31`. Тесты: `349 passed`.
* **Этап 1 / Gate 1 (`APC v1.2.2`, `SCHEMA_VERSION = 13`):**
  * *Шаг 1.1 (`v1.2.2-a`):* `VenueQuoteSnapshot`, `SynchronizedQuoteResult`, конкурентный опрос `Reference + Execution`, точные `Decimal`-метрики. Тесты: `423 passed`.
  * *Шаг 1.2 (`v1.2.2-b`):* `backup_database()` с `PRAGMA integrity_check`, миграция v13 (29 новых колонок в `apc_evaluations`), интеграция `fetch_synchronized_quotes` в `runner.py`.
* **Этап 2 / Gate 2 (`APC v1.2.3`, `SCHEMA_VERSION = 14`):** закрыт! Персистентная таблица `apc_candidates` и `lifecycle.py`, полноценный `k=1..3`, мульти-биржевой отбор, `EXECUTION_PENDING`, приоритет `poll_open_trades` и свечной `High/Low Audit`. Тесты: `478 passed, 5 subtests passed, 0 failed`.
* **Текущая задача — Этап 3 / Gate 3 (`APC v1.2.4`, `SCHEMA_VERSION = 15`):**
  * Внедрение матрицы `checks_json` (`PASS`/`FAIL`/`NOT_EVALUATED`/`INSUFFICIENT_DATA`), `all_reject_reasons_json`, 9 экономических метрик трения.
  * Аналитика: монотонная воронка `get_apc_funnel`, статистика базиса `get_apc_desync_stats` (`0.08%`, `0.12%`, `0.20%`), `get_apc_nearmiss`, `get_apc_symbol_explain`, `get_exchange_health_metrics()`.
  * После завершения `v1.2.4-a` и `v1.2.4-b` (Telegram-команды `/apc_funnel`, `/apc_desync`, `/apc_health`, `/apc_candidates`, `/apc_nearmiss`, `/apc_explain`) планируется единый деплой на VPS на 24-часовое контрольное наблюдение Gate 3.

---

## 7. Три главных приоритета проекта

1. **Приоритет №1:** Доказать, что система технически не пропускает подходящие торговые возможности.
2. **Приоритет №2:** Доказать, что виртуальные финансовые результаты соответствуют воспроизводимым условиям исполнения.
3. **Приоритет №3:** Доказать, что торговая гипотеза имеет положительное математическое ожидание на независимой выборке — и только после этого решать вопрос о реальной торговле.