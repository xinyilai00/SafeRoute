# Data refresh 2026-12-21: **ACCEPTED**

## What changed
- risk grid
- signals
- segment rates
- profile ratios

## Data
- Crashes through **2026-12-04**: 234,568 geocoded, 9,636 grid squares.
- New since the last build (crashes dated after the previous grid's data cutoff (2026-10-09)): **1,703** crashes.

## Forward check (the previous grid on crashes it never saw)
- 996/1703 landed in the old grid's top 10% of squares = **58%** (95% interval 56%-61%; chance is 10%).

## Checks
- Similarity to previous grid: 0.9976 (need >= 0.95)
- Rolling backtest (train through 2024, 21,869 test crashes): top-10% capture **58.7%** (floor 50%, chance 10%)
- Route evaluation (200 cached trips, 33,943 held-out crashes): score/crash pair agreement **83%**
  - crash model: exposure; 'safer' = realized crashes per vehicle-mile
  - elderly: reroutes 34% of trips, +0.58 min, per-vehicle risk **-25.2%**
  - sensitive_passenger: reroutes 28% of trips, +0.50 min, per-vehicle risk **-24.6%**
  - teen: reroutes 25% of trips, +0.40 min, per-vehicle risk **-22.4%**
- Unit tests: 95 passed, 1 warning in 5.27s

_Pass/fail is decided by fixed numeric thresholds in `data/refresh.py`; see its docstring._
