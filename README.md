# SPY 3-Minute Strategy

Pine Script v6 strategy + indicator for trading SPY on the 3-minute chart.

## Files

- `SPY_3min_Strategy.pine` — Full strategy with backtest engine, position
  management, ATR stops/targets, partial TP, trailing stop, and EOD flatten.
- `SPY_3min_Signals_Indicator.pine` — Signals-only indicator version (no
  positions, just BUY/SELL labels and alerts).

## How it works

An entry fires when **four conditions agree**:

1. **Trend** — EMA ribbon stacked (9 > 21 > 50 for longs, reversed for shorts).
2. **Intraday bias** — Price on the correct side of session VWAP.
3. **Momentum** — RSI(14) in a "with-trend, not extended" zone
   (longs: 50–70, shorts: 30–50).
4. **Volatility regime (VIX)** — VIX trend agrees with SPY direction, and
   VIX is within an acceptable range:
   - Longs require `EMA5(VIX) < EMA20(VIX)` (VIX falling → risk-on).
   - Shorts require `EMA5(VIX) > EMA20(VIX)` (VIX rising → risk-off).
   - Optional range filter blocks trades when VIX < 11 (dead market) or
     VIX > 35 (too chaotic).
   - Optional spike filter blocks entries when VIX moved more than N% on
     the last bar (avoids entering right on a fear flash).

Signal trigger: fast EMA crosses the mid EMA in the direction of the trend
during regular US trading hours.

## Risk management

- Initial stop: `entry ± ATR(14) × 1.5`
- TP1 (50% of position): `entry ± ATR × 1.5` → stop moves to breakeven.
- TP2 (remaining 50%): `entry ± ATR × 2.5`, optionally trails by ATR × 2.0.
- Flatten window: `15:55–16:00 ET` (no overnight exposure).

## Backtesting in TradingView

1. Open SPY on the 3-minute chart.
2. Open Pine Editor → paste `SPY_3min_Strategy.pine` → **Add to chart**.
3. Open the **Strategy Tester** panel for Net P/L, win rate, drawdown, etc.
4. The on-chart table also shows a quick summary.
5. Tune inputs (EMA lengths, ATR multiples, RSI bands) under the gear icon.

## Tuning tips

- If entries are too rare, widen the RSI bands (e.g. longs 45–75).
- If too many chops, raise the slow EMA length (50 → 100) or require a larger
  gap between fast and mid EMAs.
- If stops are too tight on volatile days, raise `atrStopMult`.
- Commission default is $1/order; adjust to your broker.
- If VIX confirmation kills too many trades, loosen it by disabling the
  range filter or lowering the spike-% threshold to 0 (disabled).
- If `CBOE:VIX` isn't available on your TradingView plan, try `TVC:VIX`.

## Alerts

Both files expose `alertcondition` for BUY and SELL — set them in
TradingView's "Add Alert" dialog and route to webhook / email / mobile.
