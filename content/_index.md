---
title: Kinethos
layout: hextra-home
description: "Plan your next five years of training, not just your next race. An offline macro training planner for runners who ride."
---

{{< hextra/hero-badge link="docs/roadmap/" >}}
  Proof of concept · running + cycling · offline
{{< /hextra/hero-badge >}}

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-headline >}}
  Plan your next five years of training,&nbsp;<br class="hx:sm:block hx:hidden" />not just your next race
{{< /hextra/hero-headline >}}
</div>

<div class="hx:mb-12">
{{< hextra/hero-subtitle >}}
  Kinethos turns your Strava history and long-term goals into a visual multi-year plan&nbsp;<br class="hx:sm:block hx:hidden" />you can drag, drop and check, from five years down to next Tuesday's intervals.
{{< /hextra/hero-subtitle >}}
</div>

<div class="hx:mb-6">
{{< hextra/hero-button text="Read the PR/FAQ" link="prfaq/" >}}
{{< hextra/hero-button text="Documentation" link="docs/" >}}
</div>

<div class="hx:mt-6"></div>

{{< hextra/feature-grid >}}
  {{< hextra/feature-card
    title="Where I stand"
    subtitle="Import your Strava history and see fitness, fatigue and form across all sports, weekly volume, and your predicted marathon against your goal."
  >}}
  {{< hextra/feature-card
    title="A multi-year timeline"
    subtitle="Lay out races, goals and training blocks (base, build, taper, recovery, cycling) on one timeline and drag them into place, week by week."
  >}}
  {{< hextra/feature-card
    title="Checks that explain themselves"
    subtitle="Missing taper, no recovery after a marathon, a +20% jump, a long run the day after intervals: every warning says why and how to fix it."
  >}}
  {{< hextra/feature-card
    title="Structured workouts"
    subtitle="Each week becomes real sessions (intervals, threshold, marathon pace, long runs) with paces from your current fitness, ready for your Garmin."
  >}}
  {{< hextra/feature-card
    title="Fitness you can measure"
    subtitle="30-minute tests and race results update your VDOT, paces and marathon prediction, so you always know how far you are from the goal."
  >}}
  {{< hextra/feature-card
    title="Private by design"
    subtitle="A desktop app for Linux and macOS. No account, no cloud, no tracking: your training data stays on your machine."
  >}}
{{< /hextra/feature-grid >}}

<div class="hx:mt-16"></div>

## Why Kinethos

Following a 12–20 week marathon plan is the easy part. Knowing **what to do between plans** is not: how long to recover, when to start the next build, how a season of cycling or a block of speed work fits in, and whether it all adds up to the goal two years from now. Elite athletes plan this in huge spreadsheets; most amateurs improvise it.

Kinethos is the layer above the training plan: the **plan of plans**. It starts from your real data, keeps the whole picture on one screen, and checks every change with rules you can read.

![The macro plan: races, running and cycling lanes, training blocks and checks](images/macro-plan.jpg)

## From five years to next Tuesday

| Zoom | What you see | What Kinethos checks |
|---|---|---|
| **Years** | Races, goals and blocks on a 1, 3 or 5-year timeline | Tapers, recovery after races, unplanned gaps, volume jumps, whether your peak volume fits the goal |
| **Season** | Planned vs actual weekly running, cycling and load for 3–6 months | Ramps above +15 %, load spikes (acute vs chronic load) |
| **Week** | Structured sessions day by day, with paces | Back-to-back hard days, no rest day, gym or long rides before key runs |

![A week with a moved long run: the check explains the problem and offers a one-click fix](images/week-check.jpg)

## Status

Kinethos is a **personal proof of concept**, built in public by [Guillaume Boulanger](https://slowfwd.fr/about/) to plan his own road to a sub-3:00 marathon. It runs on Linux and macOS and isn't distributed yet. Follow the [roadmap](docs/roadmap/), read the [PR/FAQ](prfaq/), or see [how it's built](docs/architecture/).

Questions, or interested in trying it? **[hello@kinethos-ai.com](mailto:hello@kinethos-ai.com)**
