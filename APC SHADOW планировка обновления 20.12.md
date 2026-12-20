# APC Shadow v1.2.1 — Полная техническая документация

## 1. Назначение и архитектура системы

**APC (Anomaly Pullback Continuation)** — событийный скальпинг-фильтр для линейных фьючерсов (`USDT perpetual`), работающий в изолированном режиме **SHADOW** (виртуальные сделки без отправки реальных ордеров на биржу).

Стратегия **не ищет входы по EMA/RSI** и не покупает на пике свечи. Её задача — отличить начало устойчивого импульсного движения от ложного выноса по паттерну:

**Аномалия → Импульс ($I$) → Откат ($P_1 \dots P_k,\; k \in \{1,2,3\}$) → Подтверждение ($C$) → Вход по стакану → 3-ступенчатый выход (`TP1 / TP2 / Runner`)**

### Конвейер модулей (`tradingai-app`, ветка `feat/apc-tg-shadow`)

```text
[Источники событий]
  ├─ backend/apc/runner.py: fast_scan_market (10s тикер-пульс)
  ├─ backend/radar/: 5m-скан рынка (60s) → PUMP / DUMP / VOLUME_SURGE
  └─ backend/radar/: t.me/s/ каналы (15s) → триггеры + контекст 15m
         │
         ▼
[SQLite: radar_events / apc_market_events]
         │
         ▼
[APCShadowRunner (backend/apc/runner.py)]
  ├─ Разделение: быстрые триггеры vs 15-минутный контекстный буфер
  ├─ Риск-лимиты, слоты (SHADOW: 8 / LIVE: 2), кулдауны, пауза
  ├─ Reference Feed: Binance Futures → Bybit Linear (circuit-breaker 900s)
  │    └─ 1m-свечи, ATR, RVOL, Real OI Δ (в монетах), 1H-уровни
  ├─ Execution Venue: BingX → Bitunix → WEEX
  │    └─ ContractMeta (tick_size, qty_step, min_qty), живой BestBid / BestAsk
  └─ engine.analyze(..., lot_spec=...) (backend/apc/engine.py v1.2.1)
         │
         ▼
[SQLite: SCHEMA_VERSION = 12 (apc_evaluations, apc_virtual_trades)]
         │
         ▼
[Сопровождение (poll каждые 2s): ExitStage + High/Low Audit + 2-bar Trail]
         │
         ▼
[Telegram-бот (bot/main.py + notifier.py): карточки, /apc_status, /apc_stats, /apc_diag]
```

## 2. Источники данных и разделение бирж

### 2.1. Быстрые триггеры vs контекстные усилители

| Тип события | Источник | Макс. возраст / окно | Роль в APC |
|---|---|---|---|
| `PUMP`, `DUMP`, `VOLUME_SURGE` | Радар (5m-скан) | до `300s` | Триггер постановки в очередь |
| `PRICE_IMPULSE_UP/DOWN` | `fast_scan_market` (10s) | движение `>= 1.20%` за `10–60s`, анти-спам `180s` | Триггер (игнорирует неликвид `< $15M`) |
| `BUY_SPIKE`, `SELL_SPIKE` | `cryptoarsenal` | окно `<= 180s` (секундные спайки) | Триггер (`taker_confirmed`) |
| `SHORT_LIQUIDATIONS`, `LONG_LIQUIDATIONS` | `binanceliquidations`, `bybitliquidations` | буфер `15m` (порог `>= $50K`) | Контекстный бустер `Score` |
| `OI_SPIKE` | `oiscreener`, `#OIAlerts` | буфер `15m` | Контекстный бустер `Score` |
| Длинные `BUY/SELL` (`10–15m`) | `cryptoarsenal` | буфер `15m` | Только контекст (не запускают вход) |
| `WHALE_TRANSFER`, `EXCHANGE_DEPOSIT/WITHDRAWAL` | — | — | Игнорируются |

### 2.2. Разделение Reference Feed и Execution Venue

* **Reference Feed (`APC_REFERENCE_EXCHANGES=binance,bybit`):**
  * Используется для получения чистых `1m`-свечей, `RVOL`, `ATR`, `1H`-свечей и монетного открытого интереса.
  * **Circuit-breaker:** при HTTP `403`, `418`, `429`, `451` или таймауте эталонная биржа исключается на `900` сек с переходом на следующую (`binance → bybit → биржа исполнения`).
  * **Масштаб `1000`-префиксов:** при сопоставлении `PEPEUSDT ↔ 1000PEPEUSDT` применяется `price_scale = 0.001` или `1000`.
  * Все цены эталонных свечей квантуются в целочисленные тики **биржи исполнения** `exec_meta.tick_size`.
* **Execution Venue (`bingx → bitunix → weex`):**
  * Строго одна биржа на весь цикл оценки и жизни сделки.
  * Отсюда берутся `ContractMeta` (`tick_size`, `qty_step`, `min_qty`, `min_notional`, `contract_multiplier`) и живые `BestBid / BestAsk` (без fallback на `lastPrice` или `markPrice`).
* **Контроль рассинхрона цен (`VENUE_PRICE_DESYNC`):**
  $$\text{ExecMid} = \frac{\text{Bid}_{\text{ticks}} + \text{Ask}_{\text{ticks}}}{2} \cdot \text{tick\_size}$$
  $$\text{Desync}(\%) = \frac{|\text{ExecMid} - \text{RefMid}|}{\text{RefMid}} \times 100 \le 0.08\%$$
## 3. Временная модель и базовые индикаторы (`backend/apc/engine.py`)

Все расчёты цен ведутся в **целочисленных тиках (`int`)** через `Decimal`:

$$\text{ticks} = \text{price\_to\_ticks}(\text{price},\; \text{tick\_size}), \qquad \text{close\_ts\_sec} = \left\lfloor \frac{\text{open\_time\_ms}}{1000} \right\rfloor + 60$$

### 3.1. Окно свечей и привязка события
* Требуется минимум `24` полностью закрытые последовательные `1m`-свечи с шагом ровно `60` сек (`CANDLE_GAP`, `NOT_ENOUGH_CANDLES`, `FUTURE_CANDLE`).
* Свеча подтверждения $C$ — всегда последняя закрытая свеча `candles[-1]`.
* Перебирается длина отката $k \in \{1, 2, 3\}$ (при `len(history) >= 21`):
  * `impulse` $I$ = `candles[-(k + 2)]`
  * `pullback_window` $P_1 \dots P_k$ = `candles[-(k + 1) : -1]`
  * `history` $H$ = `candles[: -(k + 2)]` (строго **до** импульса, чтобы аномалия не раздувала базу)
* Привязка события с допуском `event_grace_sec = 185` (под 5m-Радар):
  $$I.\text{ts} - 60 \le \text{event.ts} < \min(C.\text{ts} + 1,\; I.\text{ts} + \text{event\_grace\_sec})$$
* Возраст подтверждения: $\text{now} - C.\text{ts} \le 30\text{ s}$ (`SIGNAL_EXPIRED`).
* Возраст котировки: $\text{now} - \text{quote.ts} \le 3\text{ s}$ (`STALE_QUOTE`).

### 3.2. Базовая волатильность `ATR(14)` и объём `RVOL`

$$\text{TR}_i = \max\left(H_i - L_i,\; \vert{}H_i - C_{i-1}\vert{},\; \vert{}L_i - C_{i-1}\vert{}\right)$$
$$\text{ATR}_{14} = \text{SMA}(\text{TR},\; 14) \quad \text{(простое среднее, без сглаживания Wilder)}$$
$$\text{ATR\%} = \frac{\text{ATR}_{14}}{H_{\text{last}}.\text{close}} \times 100 \in [0.05\%,\; 2.20\%]$$

$$\text{BaselineVolume} = \text{Median}\left(\text{Volume}(H_{-20:})\right), \qquad \text{RVOL} = \frac{I.\text{volume}}{\text{BaselineVolume}} \ge 2.0$$

## 4. Геометрия паттерна (`I → P → C`)

### 4.1. Импульсная свеча $I$
$$B_I = \vert{}I.\text{close} - I.\text{open}\vert{}, \qquad R_I = I.\text{high} - I.\text{low}$$
$$\text{ImpulseATR} = \frac{B_I}{\text{ATR}_{14}} \in [1.80,\; 6.00], \qquad \text{BodyRatio} = \frac{B_I}{R_I} \ge 0.60$$
* **LONG:** $I.\text{close} > I.\text{open}$ и $I.\text{close} > \max_{h \in H_{-20:}} h.\text{high}$ (`NO_BREAKOUT`).
* **SHORT:** $I.\text{close} < I.\text{open}$ и $I.\text{close} < \min_{h \in H_{-20:}} h.\text{low}$ (`NO_BREAKOUT`).
* Конфликт направления с событием (`UNKNOWN` разрешён): `DIRECTION_CONFLICT`.

### 4.2. Окно отката $P_1 \dots P_k$ ($k \in \{1, 2, 3\}$)
$$P_{\text{high}} = \max_{j=1..k} P_j.\text{high}, \qquad P_{\text{low}} = \min_{j=1..k} P_j.\text{low}$$
$$P_{\text{body\_high}} = \max_{j=1..k} \max(P_j.\text{open},\; P_j.\text{close}), \qquad P_{\text{body\_low}} = \min_{j=1..k} \min(P_j.\text{open},\; P_j.\text{close})$$

* Глубина отката:
  * **LONG:** $\text{PullbackRatio} = \dfrac{I.\text{close} - P_{\text{low}}}{B_I} \in [0.20,\; 0.60]$
  * **SHORT:** $\text{PullbackRatio} = \dfrac{P_{\text{high}} - I.\text{close}}{B_I} \in [0.20,\; 0.60]$
* Удержание старта импульса (`INVALID_PULLBACK`):
  * **LONG:** для всех $j$: $P_j.\text{close} > I.\text{open}$, последняя свеча отката $P_k.\text{close} < I.\text{close}$ (при $k=1$: $P_1.\text{close} < P_1.\text{open}$).
  * **SHORT:** для всех $j$: $P_j.\text{close} < I.\text{open}$, последняя свеча отката $P_k.\text{close} > I.\text{close}$ (при $k=1$: $P_1.\text{close} > P_1.\text{open}$).
* Объём отката (`EXCESS_PULLBACK_VOLUME`):
  $$\text{mean}(P_j.\text{volume}) \le 0.80 \cdot I.\text{volume} \quad \text{и} \quad \max(P_j.\text{volume}) \le I.\text{volume}$$

### 4.3. Свеча подтверждения $C$ (устранение клинча теней и микро-свипов)
* Объём: $C.\text{volume} \ge 1.20 \cdot \text{BaselineVolume}$ (`LOW_CONFIRMATION_VOLUME`).
* Адаптивный лимит погони:
  $$\text{MaxChase}_{\text{ticks}} = \max\left(\lfloor 0.55 \cdot \text{ATR}_{14} \rfloor,\; \lfloor 0.25 \cdot B_I \rfloor\right)$$
* Close Location Value (`confirm_min_clv`):
  * **LONG:** $\text{CLV} = \dfrac{C.\text{close} - C.\text{low}}{C.\text{high} - C.\text{low}}$
  * **SHORT:** $\text{CLV} = \dfrac{C.\text{high} - C.\text{close}}{C.\text{high} - C.\text{low}}$
* Для **LONG** (для **SHORT** строго зеркально):
  1. $C.\text{close} > C.\text{open}$
  2. $C.\text{close} > \max(P_{\text{body\_high}},\; P_k.\text{high})$ (пробой **тел** отката и полной тени последней свечи $P_k$, без блокировки инерционным фитилём $P_1$)
  3. $C.\text{close} \ge I.\text{close} - 0.15 \cdot B_I$ (допуск `confirmation_reclaim_tol = 0.15`)
  4. $C.\text{close} - I.\text{close} \le \text{MaxChase}_{\text{ticks}}$
  5. Микро-свип ликвидности:
     $$C.\text{low} \ge P_{\text{low}} - \lfloor 0.15 \cdot \text{ATR}_{14} \rfloor \quad \text{и} \quad \min(C.\text{open},\; C.\text{close}) \ge P_{\text{low}}$$
  6. $\text{CLV} \ge \text{confirm\_min\_clv}$

## 5. Микроструктура, спред и инвариант трения

$$\text{Mid} = \frac{\text{Ask} + \text{Bid}}{2}, \qquad \text{Spread\%} = \frac{\text{Ask} - \text{Bid}}{\text{Mid}} \times 100 \le 0.04\%$$

$$\text{Spread}_{\text{ticks}} = \text{Ask} - \text{Bid}, \qquad \text{EntrySlip}_{\text{ticks}} = \left\lceil \text{ref\_price} \cdot \frac{\text{entry\_slip\_bps}}{10\,000} \right\rceil$$

* **LONG:** $\text{Entry} = \text{Ask} + \text{EntrySlip}_{\text{ticks}}$, структурный $\text{SL} = \min(P_{\text{low}},\; C.\text{low}) - \max(1,\; \lceil 0.10 \cdot \text{ATR}_{14} \rceil)$.
* **SHORT:** $\text{Entry} = \text{Bid} - \text{EntrySlip}_{\text{ticks}}$, структурный $\text{SL} = \max(P_{\text{high}},\; C.\text{high}) + \max(1,\; \lceil 0.10 \cdot \text{ATR}_{14} \rceil)$.
* Отклонение от подтверждения (`ENTRY_TOO_FAR`):
  $$\frac{\vert{}\text{Entry} - C.\text{close}\vert{}}{C.\text{close}} \times 100 \le 0.20\%$$
* Дистанция стопа (`STOP_OUT_OF_RANGE`):
  $$D_{\text{ticks}} = \vert{}\text{Entry} - \text{SL}\vert{}, \qquad D\% = \frac{D_{\text{ticks}}}{\text{Entry}} \times 100 \in [0.45\%,\; 3.20\%]$$
* **Динамический инвариант трения (`STOP_DOMINATED_BY_FRICTION`):**
  $$\text{TotalFriction}_{\text{ticks}} = \text{Spread}_{\text{ticks}} + \text{EntrySlip}_{\text{ticks}} + \text{Cost}_{\text{stop\_ticks}}$$
  $$D_{\text{ticks}} \ge 4.0 \cdot \text{TotalFriction}_{\text{ticks}}$$
## 6. Раздельная экономика (`Maker TP` vs `Taker SL`) и цели

В `v1.2.1` используются раздельные издержки в базисных пунктах (`bps`):
* `taker_fee_bps = 5.0` (вход по рынку и выход по Stop-Market / Timeout)
* `maker_fee_bps = 2.0` (лимитные Reduce-Only ордера на `TP1` и `TP2`)
* `entry_slip_bps = 2.0` (проскальзывание входа, уже внутри `Entry`)
* `stop_slip_bps = 8.0` (стресс-проскальзывание при срабатывании стопа)

$$\text{ceil\_bps\_ticks}(p,\; b) = \left\lceil p \cdot \frac{b}{10\,000} \right\rceil$$

$$\text{Cost}_{\text{stop\_ticks}} = \text{ceil\_bps\_ticks}(\text{Entry},\; \text{taker\_fee\_bps} + \text{taker\_fee\_bps} + \text{stop\_slip\_bps})$$
$$\text{Cost}_{\text{tp\_ticks}} = \text{ceil\_bps\_ticks}(\text{Entry},\; \text{taker\_fee\_bps} + \text{maker\_fee\_bps})$$

$$\text{NetRisk}_{\text{ticks}} = D_{\text{ticks}} + \text{Cost}_{\text{stop\_ticks}}$$

$$\text{TP}(M)_{\text{ticks}} = \left\lceil M \cdot \text{NetRisk}_{\text{ticks}} + \text{Cost}_{\text{tp\_ticks}} \right\rceil$$

* `TP1` ($M = 1.00$): $\text{Entry} \pm \text{TP}(1.00)_{\text{ticks}}$
* `BE Trigger` ($+1.30\text{R}$): порог перевода защитного стопа в полный безубыток
* `TP2` ($M = 1.80$): $\text{Entry} \pm \text{TP}(1.80)_{\text{ticks}}$

### Адаптивный потолок достижимости цели (`TARGET_TOO_FAR`)
$$\text{MaxReachableTP}_{\text{ticks}} = \max\left(\lceil 5.5 \cdot \text{ATR}_{14} \rceil,\; \lceil 1.65 \cdot R_I \rceil\right)$$
Отклонение по `TARGET_TOO_FAR`, только если $\text{TP2}_{\text{ticks}} > \text{MaxReachableTP}_{\text{ticks}}$.

## 7. Скоринг (`Score 60–100`) и риск-профили

| Критерий | Баллы | Примечание |
|---|---|---|
| Базовая геометрия APC пройдена | `60` | `I → P(1..3) → C`, трение, спред |
| `RVOL >= 3.0` | `+5` | Повышенный относительный объём |
| `ImpulseATR` в `[2.0, 3.5]` | `+5` | Оптимальный размер импульса |
| `PullbackRatio` в `[0.30, 0.50]` | `+5` | Здоровый откат |
| `taker_confirmed` | `+10` | Быстрые `BUY/SELL_SPIKE` |
| `obi_confirmed` | `+5` | Если доступен стакан (`None` не штрафует) |
| `cross_exchange_confirmed` | `+5` | Подтверждение ≥ 2 бирж |
| `oi_confirmed` | `+5` | Реальный прирост `OI Δ` |

| Grade | Score | Допуск | Риск (`paper_equity_usd = $1000`) | Схема выхода |
|---|---|---|---|---|
| **C** | `60–69` | Отклонён (`SCORE_BELOW_MIN_EXECUTION`), пишется в БД | — | Только аналитика |
| **B** | `70–79` | Разрешён | `risk_pct_grade_b` (`0.20%`) | `70% TP1 / 30% TP2 / 0% Runner` |
| **A** | `80–89` | Разрешён | `risk_pct_grade_a` (`0.35%`) | `50% TP1 / 25% TP2 / 25% Runner` |
| **A+** | `90–100` | Разрешён | `risk_pct_grade_a_plus` (`0.40%`) | `50% TP1 / 25% TP2 / 25% Runner` |

## 8. Расчёт лота (`LotSpec` и `TradePlan`)

$$\text{risk\_usd} = \text{equity} \cdot \frac{\text{risk\_pct}}{100}$$
$$\text{risk\_per\_unit\_usd} = (D_{\text{ticks}} + \text{Cost}_{\text{stop\_ticks}}) \cdot \text{tick\_size}$$
$$\text{raw\_qty} = \min\left(\frac{\text{risk\_usd}}{\text{risk\_per\_unit\_usd}},\; \frac{\text{equity} \cdot \text{max\_leverage}}{\text{entry\_price}}\right)$$
$$\text{total\_steps} = \left\lfloor \frac{\text{raw\_qty}}{\text{qty\_step}} \right\rfloor$$

* Если `total_steps <= 0` или меньше `min_order_steps` → отказ `INVALID_POSITION_SIZE`.
* Каскад распределения `allocate_leg_steps(total_steps, min_order_steps, want_runner)`:
  * При нехватке шагов для дробления на 3 ноги → деградация в 2 ноги (`TP1/TP2`) или 1 ногу (`TP1`), выставляется флаг `lot_split_degraded = True`.
  * Если фактический долларовый риск округлённого объёма отклоняется от целевого `risk_usd` более чем на `25%` → флаг `lot_step_distortion = True`.
* `initial_risk_usd` фиксируется строго по фактическому округлённому объёму:
  $$\text{initial\_risk\_usd} = \text{actual\_qty} \cdot (D_{\text{ticks}} + \text{Cost}_{\text{stop\_ticks}}) \cdot \text{tick\_size}$$

## 9. Трёхступенчатый автомат сопровождения (`ExitStage`)

1. **`TP1` (`50%` / `70%`):** закрывается лимитным ордером **точно по цене `tp1`**, комиссия `maker_fee_bps` (`0` проскальзывания).
   * Стоп остатка подтягивается на `Stage1 SL` (`-0.35R` от входа / под свечу $C$, **не сразу в безубыток**):
     $$\text{LONG:}\quad \text{SL}_{\text{stage1}} = \max\left(\text{SL}_{\text{init}},\; \min\left(\text{Entry},\; \max\left(C.\text{low} - \text{buf},\; \text{Entry} - \lfloor 0.35 \cdot D_{\text{ticks}} \rfloor\right)\right)\right)$$
2. **`BE Trigger` (`+1.30 Net R`):** монотонный перенос стопа остатка в полный безубыток:
   $$\text{BE}_{\text{stop}} = \text{Entry} \pm \text{Cost}_{\text{stop\_ticks}}$$
3. **`TP2` (`25%` / `30%`):** закрывается лимитным ордером **точно по цене `tp2`**, комиссия `maker_fee_bps` (`0` проскальзывания).
   * Если `runner_steps == 0` (`Grade B` или деградация лота) → полное закрытие `TAKE_PROFIT` (без дублирующего уведомления `TP2`).
4. **`Runner` (`25%`, только `A / A+`):** сопровождается 2-свечным структурным трейлингом по **полностью закрытым** `1m`-свечам (`c.ts <= now_ts`):
   $$\text{LONG:}\quad \text{SL}_{\text{cand}} = \min(L_{t-1},\; L_{t-2}) - \text{buf}, \qquad \text{SL}_{\text{new}} = \max(\text{SL}_{\text{curr}},\; \text{SL}_{\text{cand}})$$
   $$\text{SHORT:}\quad \text{SL}_{\text{cand}} = \max(H_{t-1},\; H_{t-2}) + \text{buf}, \qquad \text{SL}_{\text{new}} = \min(\text{SL}_{\text{curr}},\; \text{SL}_{\text{cand}})$$
5. **Выход по стопу (`INITIAL_SL`, `STAGE1_STOP`, `BREAKEVEN_STOP`, `RUNNER_TRAIL_STOP`):**
   * Рыночный ордер с `stop_slip_bps = 8.0` в худшую сторону от `trigger = min(quote.bid, current_sl)` (для `LONG`) / `max(quote.ask, current_sl)` (для `SHORT`) и комиссией `taker_fee_bps = 5.0`.
6. **Выход по `TIMEOUT` (`1200s` / 20 мин):**
   * Закрытие остатка по `quote` с `entry_slip_bps = 2.0` и `taker_fee_bps = 5.0`.
7. **Правила `High/Low Audit` (защита от ложных выносов и пропусков):**
   * Свечной экстремум (`c.low / c.high`) проверяется на прокол `current_sl` **только для свечей, открывшихся не раньше установки этого уровня стопа**: `c_open_ts >= max(entry_ts, sl_armed_ts)`.
   * **`Pessimistic Fill Rule`:** если внутри одной валидной свечи одновременно задеты и активный `current_sl`, и очередной `TP` — всегда засчитывается `current_sl`.
## 10. Контекстные и рыночные фильтры (`runner.py`)

### 10.1. Точный расчёт `Real OI Δ` (без ложного fallback)
1. **Приоритет:** прямой запрос 5-минутной истории открытого интереса **в базовых монетах/контрактах** (`Binance openInterestHist` / `Bybit open-interest`, кэш `60s`).
2. **Если доступен только долларовый OI** и есть синхронное 5m-изменение цены ($\Delta P_{5\text{m}}$):
   $$\Delta \text{OI}_{\text{real}}(\%) = \left(\frac{1 + \Delta \text{OI}_{\text{USD}} / 100}{1 + \Delta P_{5\text{m}} / 100} - 1\right) \times 100\%$$
3. **Если $\Delta P_{5\text{m}}$ отсутствует** (и нет монетного OI): строго `real_oi_delta_pct = None`, `oi_confirmed = None`.

### 10.2. Ликвидность, фандинг и поводырь `BTC`
* **`LOW_LIQUIDITY_24H`:** суточный оборот `< $15,000,000`.
* **`FUNDING_OVERHEATED`:** запрет `LONG` при `funding >= +0.05%`, запрет `SHORT` при `funding <= -0.05%`.
* **`BTC_ADVERSE_MOVE`:** запрет `LONG` при `BTC 5m <= -0.35%`, запрет `SHORT` при `BTC 5m >= +0.35%`.
* **`BTC_VOLATILITY_SHOCK`:** при $|\Delta \text{BTC}_{5\text{m}}| \ge 0.90\%$ **или** размахе последней `1m`-свечи `BTC` $\ge 0.50\%$ включается пауза **`300s` (5 мин)** на открытие любых сделок по альткоинам.

### 10.3. Фильтр препятствия старшего ТФ (`HTF_WALL_AHEAD`)
Вызывается лениво **только после** получения `SIGNAL` от ядра. Берутся `high_24h / low_24h` и кэшируемые `24` закрытые `1H`-свечи (фрактальные свинги: $H_i \ge \max(H_{i-2}, H_{i-1}, H_{i+1}, H_{i+2})$).

Для **LONG** (для **SHORT** зеркально): выбираются непробитые уровни $L > \text{Entry}$ (ни одна `1H`-свеча за последние 6 часов не закрылась строго выше $L$). Если до ближайшего уровня:
$$L_{\text{nearest}} - \text{Entry} < 0.85 \cdot |\text{TP1} - \text{Entry}|$$
сигнал отклоняется с кодом `HTF_WALL_AHEAD` (с сохранением `score` и `grade`).

### 10.4. Риск-лимиты и кулдауны
* Параллельные позиции: `SHADOW = 8`, `LIVE = 2` (`max_positions_per_asset = 1`).
* Дневные лимиты: `shadow_max_trades_per_day = 50`, `max_daily_loss_pct = 1.50%`.
* Кулдауны: `15 мин` после плюсовой сделки, `30 мин` после `STOP_LOSS` / минуса, `120 мин` глобальной паузы после `3` убытков подряд.

## 11. База данных SQLite (`SCHEMA_VERSION = 12`)

Основные таблицы:
* `apc_market_events` — все входящие события (триггеры и контекст).
* `apc_evaluations` — все оценки (`SIGNAL` и `REJECTED`), включая `strategy_version`, `score`, `grade`, `stop_pct`, `pullback_candles`, `total_friction_ticks`, `cost_stop_ticks`, `cost_tp_ticks`, `tp1_price`, `tp2_price`, `sl_stage1_price`, `be_trigger_price`, `lot_split_degraded`, `lot_step_distortion`.
* `apc_virtual_trades` — виртуальные сделки со стадиями `exit_stage`, `current_sl`, `sl_armed_ts`, `sl_stage1`, `be_trigger`, `tp2`, `qty_step`, `tp1_steps`, `tp2_steps`, `runner_steps`, `remaining_steps`, `tp1_exit_price/ts`, `tp2_exit_price/ts`, `realized_gross_pnl_usd`, `realized_commission_usd`, `gross_pnl_usd`, `commission_usd`, `net_pnl_usd`, `result_r`, `mfe_pct`, `mae_pct`, `last_trail_candle_ts`.

Статистика `v1.2.1` строго изолирована от архивных записей `v1.0.0` и `v1.1.0`.

## 12. Диагностические срезы (`/apc_diag`) и критерии Live

Функция `get_apc_diagnostics()` формирует 4 среза:
1. **Классы `Grade` (`A+`, `A`, `B`, `C`):** кол-во сигналов, отклонённые `C`, сделки, `WR`, `Expectancy R`, `Profit Factor`, `Net PnL`.
2. **Ширина стопа $D\%$:** корзины `<0.45%`, `0.45–0.90%`, `0.90–1.80%`, `>=1.80%`, `unknown` + матрица `grade × stop_bucket`.
3. **Длина отката $k$ (`1, 2, 3`) и исходы:** `SL`, `Stage1`, `BE`, `TP`, `Runner`, `Timeout` и общая доля `TIMEOUT%`.
4. **`MFE / MAE` по исходам:** `SL_LOSS`, `TP1_PROTECTED`, `TREND_WIN`, `TIMEOUT` (средние, медианы и `median_mfe_r`).

Критерии готовности к переходу на реальные ордера (ready_for_live)

Все условия должны выполняться одновременно:

    Закрытых сделок v1.2.1 ≥150≥150
    Expectancy >= +0.18 Net R на сделку
    Profit Factor >= 1.35
    Доля TIMEOUT <= 20.0%
    Устойчивость: net_r_ex_top2 > 0 (результат остаётся положительным при исключении 2 самых прибыльных сделок выборки)

13. Боевая конфигурация .env (v1.2.1)

ini

# Включение и тайминги
APC_ENABLED=true
APC_POLL_INTERVAL_SEC=2
APC_ENTRY_TTL_SEC=30
APC_MAX_QUOTE_AGE_SEC=3
APC_TRADE_TIMEOUT_SEC=1200
APC_EVENT_GRACE_SEC=185

# Параллельность и лимиты
APC_SHADOW_MAX_OPEN_POSITIONS=8
APC_LIVE_MAX_OPEN_POSITIONS=2
APC_SHADOW_MAX_TRADES_PER_DAY=50
APC_PAPER_EQUITY_USD=1000

# Микроструктура, ликвидность и качество
APC_MAX_SPREAD_PCT=0.04
APC_MIN_STOP_PCT=0.45
APC_MAX_STOP_PCT=3.20
APC_MIN_STOP_TO_FRICTION_RATIO=4.0
APC_MAX_ATR_PCT=2.20
APC_MAX_ENTRY_DEVIATION_PCT=0.20
APC_MIN_VOL_24H_USD=15000000
APC_MIN_EXECUTION_SCORE=70

# Модель комиссий и проскальзывания (bps)
APC_TAKER_FEE_BPS=5.0
APC_MAKER_FEE_BPS=2.0
APC_ENTRY_SLIP_BPS=2.0
APC_STOP_SLIP_BPS=8.0

# Эталонный фид, HTF и поводырь BTC
APC_REFERENCE_EXCHANGES=binance,bybit
APC_MAX_VENUE_DESYNC_PCT=0.08
APC_HTF_WALL_TP1_RATIO=0.85
APC_MAX_ABS_FUNDING_PCT=0.05
APC_BTC_MAX_ADVERSE_5M_PCT=0.35
APC_BTC_SHOCK_5M_PCT=0.90
APC_BTC_SHOCK_1M_RANGE_PCT=0.50
APC_BTC_SHOCK_COOLDOWN_SEC=300

# Ускоренный сканер и опрос лент
APC_FAST_SCAN_INTERVAL_SEC=10
APC_FAST_SCAN_MIN_MOVE_PCT=1.20
RADAR_CHANNEL_POLL_INTERVAL_SEC=15
RADAR_ENABLED_CHANNELS=cryptoarsenal,skrenner,oiscreener,binanceliquidations,bybitliquidations,scriner31
RADAR_MIN_LIQUIDATION_USD=50000

14. Админ-команды Telegram-бота

    /apc_status — состояние воркера, слоты (X / 8), Reference Feed, быстрый сканер, статус BTC Shock, кулдауны.
    /apc_diag (или /apc_diag all / /apc_diag 1.1.0) — 4 диагностических среза v1.2.1 и чек-лист Готовность к Live (N/150).
    /apc_stats (или /apc_stats 1.2.1 / /apc_stats all) — сводная статистика, Expectancy R, Profit Factor, топ отказов.
    /apc_last — последние оценки с Grade/Score, Stop%, ATR%, RVOL, Pullback%, Spread% и причиной отказа.
    /apc_pause / /apc_resume — пауза приёма новых кандидатов (уже открытые сделки штатно доводятся до выхода).

15. Справочник основных кодов отказа (RejectReason)

    Данные и время: NOT_ENOUGH_CANDLES, CANDLE_GAP, FUTURE_CANDLE, SIGNAL_EXPIRED, CANDLE_DELAY_TIMEOUT, INVALID_QUOTE_TIME, STALE_QUOTE, EVENT_CANDLE_MISMATCH, MISSING_CONTRACT_SPEC, MISSING_BID_ASK.
    Ликвидность и спред: LOW_LIQUIDITY_24H, SPREAD_TOO_HIGH, VENUE_PRICE_DESYNC, ENTRY_TOO_FAR.
    Геометрия свечей: ATR_OUT_OF_RANGE, LOW_RELATIVE_VOLUME, WEAK_IMPULSE_BODY, IMPULSE_OUT_OF_RANGE, DIRECTION_CONFLICT, NO_BREAKOUT, INVALID_PULLBACK, PULLBACK_OUT_OF_RANGE, EXCESS_PULLBACK_VOLUME, LOW_CONFIRMATION_VOLUME, NO_CONFIRMATION.
    Риск и экономика: STOP_OUT_OF_RANGE, STOP_DOMINATED_BY_FRICTION, TARGET_TOO_FAR, INVALID_POSITION_SIZE, SCORE_BELOW_MIN_EXECUTION.
    Контекст и лимиты: HTF_WALL_AHEAD, FUNDING_OVERHEATED, BTC_ADVERSE_MOVE, BTC_VOLATILITY_SHOCK, APC_PAUSED, SYMBOL_COOLDOWN, LOSS_STREAK_COOLDOWN, MAX_OPEN_POSITIONS, MAX_ASSET_POSITIONS, MAX_DAILY_TRADES, MAX_DAILY_LOSS.

Дополнение к разделу 9.1 (зеркальная формула Stage1 SL для SHORT)

SHORT:SLstage1=min⁡(SLinit,  max⁡(Entry,  min⁡(C.high+buf,  Entry+⌊0.35⋅Dticks⌋)))SHORT:SLstage1​=min(SLinit​,max(Entry,min(C.high+buf,Entry+⌊0.35⋅Dticks​⌋)))

где buf=max⁡(1,  ⌈0.10⋅ATR14⌉)buf=max(1,⌈0.10⋅ATR14​⌉).
Дополнение к разделу 10.2 (ликвидность для Live)

    SHADOW: минимум $15M (APC_MIN_VOL_24H_USD=15000000).
    Будущий автоматический LIVE-режим (без ручного фильтра): рекомендовано поднять до $25M.

Дополнение к разделу 12 (SQL-запрос для ручной проверки в SQLite)

SQL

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

Дополнение к разделу 15 (технические коды валидации ядра)

    INVALID_CONFIG, INVALID_CANDLE, INVALID_QUOTE, INVALID_EVENT_DIRECTION, INVALID_EVENT_TIME, INVALID_ATR, INVALID_BASE_VOLUME, INVALID_IMPULSE, INVALID_PRICE, INVALID_STOP, INVALID_TARGET, INSUFFICIENT_NET_RR.

Финальные технические уточнения (к разделам 2, 7, 8, 9 и 14)

Доп. каналы и кэши: в t.me/s/ также опрашиваются skrenner и scriner31 (входят в RADAR_ENABLED_CHANNELS). Окно снимков fast_scan_market — 90s; кэш 24h-тикеров и монетного OI — 60s; кэш 1H-свечей — 600s; кэш ContractMeta — 3600s.
Плечо и ограничения: max_leverage = 3x, режим маржи isolated; усреднение (averaging down) и мартингейл строго запрещены.
Полнота данных в Score: отсутствующие признаки сохраняются как None (null), не штрафуют балл и отражаются в data_coverage; Score — аналитический рейтинг качества сетапа, а не вероятность прибыли.
Формулы MFE, MAE и Result R (неотрицательные % от Entry по исполнимой стороне — Bid для LONG, Ask для SHORT):
LONG:MFE%=max⁡(0,  Pmax⁡−EntryEntry×100),MAE%=max⁡(0,  Entry−Pmin⁡Entry×100)LONG:MFE%=max(0,EntryPmax​−Entry​×100),MAE%=max(0,EntryEntry−Pmin​​×100)
SHORT:MFE%=max⁡(0,  Entry−Pmin⁡Entry×100),MAE%=max⁡(0,  Pmax⁡−EntryEntry×100)SHORT:MFE%=max(0,EntryEntry−Pmin​​×100),MAE%=max(0,EntryPmax​−Entry​×100)
Result R=NetPnLUSDInitialRiskUSDResult R=InitialRiskUSD​NetPnLUSD​​
Доступ и контроль просадки: админ-доступ ограничивается APC_ADMIN_CHAT_IDS (алиас /apc выводит статус/справку); в live_readiness дополнительно отслеживается max_losing_streak (не хуже расчётной серии для текущего Win Rate).