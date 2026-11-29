---
title: Garmin workouts
weight: 8
---

{{< callout type="info" >}}
**In progress.** The workout files are done and tested; copying them to the watch is the next step.
{{< /callout >}}

Each planned run is encoded as a **Garmin FIT workout file** with the official Garmin FIT SDK:

- Warm-up, work, recovery and cool-down steps, by distance or time.
- **Repeat blocks** (e.g. 6 × [1 km + 400 m jog]).
- **Pace-range targets** from your current fitness; the all-out test step has no target.
- Names your watch can display, like *Tue 7 Sep - Intervals 6x1 km @ I*.

A *Send to watch* button in the week view will copy a whole week to the watch's `GARMIN/NewFiles` folder over USB. Workouts then appear under **Training → Workouts**.

Why not through the Garmin Connect app? Garmin Connect imports activities and courses, but **not workout files**, and calendar sync needs Garmin's partner API, which would break Kinethos's offline design.
