---
title: Training model
weight: 3
---

Each method below has a card in the app with its evidence level and verified sources: see [Methods & research](../methods/).

The numbers behind every view. All of it is plain, tested code, with no black box.

## Training load

- **Per activity**: Strava's **Relative Effort** (heart-rate based) when present; otherwise **Garmin's training load ÷ a calibration factor** (learned from activities that have both, ≈ 2.9) so both sources share one scale; otherwise *moving time × a sport factor*. Motorised activities (implausible speed) and recording errors (> 16 h moving) are excluded.
- **Fitness (CTL)**: 42-day exponentially weighted average of daily load. **Fatigue (ATL)**: 7-day average. **Form (TSB)** = fitness − fatigue.
- **Planned sessions** get load on the same scale: for runs, the minutes of each step × a zone factor (easy 0.75, jog 0.6, marathon 1.3, threshold 1.7, interval 2.2, repetition 2.4, all-out test 2.0); for rides, commutes and gym, minutes × their own factor. Factors are **calibrated on your history** (median Relative Effort per minute).
- **ACWR** (acute:chronic workload ratio): average daily load over 7 days ÷ over 28 days, across running, cycling and gym. Past days use actual load, future days the plan.

## Fitness and paces (VDOT)

Kinethos uses **Jack Daniels' VDOT model**:

- oxygen cost of running at *v* m/min: −4.60 + 0.182258·v + 0.000104·v²
- fraction of VO₂max sustainable for *t* minutes: 0.8 + 0.1894393·e^(−0.012778·t) + 0.2989558·e^(−0.1932605·t)
- VDOT of a performance = cost ÷ fraction.

Training paces: **E** at 60–68 % of VDOT, **T** 89 %, **I** 97.5 %, **M** = predicted marathon pace, **R** = predicted mile pace. For example a 19:08 5K (VDOT ≈ 52.4) gives E 5:02–5:34 · M 4:20 · T 4:03 · I 3:46 · R 3:28 per km, and a predicted 3:03 marathon.

## Shape from your training

Ideas from [RUNALYZE](https://runalyze.com) (its open-source code) and published research, all computed on your machine:

- **Effective VDOT per run**: the share of VO₂max a run's average heart rate implies, %VO₂max = e^((HR/HRmax − 1.00466)/0.68725), turns the run's pace into the pace at 100 % VO₂max, then into a VDOT. It is **calibrated** on your race results and 30′ tests: × actual VDOT ÷ HR-based VDOT, median of the 3 most recent, between 0.75 and 1.15. Your **shape** is the duration-weighted average of the last 30 days.
- **Marathon shape** (Runalyze):
  - A marathon at VDOT *V* needs about *V*^1.135 km a week and long runs of 12·ln(*V*/4) km.
  - Shape = ⅔ weekly volume (over the current marathon block, at least 8 weeks) + ⅓ long runs over 13 km in the last 70 days, recent ones weighted more. 100 % = ready.
- **Predictions**:
  - **Tanda (2011)**: marathon pace (s/km) = 17.1 + 140·e^(−0.0053·K) + 0.55·P, from weekly km *K* and average pace *P* over 8 weeks. Fitted on 2:47–3:36 marathons; outside that range the app adds a caution note.
  - **VDOT alone** (speed).
  - **VDOT × a marathon-shape factor** (endurance): a race of *d* km needs about *d*^1.23 % shape.
- **Cycling**: credited in weekly volume only, at 3 km per running km (2:1 above 30 km/h; commutes 6:1), shown next to the running-only figures. Research (Tanaka 1994 and substitution studies) finds aerobic gains transfer between cycling and running, but running economy and leg durability don't, so long runs stay running-only.

## Training profile

From the per-second activity files:

- **best efforts** over 1–21 km and 3′–60′;
- **aerobic decoupling** (Friel's Pa:HR): the drop in speed ÷ HR between the first and second half of steady runs of 60′+, after a 10′ warm-up;
- **pace fade** in the last third of runs over 20 km.

Speed (best 1–5 km VDOT), threshold (best 30–60′ VDOT), holding the pace (drift ≤ 5 %, fade ≥ −3 %) and endurance (marathon shape) are each compared with your goal. The weakest is the limiter.

## Recovery signals

- **Resting HR and Body Battery**: usual range = mean ± 1.5 SD of the previous 30 days.
- **HRV**: Garmin's balanced range, compared with the 7-day average, as Garmin rates it.
- **Sleep**: the 7–9 h rule of thumb.

## Blocks and weeks

- A block's weekly km ramp **linearly** from start to peak; a **cutback week** (every N weeks, never the last) is a share of the previous week.
- Each block type has a **weekly pattern** of day shares (summing to 1). Quality sessions cap their reps so the main set fits the day after a 2 km warm-up and cool-down; **easy days absorb the difference** so the week matches the block's km.
- **Fitness tests** are due 4–6 weeks after the last test or race, in a cutback week when possible, never in recovery, taper or around races.
