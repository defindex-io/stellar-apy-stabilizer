# Backtest

**Source:** `src/backtest/`

## Purpose

`regime-threshold.ts` scores candidate divergence thresholds for a dual-signal fee gate: it compares a short APY window against a long one over a price-per-share CSV and measures how often a large divergence predicted the long window's later move. No network, database or on-chain writes.

## Gotchas & invariants

- **The gate it tunes is not implemented.** Nothing in `src/stabilizer/` uses a divergence or regime threshold; the live controller uses only `CONTROLLER_APY_WINDOW_DAYS`. Its output is exploratory, not a description of shipped behavior.
- **All tuning is compile-time** (`LONG_DAYS`, `SHORT_DAYS`, `LOOKAHEAD_DAYS`, `THRESHOLDS`, `MIN_LONG_APY_ABS`, `NO_CHANGE_EPSILON`). A new scenario means editing the file.
- **The default CSV path is relative to the working directory** (`./pps-historical.csv`), not the script. Run from the repo root or pass a path as the first argument.
- **Required CSV columns are `ledger`, `timestamp`, `pps`,** matched by header name. Rows with non-finite `pps` or `ledger` are skipped.
- **The last `LOOKAHEAD_DAYS` of data never score:** `scoreThreshold` breaks once the lookahead runs past the series end.
- **Points with `|longApy| < MIN_LONG_APY_ABS` are dropped** because a tiny denominator makes the divergence ratio meaningless. A lookback shorter than half the target window returns no row.
- **Annualization uses 365.2425 days** (`GREGORIAN_YEAR_DAYS`), matching `calculateLiveGrossApy` in the stabilizer. Keep them in sync.
- **`pps-historical.csv` is committed data,** with no record of which vault it came from. Don't regenerate it casually or assume it matches a particular vault.

## Testing

No automated tests. Run `pnpm backtest:regime` and read the table; the baseline-accuracy column should stay stable across changes to the window math, and `lift` is accuracy minus baseline.
