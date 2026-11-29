---
title: Training model
weight: 3
---

The numbers behind every view. All of it is plain, tested code, with no black box.

## Training load

- **Per activity**: Strava's **Relative Effort** (heart-rate based) when present, otherwise *moving time × a sport factor*. Motorised activities (e.g. a jet-ski outing logged as rowing) are detected by implausible speed and excluded.
- **Fitness (CTL)**: 42-day exponentially weighted average of daily load. **Fatigue (ATL)**: 7-day average. **Form (TSB)** = fitness − fatigue.
- **Planned sessions** get load on the same scale: for runs, the minutes of each step × a zone factor (easy 0.75, jog 0.6, marathon 1.3, threshold 1.7, interval 2.2, repetition 2.4, all-out test 2.0); for rides, commutes and gym, minutes × their own factor. Factors are **calibrated on your history** (median Relative Effort per minute).
- **ACWR** (acute:chronic workload ratio): average daily load over 7 days ÷ over 28 days, across running, cycling and gym. Past days use actual load, future days the plan.

## Fitness and paces (VDOT)

Kinethos uses **Jack Daniels' VDOT model**:

- oxygen cost of running at *v* m/min: −4.60 + 0.182258·v + 0.000104·v²
- fraction of VO₂max sustainable for *t* minutes: 0.8 + 0.1894393·e^(−0.012778·t) + 0.2989558·e^(−0.1932605·t)
- VDOT of a performance = cost ÷ fraction.

Training paces: **E** at 60–68 % of VDOT, **T** 89 %, **I** 97.5 %, **M** = predicted marathon pace, **R** = predicted mile pace. For example a 19:08 5K (VDOT ≈ 52.4) gives E 5:02–5:34 · M 4:20 · T 4:03 · I 3:46 · R 3:28 per km, and a predicted 3:03 marathon.

## Blocks and weeks

- A block's weekly km ramp **linearly** from start to peak; a **cutback week** (every N weeks, never the last) is a share of the previous week.
- Each block type has a **weekly pattern** of day shares (summing to 1). Quality sessions cap their reps so the main set fits the day after a 2 km warm-up and cool-down; **easy days absorb the difference** so the week matches the block's km.
- **Fitness tests** are due 4–6 weeks after the last test or race, in a cutback week when possible, never in recovery, taper or around races.
