# CONTEXT.md — «Художник» («Рынок Нарисован»)

Актуальный рабочий срез проекта. Секреты хранятся только в `.env` (никогда не выводить и не коммитить).

## 1. Ветка `feat/apc-tg-shadow` (2026-12-20)
- Gate 1 `APC v1.2.2` — коммит `c1f9b03`.
- Gate 2 `APC v1.2.3` зафиксирован локальным коммитом `a67faad` (`feat(apc): v1.2.3 persistent candidate lifecycle, multi-venue selection and execution retry`).
- Шаг 3.1 (`v1.2.4-a`) выполнен в рабочем дереве БЕЗ коммита и деплоя на VDS (ожидает подтверждения).
- Боевой `.env` и `data/hudozhnik.db` не трогались; деплой не выполнялся.

## 2. Что вошло в Gate 2 (`v1.2.3`, коммит `a67faad`)
- `backend/db.py`: `SCHEMA_VERSION = 14`, таблицы `apc_candidates`/`apc_market_snapshots`/`apc_execution_attempts`, версионирование и частичный уникальный индекс импульса.
- `backend/apc/market_data.py`: `RawCandle`, raw-reference, мульти-биржевые синхронизированные котировки.
- `backend/apc/lifecycle.py`: жизненный цикл кандидатов k=1..3, профили, TTL, выбор площадки и retry.
- `backend/apc/storage.py`: CRUD кандидатов/снимков/попыток, атомарное открытие сделки, дневной риск.
- `backend/apc/runner.py`: SQLite-кандидаты, `queue_hot`/`queue_plan`, мульти-биржа, `Execution Venue LOCKED`, восстановление после рестарта.
- `backend/apc/notifier.py`: приоритетный `poll_open_trades`, досылка `entry_notified=0`.
- Проверки Gate 2: `478 passed, 5 subtests passed` (`-W error`), `git diff --check` OK.

## 3. Шаг 3.1 — `APC v1.2.4-a` Full Rejection Diagnostics & Funnel (2026-12-20)
- `backend/db.py`: `SCHEMA_VERSION = 15`; идемпотентная миграция `_migrate_apc_v15_diagnostics_and_funnel`; 18 колонок `apc_evaluations`, 5 колонок `apc_candidates`, 3 колонки `apc_execution_attempts`, индексы `idx_apc_eval_symbol_ts`/`idx_apc_eval_cand_id`.
- `backend/apc/diagnostics.py` (новый): 9 групп проверок (`PASS/FAIL/NOT_EVALUATED/INSUFFICIENT_DATA`), `checks_json`, `all_reject_reasons`, `data_coverage`, экономика трения без блокировки, монотонная лестница из 18 стадий `FUNNEL_STAGE_KEYS` (`merge_stage_flags`, `update_candidate_stage_flags`).
- `backend/apc/market_data.py`: кольцевой буфер REST-телеметрии (deque 200 на площадку) и `get_exchange_health_metrics` (median/p95 RTT, ошибки, circuit breaker, без выдуманных чисел).
- `backend/apc/runner.py`: замер `evaluation_latency_ms`, loop-latency p95, `exchange_health`/`db_error_count` в `get_runtime_status`, stage flags и счётчики кандидата, запись всех v15-полей, новые поля попыток (`reference_exchange`, `signed_basis_pct`, `spread_pct_raw`), быстрый путь исполнения без лишних сетевых вызовов.
- `backend/apc/storage.py`: `APC_STRATEGY_VERSION = "1.2.4"` и аналитика `get_apc_funnel`, `get_apc_desync_stats`, `get_apc_nearmiss`, `get_apc_symbol_explain`, `get_apc_system_health`, `get_apc_profiles_summary`.
- `backend/apc/engine.py`: `APC_VERSION = STRATEGY_VERSION = "1.2.4"`; `SIGNAL_MODEL_VERSION = "1.2.1"` и торговые пороги BASELINE не менялись.
- `backend/apc/lifecycle.py`: добавлены поля счётчиков/флагов в `APCCandidateRecord`; политики 1.2.3/1.2.3 сохранены.
- `backend/apc/__init__.py`: экспортированы diagnostics и новые storage-функции.
- `bot/main.py`, `webapp/`, `backend/radar/`, `backend/exchanges/`, `backend/bot_copilot/` не менялись (Telegram-команды — Шаг 3.2).
- Проверки Шага 3.1: `python -m pytest -q -W error` — `494 passed, 5 subtests passed`, `0 failed/skipped`, новых тестов **16** (`tests/test_apc_diagnostics.py` — 7, `test_apc_storage.py` — 5, `test_apc_market_data.py` — 2, `test_apc_runner.py` — 2); `git diff --check` OK; `py_compile` изменённых модулей OK.
- В полном прогоне при финализации остаётся пре-существующий `ResourceWarning: unclosed SSLSocket` (не APC).

## 4. Осталось / дальше
- Коммит и деплой `APC v1.2.4-a` на VDS — только после подтверждения человека.
- Шаг 3.2 (`v1.2.4-b`): Telegram-команды наблюдаемости + деплой на VDS на 24ч наблюдение Gate 3.
- Ручная проверка в Telegram WebView на телефоне (тактилка, растяжка, темы, клавиатура).
- Решить судьбу веток `feat/haptics-and-rubber-overscroll`, `ui/heritage-ledger-v2`, `feat/apc-tg-shadow`.
