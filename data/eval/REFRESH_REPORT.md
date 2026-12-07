# Data refresh 2026-12-07: **ACCEPTED**

## What changed
- risk grid
- signals
- segment rates
- profile ratios

## Data
- Crashes through **2026-11-20**: 234,108 geocoded, 9,633 grid squares.
- New since the last build (crashes dated after the previous grid's data cutoff (2026-10-09)): **1,304** crashes.

## Forward check (the previous grid on crashes it never saw)
- 760/1304 landed in the old grid's top 10% of squares = **58%** (95% interval 56%-61%; chance is 10%).

## Checks
- Similarity to previous grid: 0.9981 (need >= 0.95)
- Rolling backtest (train through 2024, 21,407 test crashes): top-10% capture **58.8%** (floor 50%, chance 10%)
- Route evaluation (200 cached trips, 33,472 held-out crashes): score/crash pair agreement **83%**
  - crash model: exposure; 'safer' = realized crashes per vehicle-mile
  - elderly: reroutes 33% of trips, +0.58 min, per-vehicle risk **-25.0%**
  - sensitive_passenger: reroutes 28% of trips, +0.51 min, per-vehicle risk **-24.5%**
  - teen: reroutes 25% of trips, +0.40 min, per-vehicle risk **-22.3%**
- Unit tests: 95 passed, 1 warning in 4.59s

_Pass/fail is decided by fixed numeric thresholds in `data/refresh.py`; see its docstring._
