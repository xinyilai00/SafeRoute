# Router evaluation (200 trips x 3 profiles = 600 cases)

Crash model: exposure (per-vehicle rates from TxDOT traffic counts).

Models built only from crashes through 2023; "safer" is judged on crashes from 2024 on that neither model saw: realized crashes per vehicle-mile along the route (the primary measure for the exposure model) and crashes counted within 30 m of the route (which also rewards avoiding busy roads). Seed 42.

### teen  (200 trips)
- Safest differs from fastest on **50 trips (25%)**; the other 150 get the fastest route.
- Time added, all trips: mean **+0.40 min** (95% CI +0.28 to +0.53), i.e. +2.5% of total fastest time. On the 50 changed trips: mean +1.6 min, median +1.4 min.
- **Held-out crashes along the route** (2024+, severity-weighted): fastest 945.9 -> safest 940.4  (mean change **-5.51**, 95% CI -21.83 to +12.41; -0.6% overall).
  - On changed trips the safest had fewer held-out crashes on **34** and more on **16** (sign test p = 0.015).
  - Serious/fatal held-out crashes: 25.07 -> 24.64 per trip (-1.7%).
- **Realized per-vehicle risk** (held-out crashes per vehicle-mile along the route, TxDOT traffic counts): -22.3% overall (mean change -502.4, 95% CI -811.8 to -263.0); on changed trips safer on **43**, worse on **7** (sign test p = 0.000).
- Model risk score (circular, reference only): -14.1%.
- Baseline, a typical other route within the cap (133 trips with alternatives): -8.0% held-out crashes and +1.7 min vs the fastest. Our pick: -0.9% and +0.6 min on the same trips.
- Baseline, minimize model risk ignoring time: 54 changed trips, +0.44 min and -0.7% held-out crashes (ours: +0.40 min, -0.6%).

### elderly  (200 trips)
- Safest differs from fastest on **66 trips (33%)**; the other 134 get the fastest route.
- Time added, all trips: mean **+0.58 min** (95% CI +0.43 to +0.75), i.e. +3.6% of total fastest time. On the 66 changed trips: mean +1.8 min, median +1.5 min.
- **Held-out crashes along the route** (2024+, severity-weighted): fastest 945.9 -> safest 940.4  (mean change **-5.44**, 95% CI -23.52 to +15.02; -0.6% overall).
  - On changed trips the safest had fewer held-out crashes on **46** and more on **20** (sign test p = 0.002).
  - Serious/fatal held-out crashes: 25.07 -> 24.70 per trip (-1.5%).
- **Realized per-vehicle risk** (held-out crashes per vehicle-mile along the route, TxDOT traffic counts): -25.0% overall (mean change -564.2, 95% CI -910.6 to -307.2); on changed trips safer on **53**, worse on **13** (sign test p = 0.000).
- Model risk score (circular, reference only): -15.5%.
- Baseline, a typical other route within the cap (155 trips with alternatives): -9.6% held-out crashes and +2.4 min vs the fastest. Our pick: -0.7% and +0.7 min on the same trips.
- Baseline, minimize model risk ignoring time: 68 changed trips, +0.66 min and -0.3% held-out crashes (ours: +0.58 min, -0.6%).

### sensitive_passenger  (200 trips)
- Safest differs from fastest on **57 trips (28%)**; the other 143 get the fastest route.
- Time added, all trips: mean **+0.51 min** (95% CI +0.37 to +0.67), i.e. +3.2% of total fastest time. On the 57 changed trips: mean +1.8 min, median +1.6 min.
- **Held-out crashes along the route** (2024+, severity-weighted): fastest 945.9 -> safest 949.5  (mean change **+3.59**, 95% CI -15.21 to +24.30; +0.4% overall).
  - On changed trips the safest had fewer held-out crashes on **38** and more on **19** (sign test p = 0.016).
  - Serious/fatal held-out crashes: 25.07 -> 25.02 per trip (-0.2%).
- **Realized per-vehicle risk** (held-out crashes per vehicle-mile along the route, TxDOT traffic counts): -24.5% overall (mean change -552.6, 95% CI -870.3 to -290.2); on changed trips safer on **49**, worse on **8** (sign test p = 0.000).
- Model risk score (circular, reference only): -13.6%.
- Baseline, a typical other route within the cap (144 trips with alternatives): -8.2% held-out crashes and +2.0 min vs the fastest. Our pick: +0.5% and +0.7 min on the same trips.
- Baseline, minimize model risk ignoring time: 59 changed trips, +0.53 min and +0.3% held-out crashes (ours: +0.51 min, +0.4%).

### Does the route-level model score predict later crashes? (independent check)
- Within a trip, rank correlation between a candidate's model score and its held-out crashes: mean **-0.27** (95% CI -0.36 to -0.17, 150 trips with 3+ routes).
- Same check against realized per-vehicle risk: the lower model score also had the lower per-vehicle risk in **1029/1234 = 83%** of pairs (1 ties ignored).
- For pairs of candidate routes for the same trip, the lower model score also had fewer held-out crashes in **477/1233 = 39%** of pairs (2 tied pairs ignored; 50% would be chance).

### Crashes per km (is the safest route just longer or shorter?)
- Held-out crashes per km along the route: fastest 67.16 -> safest 66.81 (route length 14.1 -> 14.1 km on average).

### By trip length (all profiles pooled)
- short: 210 cases, changed 27%, time +0.36 min, held-out crashes -1.6%
- medium: 240 cases, changed 30%, time +0.53 min, held-out crashes -0.7%
- long: 150 cases, changed 29%, time +0.65 min, held-out crashes +0.6%

Live TomTom times were available for 98% of trips (the rest use GraphHopper free-flow times). Held-out crashes: 33,472 (2024 to latest).
