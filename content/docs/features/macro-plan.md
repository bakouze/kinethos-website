---
title: Macro plan
weight: 2
---

The multi-year view, in the order you plan: **1 · races and goals**, **2 · the years to them** on one timeline, **3 · the blocks and their checks**.

![Macro plan: a marathon plan's phases on the timeline, the checks, and the threshold block in the editor (demo athlete)](/images/macro-plan.jpg)

## Races and goals

- **Races**: date, sport, distance, priority A/B/C, "date TBC", and the result once raced.
- **Goals**: a time at a race (*sub-3:00 at Valencia 2027*), a long-term target at a distance you pick (*sub-2:50 marathon by 2029*, *sub-39 10K by June*), or a consistency goal (*≥ 40 km/week running outside recovery and taper*). The form shows what the target means (its VDOT and marathon equivalent) and refuses a time that doesn't fit its distance, such as a 10K time saved as a marathon.

## Timeline

- **Zoom** to 1, 3 or 5 years (starting three months back, so recent training stays in view).
- **Lanes**: one for running, one for cycling. Blocks can't overlap within a lane but can across lanes (e.g. a cycling block during running maintenance).
- **Races** as diamonds (filled = A race, outlined = B/C, faded = date to be confirmed).
- **Actual** weekly km from your synced activities under each lane, and the always-on **commute** baseline in the cycling lane.
- **Drag** a block to move it, drag its edges to resize; everything snaps to Monday-based weeks. **Click** a block to edit it, **double-click** a week to open it, **click an empty spot** to add a block there.

## Blocks

Each block has a type (recovery, aerobic base, aerobic volume, maintenance, speed / VO2max, threshold, return to run, marathon build, taper, off-season; cycling block, cycling maintenance), an optional target distance (see the [plan library](../plan-library/)), a length and an **absolute weekly volume**: a ramp from *start km* to *peak km*, with an optional **cutback week** every 3rd, 4th or 5th week. Any single week can be overridden. Edits preview live on the timeline and in the checks before you save.

- **Weeks follow the volume.** Runs per week come from the week's km (about one run per 10 km), with enough runs that no easy run passes 75 minutes, and a rest day kept. You can also set runs per week on any block. The block type keeps its quality sessions.
- **From the library.** The editor shows the type's purpose and its library defaults (length, ramp, cutbacks), with the km starting where the previous block ends. *Use these* applies them, and a **typical week** previews the sessions before you save.
- **Replace from library.** Rebuild a block over the same weeks as another type, with the template's ramp and cutbacks and km that join the blocks around it, in one undo step.

## Sharing plans

For a coach and the athletes they help, without accounts or a server: plans and progress travel as `.kinethos` files you send however you like (email, messaging). **Share** in the macro plan has three tabs.

- **Send a plan.** Build one for an athlete from the [plan library](../plan-library/) (their race, distance, target time, current km per week, plan length and peak), or pick a range of weeks from your own plan. Kinethos saves it as a file; your own plan doesn't change.
- **Send my progress.** For your coach: the last 4 to 26 weeks, each with the running km planned and done, the number of runs, the longest run and the time spent easy, moderate and hard (from your own heart-rate zones), plus your 30′ tests, races and goals, current fitness and your plan ahead. **Summaries only:** no activity names, routes, heart-rate recordings or daily health data.
- **Open a file.** A plan file is previewed against your plan before anything changes: what it adds, what it removes and which blocks it shortens. A *Hand-over* list flags the transitions, such as no recovery after the race, a gap or a big step in volume into what you had planned next. **Accept** replaces only the weeks and the sport the plan covers: what comes before and after stays, and *Undo* brings your previous plan back. A progress file opens read-only: planned vs done, a weekly table with the intensity of each week, tests, races and the plan ahead.

## Checks

The **Checks** panel lists every finding with severity, reason and suggestion; block findings (a volume that doesn't fit the type, a steep step inside a block, a long build without cutbacks) come with a one-click fix; see [Checks](../../checks/) for all rules and thresholds.
