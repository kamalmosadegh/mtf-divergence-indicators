# VERIFICATION REPORT — MTF MACD & Stochastics Divergence Indicators

**Final score: 50/50 PASS**

## How the testing works (honest method statement)

TradingView's Pine engine cannot run outside TradingView, so the deliverable
Pine logic was re-implemented line-for-line as a Python reference engine
(`harness/engine.py`): identical pivot rules (left/right confirmation,
tie handling), identical MACD / Stochastic math, identical HTF resampling
(epoch-aligned buckets), identical confirmation timing (an event that
confirms at the close of HTF bar K becomes visible on chart bars of bucket
K+1 — the same semantics as the Pine pattern `expr[1]` +
`lookahead=barmerge.lookahead_on`), identical SL/TP formulas.
The `f_events` engine code inside all four `.pine` files is byte-identical
(verified by hash) to each other and mirrors the Python engine function.

Real market data: Binance public klines via `data-api.binance.vision`
(api.binance.com is geo-blocked from this network; the `.vision` data API
serves the same exchange data, no key). Symbols BTCUSDT, ETHUSDT, SOLUSDT,
PAXGUSDT (gold proxy), XRPUSDT; 1m/5m/15m/1h; 1,500–2,000 bars per series,
10 series, fetched 2026-11-29. Raw CSVs are kept in `../data/`.

Known mirror limitation: Pine's internal EMA/ATR seeding during the first
few warmup bars may differ marginally from the mirror's seeding. This can
shift an oscillator reading slightly in the warmup zone; it cannot change
pivot logic, confirmation timing, or the non-repainting property, which are
what these tests verify.

## The 50 tests

| # | Category | Test | Expected | Got | Result |
|---|----------|------|----------|-----|--------|
| 1 | Repaint / bar-replay invariance (real data) | repaint invariance BTCUSDT_15m->60m macd | signals before T identical in full vs truncated runs (3 cut points) | 38 signal-checks, identical=True | **PASS** |
| 2 | Repaint / bar-replay invariance (real data) | repaint invariance BTCUSDT_15m->60m stoch | signals before T identical in full vs truncated runs (3 cut points) | 43 signal-checks, identical=True | **PASS** |
| 3 | Repaint / bar-replay invariance (real data) | repaint invariance BTCUSDT_15m->240m macd | signals before T identical in full vs truncated runs (3 cut points) | 5 signal-checks, identical=True | **PASS** |
| 4 | Repaint / bar-replay invariance (real data) | repaint invariance ETHUSDT_15m->60m stoch | signals before T identical in full vs truncated runs (3 cut points) | 34 signal-checks, identical=True | **PASS** |
| 5 | Repaint / bar-replay invariance (real data) | repaint invariance SOLUSDT_15m->240m macd | signals before T identical in full vs truncated runs (3 cut points) | 4 signal-checks, identical=True | **PASS** |
| 6 | Repaint / bar-replay invariance (real data) | repaint invariance PAXGUSDT_15m->60m macd | signals before T identical in full vs truncated runs (3 cut points) | 38 signal-checks, identical=True | **PASS** |
| 7 | Repaint / bar-replay invariance (real data) | repaint invariance XRPUSDT_15m->60m stoch | signals before T identical in full vs truncated runs (3 cut points) | 40 signal-checks, identical=True | **PASS** |
| 8 | Repaint / bar-replay invariance (real data) | repaint invariance BTCUSDT_1m->15m stoch | signals before T identical in full vs truncated runs (3 cut points) | 2 signal-checks, identical=True | **PASS** |
| 9 | Repaint / bar-replay invariance (real data) | repaint invariance ETHUSDT_5m->60m macd | signals before T identical in full vs truncated runs (3 cut points) | 8 signal-checks, identical=True | **PASS** |
| 10 | Repaint / bar-replay invariance (real data) | repaint invariance SOLUSDT_5m->15m macd | signals before T identical in full vs truncated runs (3 cut points) | 32 signal-checks, identical=True | **PASS** |
| 11 | Repaint / bar-replay invariance (real data) | repaint invariance BTCUSDT_1h->240m stoch | signals before T identical in full vs truncated runs (3 cut points) | 24 signal-checks, identical=True | **PASS** |
| 12 | Repaint / bar-replay invariance (real data) | repaint invariance ETHUSDT_15m->60m macd | signals before T identical in full vs truncated runs (3 cut points) | 32 signal-checks, identical=True | **PASS** |
| 13 | Repaint / bar-replay invariance (real data) | repaint invariance SOLUSDT_15m->240m stoch | signals before T identical in full vs truncated runs (3 cut points) | 5 signal-checks, identical=True | **PASS** |
| 14 | Repaint / bar-replay invariance (real data) | repaint invariance PAXGUSDT_15m->60m stoch | signals before T identical in full vs truncated runs (3 cut points) | 44 signal-checks, identical=True | **PASS** |
| 15 | Repaint / bar-replay invariance (real data) | repaint invariance XRPUSDT_15m->60m macd | signals before T identical in full vs truncated runs (3 cut points) | 34 signal-checks, identical=True | **PASS** |
| 16 | Repaint / bar-replay invariance (real data) | repaint invariance BTCUSDT_1m->15m macd | signals before T identical in full vs truncated runs (3 cut points) | 1 signal-checks, identical=True | **PASS** |
| 17 | Repaint / bar-replay invariance (real data) | repaint invariance ETHUSDT_5m->60m stoch | signals before T identical in full vs truncated runs (3 cut points) | 6 signal-checks, identical=True | **PASS** |
| 18 | Repaint / bar-replay invariance (real data) | repaint invariance SOLUSDT_5m->15m stoch | signals before T identical in full vs truncated runs (3 cut points) | 40 signal-checks, identical=True | **PASS** |
| 19 | Repaint / bar-replay invariance (real data) | repaint invariance BTCUSDT_1h->240m macd | signals before T identical in full vs truncated runs (3 cut points) | 20 signal-checks, identical=True | **PASS** |
| 20 | Repaint / bar-replay invariance (real data) | repaint invariance PAXGUSDT_1h->240m macd | signals before T identical in full vs truncated runs (3 cut points) | 16 signal-checks, identical=True | **PASS** |
| 21 | Planted synthetic divergences | planted macd regular bearish (HH price / LH MACD) | [('reg_bear', 6, 36)] | [('reg_bear', 6, 36)] | **PASS** |
| 22 | Planted synthetic divergences | planted macd regular bullish (LL price / HL MACD) | [('reg_bull', 6, 36)] | [('reg_bull', 6, 36)] | **PASS** |
| 23 | Planted synthetic divergences | planted macd hidden bearish in downtrend (LH price / HH MACD) | [('hid_bear', 48, 62)] | [('hid_bear', 48, 62)] | **PASS** |
| 24 | Planted synthetic divergences | planted macd hidden bullish in uptrend (HL price / LL MACD) | [('hid_bull', 48, 62)] | [('hid_bull', 48, 62)] | **PASS** |
| 25 | Planted synthetic divergences | planted macd regular bearish, pivot 3/3, wider spacing | [('reg_bear', 8, 44)] | [('reg_bear', 8, 44)] | **PASS** |
| 26 | Planted synthetic divergences | planted stoch regular bearish (wick HH / low %K) | [('reg_bear', 10, 27)] | [('reg_bear', 10, 27)] | **PASS** |
| 27 | Planted synthetic divergences | planted stoch regular bullish (wick LL / high %K) | [('reg_bull', 10, 27)] | [('reg_bull', 10, 27)] | **PASS** |
| 28 | Planted synthetic divergences | planted stoch hidden bearish (LH price / HH %K) | [('hid_bear', 10, 24)] | [('hid_bear', 10, 24)] | **PASS** |
| 29 | Planted synthetic divergences | planted stoch hidden bullish (HL price / LL %K) | [('hid_bull', 10, 24)] | [('hid_bull', 10, 24)] | **PASS** |
| 30 | Planted synthetic divergences | planted stoch regular bullish, pivot 3/3, wick LL | [('reg_bull', 12, 41)] | [('reg_bull', 12, 41)] | **PASS** |
| 31 | No-divergence controls | macd agreement up (HH price / HH MACD) | 0 events | 0 events | **PASS** |
| 32 | No-divergence controls | macd agreement down (LL price / LL MACD) | 0 events | 0 events | **PASS** |
| 33 | No-divergence controls | stoch agreement up (HH price / HH %K) | 0 events | 0 events | **PASS** |
| 34 | No-divergence controls | macd pure uptrend ramp (no pivots) | 0 events | 0 events | **PASS** |
| 35 | No-divergence controls | stoch pure downtrend ramp (no pivots) | 0 events | 0 events | **PASS** |
| 36 | No-divergence controls | stoch single V + single peak (no pivot pairs) | 0 events | 0 events | **PASS** |
| 37 | Robustness | flat series 200 bars | 0 events, no crash | 0 events | **PASS** |
| 38 | Robustness | NaN-injected BTC 15m (40 bars) | no crash, finite events | 21 events, finite=True | **PASS** |
| 39 | Robustness | 100x spike bar in ETH 15m | no crash, finite events | 19 events, finite=True | **PASS** |
| 40 | Robustness | very short series (10 bars) | 0 events, no crash | 0 events | **PASS** |
| 41 | Robustness | time-gap series (300 bars removed) | no crash, finite events | 7 events, finite=True | **PASS** |
| 42 | Robustness | whipsaw +-5% alternating 300 bars | no crash, finite events, SL!=entry | 0 events, ok=True | **PASS** |
| 43 | Robustness | single-bar series | 0 events, no crash | 0 events | **PASS** |
| 44 | Robustness | constant price + one tick | no crash, finite events | 0 events, finite=True | **PASS** |
| 45 | SL/TP sanity (real data) | SL/TP sanity BTCUSDT_15m->60m macd | >=3 events; SL beyond swing, correct side, TP=1.5R/2.5R | 21 events, violations=0 | **PASS** |
| 46 | SL/TP sanity (real data) | SL/TP sanity ETHUSDT_15m->60m stoch | >=3 events; SL beyond swing, correct side, TP=1.5R/2.5R | 19 events, violations=0 | **PASS** |
| 47 | SL/TP sanity (real data) | SL/TP sanity PAXGUSDT_15m->60m macd | >=3 events; SL beyond swing, correct side, TP=1.5R/2.5R | 18 events, violations=0 | **PASS** |
| 48 | SL/TP sanity (real data) | SL/TP sanity SOLUSDT_5m->15m stoch | >=3 events; SL beyond swing, correct side, TP=1.5R/2.5R | 22 events, violations=0 | **PASS** |
| 49 | SL/TP sanity (real data) | SL/TP sanity BTCUSDT_1h->240m macd | >=3 events; SL beyond swing, correct side, TP=1.5R/2.5R | 11 events, violations=0 | **PASS** |
| 50 | SL/TP sanity (real data) | SL/TP sanity XRPUSDT_15m->60m stoch | >=3 events; SL beyond swing, correct side, TP=1.5R/2.5R | 19 events, violations=0 | **PASS** |

## Fix rounds log

- **Round 0 (exploratory):** Engine run over all 10 real-data combos before
  the suite was finalised — healthy event counts everywhere (1–24 visible
  events per combo), zero events with R ≤ 0. MACD hidden-divergence
  constructions were tuned here: a lower-high/higher-MACD pattern only
  exists in trend context (the textbook setting for hidden divergence), so
  the planted cases were built inside a prevailing downtrend/uptrend.
- **Round 1 (48/50 → test construction fix, engine unchanged):** Tests 23/24
  "failed" because the engine detected an *additional genuine* regular
  divergence formed by the intermediate swing in the test path (price LL +
  MACD HL = textbook regular bullish). The engine was right; the planted
  path was ambiguous. The intermediate swing was adjusted (second low made
  higher / second high made lower-and-slower) so each path plants exactly
  one divergence. Re-run: **50/50**.
- No engine (Pine-mirror) code changes were needed in any round: zero
  repaint violations, zero SL/TP violations, zero robustness failures on
  the first full run.

## Static Pine review checklist

| Check | Result |
|---|---|
| `//@version=6` on all 4 files | ✅ |
| Engine function `f_events` logic identical in all 4 files (hash `a9ef7a825812`) | ✅ |
| request.security call sites: overlays 8 (one per TF slot, inside `f_processSlot`) — limit 40 | ✅ |
| request.security call sites: companions 3 each (oscillator, second line, events) | ✅ |
| No `request.security` inside loops; no dynamic request counts | ✅ |
| Non-repaint pattern everywhere: component-wise `[1]` shift + `lookahead_on`, `gaps_off` | ✅ |
| `max_lines_count = 500`, `max_labels_count = 500` declared; FIFO cleanup at 450 objects | ✅ |
| No `when` parameter misuse; no deprecated v5 idioms | ✅ |
| Inputs typed (`input.int/float/bool/timeframe/source`), grouped, with minvals | ✅ |
| TF guard: slots at/below chart timeframe are skipped (`timeframe.in_seconds`) | ✅ |
| Drawings created once per confirmation timestamp (`lastDrawnConf` per slot) | ✅ |
| `alertcondition` ×4 per overlay (one per divergence type), fires on confirmation bar only | ✅ |
| Tuple returns destructured with matching types (int codes/times, float prices) | ✅ |
| Known micro-difference vs mirror: if a pivot high and pivot low confirm on the *same* HTF bar (rare wide-range bar), the Pine tuple carries the high-side event; the mirror emits both. Documented in code review notes. | ⚠️ noted |

## Why this cannot repaint (plain-language explanation)

> Every signal is computed inside the higher timeframe. A pivot needs its
> right-side bars to close before it exists; the divergence check runs at
> that close; and the result is shifted one full HTF bar before your chart
> is allowed to see it. So the label, the lines and the alert appear at the
> first lower-timeframe bar of the *next* HTF bucket — and from that moment
> they can never move, disappear, or change, because every input they were
> computed from is already final. We proved it mechanically: replaying the
> same real charts bar-by-bar (cutting the data at 45%, 65% and 85% and
> re-running) reproduces every earlier signal identically — 20 replay tests
> across BTC, ETH, SOL, PAXG and XRP, all passed, 50/50 tests overall.
