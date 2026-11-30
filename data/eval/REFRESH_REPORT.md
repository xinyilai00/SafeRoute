# Data refresh 2026-11-30: **ACCEPTED**

## What changed
- risk grid
- signals
- segment rates
- profile ratios

## Data
- Crashes through **2026-11-13**: 233,909 geocoded, 9,627 grid squares.
- New since the last build (crashes dated after the previous grid's data cutoff (2026-10-09)): **1,079** crashes.

## Forward check (the previous grid on crashes it never saw)
- 616/1079 landed in the old grid's top 10% of squares = **57%** (95% interval 54%-60%; chance is 10%).

## Checks
- Similarity to previous grid: 0.9983 (need >= 0.95)
- Rolling backtest (train through 2024, 21,177 test crashes): top-10% capture **58.7%** (floor 50%, chance 10%)
- Route evaluation (200 cached trips, 33,246 held-out crashes): score/crash pair agreement **83%**
  - crash model: exposure; 'safer' = realized crashes per vehicle-mile
  - elderly: reroutes 33% of trips, +0.58 min, per-vehicle risk **-25.0%**
  - sensitive_passenger: reroutes 29% of trips, +0.52 min, per-vehicle risk **-24.4%**
  - teen: reroutes 26% of trips, +0.41 min, per-vehicle risk **-22.2%**
- Unit tests: 95 passed, 1 warning in 4.60s

_Pass/fail is decided by fixed numeric thresholds in `data/refresh.py`; see its docstring._
