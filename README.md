# MTF Divergence Indicators — Non-Repainting MACD & Stochastic Divergence for TradingView

A Pine Script v6 divergence indicator suite that watches **up to 8 higher timeframes at once** and draws every confirmed divergence on your chart — with swing-to-swing lines, labels, alerts, and ready-to-trade stop-loss / take-profit levels. Built around one design rule: **a signal is only ever drawn after every bar it depends on has closed, so it can never repaint.**

If you have ever watched a perfect divergence signal quietly disappear on the live bar, this project exists because of that problem — and it ships with the test evidence to prove it doesn't have it.

## What's in the repo

| File | What it is |
|---|---|
| `MTF-MACD-Divergence.pine` | Overlay: multi-timeframe MACD divergence on your price chart |
| `MTF-MACD-Divergence-Oscillator.pine` | Companion pane script: the identical engine drawing divergence lines on the MACD itself |
| `MTF-Stochastics-Divergence.pine` | Overlay: multi-timeframe Stochastic divergence on your price chart |
| `MTF-Stochastics-Divergence-Oscillator.pine` | Companion pane script: divergence lines on the Stochastic (%K / %D) |
| `VERIFICATION.md` | The full verification report — method, all 50 tests, results |

A single overlay script cannot draw inside a separate oscillator pane, so each indicator ships as a pair. Load both, set the same timeframe, and the two views line up bar-for-bar.

## Features

- **8 timeframe slots** — each with its own timeframe dropdown (e.g. 3H, 4H, 12H, Daily) and an enable toggle; slots at or below the chart timeframe are skipped automatically
- **Regular + hidden divergence**, bullish and bearish — four signal types per oscillator
- **MACD divergence** measured on the MACD line, sampled exactly at the pivot bar
- **Stochastic divergence** measured on the smoothed %K, with %K / %D lengths and smoothing as inputs
- **Non-repainting by construction** — detection runs inside the higher-timeframe context; a pivot is used only after its right-side bars close; the confirmed event is shifted one full HTF bar before the chart can see it (see below)
- **Swing-to-swing lines** on price, and matching lines on the oscillator via the companion scripts
- **Labels on confirmation** — "Bull Div", "Bear Div", "Hidden Bull", "Hidden Bear"
- **Built-in alerts** — one `alertcondition` per divergence type, firing on the confirmation bar only
- **Stop-loss / take-profit levels on every signal** — SL beyond the swing plus a 0.25×ATR buffer, TP1 at 1.5R, TP2 at 2.5R (all adjustable)
- **Every rule is an input** — pivot left/right bars, min/max bars between pivots, oscillator lengths and source — dial in your own divergence rules without touching the code
- Clean, fully commented code; drawing objects are cleaned up FIFO before Pine's 500-object limit

## Why this cannot repaint

Most divergence indicators repaint for a simple reason: a pivot high/low only becomes a pivot after the bars to its right exist, but the script draws the signal back at the pivot bar — and multi-timeframe versions often read the still-forming higher-timeframe bar, whose values change until it closes.

This engine avoids both traps:

1. **All detection runs inside the higher timeframe** (`request.security`). A pivot is only used after its right-side bars have closed on that timeframe — exactly like `ta.pivothigh` / `ta.pivotlow` on a native HTF chart.
2. **The event produced on HTF bar K is shifted by one HTF bar** (component-wise `[1]`) and fetched with `lookahead = barmerge.lookahead_on`. The net effect: chart bars of HTF bucket K+1 — and only those — can see the event that confirmed at the close of HTF bar K. No chart bar ever sees data from an HTF bar that has not fully closed. No future data, no lookahead bias.
3. **Drawings are created once**, on the first chart bar that sees a new confirmation timestamp, and are never moved or deleted afterwards (except FIFO cleanup near the object limit).

## Verification — 50/50 tests passed

"Non-repainting" is a claim anyone can type. This project verified it mechanically:

- The Pine logic was re-implemented line-for-line as a reference engine and run against **real market data** (BTC, ETH, SOL, gold proxy PAXG, XRP — 1m to 4H combinations, 1,500–2,000 bars per series).
- **Bar-replay (truncate-and-compare) tests:** the data was cut at 45%, 65% and 85%, the engine re-run on the truncated series, and every signal confirmed before the cut had to reappear identically — same bar, same type, same prices. **20 replay tests, 466 signal checks, 0 changed.**
- **Planted-pattern tests:** synthetic series with known regular and hidden divergences — the engine found exactly the planted events, no more, no fewer (10/10).
- **No-divergence controls:** agreeing price/oscillator trends produced zero signals (6/6).
- **Robustness:** flat series, NaN injection, a 100× spike bar, time gaps, whipsaw — no crashes, no invalid output (8/8).
- **SL/TP sanity:** 110 real-data signals checked — stop always beyond the swing on the correct side, targets exactly 1.5R / 2.5R (6/6 suites, 0 violations).

Full method, data sources and the complete test table: **[VERIFICATION.md](VERIFICATION.md)**.

## Install & usage

1. Open any chart on [TradingView](https://www.tradingview.com) and open the **Pine Editor** (bottom panel).
2. Paste the contents of `MTF-MACD-Divergence.pine` and click **Add to chart**.
3. (Optional, recommended) Do the same with `MTF-MACD-Divergence-Oscillator.pine` in a new pane to see the divergence lines on the MACD itself.
4. Repeat with the two Stochastics files if you want both oscillators.
5. Open the indicator settings to choose your higher timeframes, pivot sensitivity, and SL/TP parameters.

Works on any symbol and any chart timeframe lower than the timeframes you enable.

## Inputs at a glance

- **Oscillator** — MACD fast/slow/signal lengths and source · Stochastic %K/%D lengths and smoothing
- **Divergence rules** — pivot left/right bars, minimum and maximum bars between pivots
- **Risk levels** — ATR length, SL buffer (× ATR beyond the swing), TP1 / TP2 R-multiples, level line length
- **Timeframes** — 8 slots, each a dropdown + enable toggle

## License

MIT — see [LICENSE](LICENSE). Free to use, modify and share; attribution appreciated.

## Author

**Kamal Mosadegh** — Pine Script developer specialising in multi-timeframe tooling and non-repainting indicator design.

- Portfolio: https://kamalmosadegh.github.io
- LinkedIn: https://www.linkedin.com/in/kamalmosadegh/
- GitHub: https://github.com/kamalmosadegh
- Contact: kamalmosadegh6977@gmail.com

---

*Keywords: Pine Script divergence indicator · multi-timeframe MACD divergence · stochastic divergence TradingView · non-repainting indicator · hidden divergence · MTF indicator · TradingView Pine Script v6*
