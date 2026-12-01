---
title: Decision log
weight: 6
---

Every product, data and design decision taken while building the proof of concept, with the reasoning behind it, so it can be reviewed and revisited. IDs match the project's internal log; superseded decisions say what replaced them.

{{< callout type="info" >}}
Most decisions were made in late November 2026, while building the proof of concept with Claude (Anthropic's AI assistant) as a pair-programmer. Status: ✅ implemented · ⏳ next · 🔁 superseded.
{{< /callout >}}

## Product & scope

| ID | Decision | Why |
|---|---|---|
| D01 ✅ | Build it for one athlete first (the author) | Real data and real goals make every feature testable; the PR/FAQ still describes the broader audience |
| D02 ✅ | Plan **running + cycling** only; other activities count toward load but aren't planned | Keep the PoC small; `sport` stays generic so triathlon and Hyrox can be added later |
| D03 ✅ | **Offline, private desktop app** for Linux and macOS | No account, no cloud, no tracking |
| D04 ✅ | Four weeks of ~10 h; when Week 3 doubled in scope, split it over Weeks 3–4 instead of delaying | Protect the timeline |
| D05 ✅ | Problem statement, PR/FAQ, plan and this log versioned with the code | Decisions stay reviewable |
| D06 ✅ | Reuse the original project repository (private) | The earlier prototype stays in history |

## Data & training load

| ID | Decision | Why |
|---|---|---|
| D07 ✅ | Strava's **bulk export** is the canonical source; a one-off snapshot bootstrapped the build | The export takes hours to arrive; both map to one activity format |
| D08 ✅ | Load = Strava **Relative Effort** (duration × sport factor as fallback); CTL 42 d, ATL 7 d, TSB = CTL − ATL | Relative Effort is already heart-rate based |
| D09 ✅ | Exclude activities faster than plausible for their sport | e.g. a jet-ski outing logged as rowing |
| D10 ✅ | Commute = recorded rides for actuals, an always-on ~135 km/week baseline (with exception weeks) in the plan | Real-life disruptions show up in the data, not as missing data |
| D11 ✅ | Heart-rate zones from the athlete's own max HR, not age formulas | Age formulas are often far off |

## Architecture & engineering

| ID | Decision | Why |
|---|---|---|
| D12 ✅ | Tauri 2 + React/TS + Rust + SQLite; all planning logic in pure, tested TypeScript; one shared JSON shape guarded by contract fixtures | Small native app, testable logic, TS and Rust can't drift |
| D13 ✅ | **Rules first**, AI later; every finding has severity, reason and fix | Deterministic, explainable, offline |
| D14 ✅ | Hand-written SVG charts on a validated colour palette | Full control, consistent in light and dark |
| D15 ✅ | Optimistic UI: update the screen, then save; reload on error | Snappy editing |

## Macro planning model

| ID | Decision | Why |
|---|---|---|
| D16 ✅ | Horizontal timeline, weeks snap to Mondays, 1/3/5-year zoom with 3 months of history and a 6-week margin | A race at the 1-year mark stays visible with its recovery |
| D17 ✅ | One lane per sport; no overlap within a lane | Running blocks follow each other; cycling can overlap running |
| D18 ✅ | **Absolute km/week**: ramp start → peak, cutback every N weeks, per-week overrides | Concrete and editable |
| D19 ✅ | Three goal types: race target, long-term target, consistency | The consistency goal targets the post-race slump |
| D20 ✅ | One plan for now; schema ready for scenarios | Keep the PoC simple |
| D21 ✅ | Seed an endurance-first draft season, **once** | Shorter-distance results predicted a much faster marathon than raced: endurance, not speed, was the limiter |
| D22 ✅ | Macro checks: taper, recovery, gaps, +15 % jumps, A races too close, goal fit, consistency | See [Checks](../checks/) |
| D23 ✅ | Five phase colours for block types; narrow blocks get a short label | Readable at a glance |
| D24 🔁 | Undo for blocks only | Replaced by D55 |
| D25 ✅ | Deleting a race deletes its race goals; confirmation inline, never a browser dialog | Consistency |
| D26 ✅ | The draft's only warning (+20 % into the volume block) fixed in the app by starting at 55 km | The Week 2 exit criterion |

## Weeks, workouts & fitness

| ID | Decision | Why |
|---|---|---|
| D27 ✅ | Sessions generated from a **weekly pattern** per block type (default 6 runs, long run Sunday) | Patterns scale with the block's km |
| D28 ✅ | Gym Tuesday + Thursday after the quality run | "Hard days hard, easy days easy" |
| D29 ✅ | **Fully structured workouts** from a progressive library | Real sessions, ready for a watch |
| D30 ✅ | Store only **per-week edits** on top of generated weeks | Untouched weeks follow plan changes |
| D31 ✅ | **All paces from current fitness** (VDOT), not from the goal | Training at goal pace before having the fitness is how injuries happen |
| D32 ✅ | **30-minute tests** every 4–6 weeks drive fitness and the goal gap | Measure, don't guess |
| D33 ✅ | Planned load on the Relative Effort scale, calibrated on history; ACWR across all sports | One load picture |
| D34 ✅ | Week checks: hard after hard (with one-click fix), long-run share, rest day, load before key runs, load spikes, edited volume | See [Checks](../checks/) |
| D35 ✅ | Race on race day, rest after; race km on top of the taper | Taper volume stays meaningful |
| D36 ✅ | Cycling block rides Wednesday 35 % / Saturday 65 % | Weekend long ride |
| D40 ✅ | Week edits stored as one JSON document per week; empty = follow the plan | Simple and atomic |
| D41 ✅ | Reject implausible test results | Catch typos |
| D42 ✅ | Ignored findings stored by a stable id | They come back if the situation changes |
| D43 ✅ | Session titles follow their steps until renamed | Found in testing: 6→4 reps kept "6×1 km" |
| D44 ✅ | Generated weeks add up to the block's km; races don't count as ramps | Found in testing: warm-up minimums hid a real jump |
| D45 ✅ | Fitness gap measured against the next marathon goal | The goal that matters now |
| D46 ✅ | Season view: planned columns vs actual dots, ramps flagged | One measure per chart |
| D47 ✅ | Fitness trend: faster at the top, goal as a reference line | The first version from 0:00 was unreadable |

## Export, polish & packaging

| ID | Decision | Why |
|---|---|---|
| D48 ⏳ | Garmin: FIT workout files over USB, pace-range targets | Garmin Connect doesn't import workout files; calendar sync would need a partner API and break offline |
| D49 ⏳ | *Send to watch* exports a whole week | One action per week |
| D50 ✅ | Race results count as fitness points; the most recent point wins | A race is the best fitness test |
| D51 ✅ | AppImage + Arch package built locally; macOS `.dmg` built in CI, ad-hoc signed | Tauri can't cross-compile macOS; unsigned apps show as "damaged" on Apple Silicon |
| D52 ✅ | Full Strava export importer moved after the PoC | Keep the snapshot until the export is needed |
| D53 ⏳ | Plan the real season in a guided session after the marathon | Use the race result |
| D54 ✅ | Encode workouts with Garmin's official FIT SDK, pinned; round-trip tests | Files the watch accepts |
| D55 ✅ | App-wide undo for every change (Ctrl+Z) | Replaces D24 |
| D56 ✅ | Load spikes ignore the days after a race | The marathon itself flagged two weeks |
| D57 ✅ | Dates as dd/mm/yyyy everywhere; ≤ 2 clicks between views | Locale-independent; faster navigation |

## Roadmap after the proof of concept

| ID | Decision | Why |
|---|---|---|
| D58 ✅ | Phases: plan library → Garmin sync → readiness & limiters → AI assistant → web app | Each builds on the previous one |
| D59 ✅ | The desktop app stays offline when a web version exists; one UI over two backends | Keep the private mode |
| D60 ✅ | AI through MCP first, proposals only: the AI suggests changes, you review a diff with the checks re-run, accept = one undo step | The rules stay the source of truth |
| D61 ✅ | Plan library for all levels, parameterized by distance, length and peak volume | Friends at other levels later |
| D62 ✅ | Garmin Connect Developer Program API as the data source; no Strava API | Strava's API terms (June 2026) bar AI use and analytics processing |

## Plan library

| ID | Decision | Why |
|---|---|---|
| D63 ✅ | One blended, explainable method (Daniels, Pfitzinger, Hansons, Bosquet) with emphasis variants | One generator to test and explain |
| D64 ✅ | Fit a plan to a race, or drag it onto the timeline | Both ways of planning |
| D65 ✅ | Level = peak weekly km; Kinethos suggests it | Volume is what changes the plan |
| D66 ✅ | Single-run spike check (> 10 % of the 30-day longest run); weekly ramp becomes a note | Evidence from a 5,200-runner study |
| D67 ✅ | Distance-specific sessions and patterns, runs per week by level, long-run and quality caps | Plans that fit the race |
| D68 ✅ | Phase shares, minimums and taper shapes per distance | From the research |
| D69 ✅ | New checks: spike, quality caps, long-run duration, taper depth, plan start | Catch what the library could still get wrong |
| D70 ✅ | Preview as ghost blocks with Apply / Cancel; drag with a drop highlight; one undo step | Found in testing: a dropped plan looked applied |
| D71 ✅ | Threshold and return-to-run blocks; target distance editable on any running block | Off-race training |

## Garmin sync

| ID | Decision | Why |
|---|---|---|
| D72 ✅ | First sync: all activity summaries, 24 months of activity files; Garmin replaces the Strava snapshot (1:1 match keeps Strava's fields) | Detail for analysis without downloading years of files |
| D73 ✅ | Load: Relative Effort when known, else Garmin training load rescaled (≈ 2.9) | One scale across sources |
| D74 ✅ | Personal API key in Settings, stored in a private file, never in the database | Keep the secret out of data and backups |
| D75 ✅ | Sync on demand plus a short sync at start-up (can be turned off) | Fresh data, still one deliberate network access |
| D76 ✅ | Long histories: 3Y/5Y ranges, weekly/monthly/quarterly aggregation, year bands; recording errors excluded | 8 years of daily points were unreadable |
| D77 ✅ | Activity files downloaded in resumable batches; Garmin 404s marked "not available" | 874 of 875 files available |
| D78 ✅ | Daily health data (resting HR, HRV, sleep, Body Battery, stress), chunked to each endpoint's limit | Recovery signals |
| D79 ✅ | Charts in the *Storytelling with Data* style; softer, validated palette | Readable takeaways, calmer colours |
| D87 ✅ | "Garmin Connect" credit on every card showing Garmin data | Garmin's developer terms |

## Shape analysis

| ID | Decision | Why |
|---|---|---|
| D80 ✅ | Runalyze-style effective VDOT and marathon shape, plus a profile from activity files | A prediction based on how you actually train |
| D81 ✅ | Calibrate effective VDOT on races and 30′ tests | Heart-rate estimates read high or low per runner |
| D82 ✅ | Runalyze's windows; 3M/6M for the profile | Proven defaults |
| D83 ✅ | *Where I stand* in five sections instead of a new page | One place to answer "where am I?" |
| D84 ✅ | Tanda (2011) as the headline; VDOT and Runalyze shown as "speed" and "endurance" | Closest to the author's real marathon level |
| D85 ✅ | Profile: speed, threshold (30–60′), holding the pace, endurance; limiter first | Point training at the weakest area |
| D86 ✅ | Cycling credited in weekly volume (3:1, commutes 6:1), side by side; readiness over the current marathon block | Research: aerobic gains transfer, running durability doesn't |
| D88 ✅ | Target race pace: target, speed limit, cautious; a pacing plan | One number to race on, with its margins |

## Methods & research

| ID | Decision | Why |
|---|---|---|
| D89 ✅ | Every number backed by research you can find in the app (Phase 3a) | Explainable by design, as on Runalyze |
| D90 ✅ | Method cards with evidence levels (A research · B published model · C Kinethos heuristic · definition); sources verified, never cited from memory | Honest about what's proven and what's a rule of thumb |
| D91 ✅ | Click a number for a side panel; a Methods page lists everything | Out of the way, easy to find |
| D92 ✅ | Source links open in your browser, only on click | The app itself still only talks to Garmin |
| D93 ✅ | From the source check: ACWR shown as a note, Tanda's fitted range flagged, Daniels' 110′ limit on marathon-pace sessions | The sources said so |

## Week view

| ID | Decision | Why |
|---|---|---|
| D94 ✅ | A click shows the session (workout profile, key numbers, steps); editing is behind an *Edit* button | Looking shouldn't risk changing; a workout's shape reads faster as a picture |
| D95 ✅ | *This week in the plan*: block, purpose, km strip, week shape and what it trains | Each week in its context; minutes show the stimulus, not a gains forecast |
| D96 ✅ | The km strip split into easy, moderate and hard: done weeks from heart-rate zones, planned weeks from paces | See whether the weeks you ran matched the intensity the plan asked for |
| D97 ✅ | Personal heart-rate zones from your 30′ tests (Friel's threshold zones), max heart rate measured, each run scored against the test before it | Watch defaults guess from max heart rate; your tests measure |
| D98 ✅ | Time spent in each zone over 4, 12 or 26 weeks; the menu stays in view | Asked for while using it |
| D99 ✅ | Season forecast: what each block trains, and a wide range per quality to race day, scored by tests | Research gives the direction; for a trained runner the size is an estimate, so it's shown as a range |
| D100 ✅ | Smarter blocks: runs per week from volume (overridable), block-vs-type checks with fixes, a library-driven editor, replace from library | An off-season block at 80 km/week had made 2-hour easy runs |
| D101 ✅ | Literature audit of the checks: five new sources, *plan start* becomes a note, and cards say where no study exists | Every rule should carry the strongest evidence there is, or say there is none |
| D102 ✅ | Long runs of 32 km+ counted before a marathon; the intensity split named pyramidal or polarized against what the block calls for | The two follow-ups of the audit |
| D103 ✅ | Marathon builds plan 2–4 key 32 km long runs with a gradual build-up; the long run may reach 40 % of the week in a build | A fixed 30 % share left about one 32 km run before the race |
| D104 ✅ | Long runs planned by distance with time as the ceiling; 3-hour key runs for slower runners | No study compares the two; published plans use distance and converge on 30–32 km |
| D105 ✅ | The library's recovery block stays within the recovery limit; a week shows its block's plan checks | A recovery block at 66 km/week was flagged in the plan but not in its weeks |
| D106 📋 | Next phases: a friends edition (own app, shared plan files, Windows), more watches (files first, then Polar and Coros; Apple Watch through files), and a coaching platform in the long term | To support athletes the author coaches, whatever watch they wear |
| D107 🚧 | Friends edition: no built-in personal defaults, a first-run setup, plans shared as files (accepting replaces only the weeks and sport they cover, transitions flagged) and progress files back (summaries only); downloads from this site | Friends can install it for their own goals, and a coach can send plans and follow progress without accounts |
| D108 ✅ | A Kinethos brand: an "instrument" look, dark first, glacier blue with an ice-white snow cap, a mark of successive summits (and the same climbs as weekly bars), summits as race markers, Inter Tight, Inter and JetBrains Mono; see [Brand](../brand/) | It looked like a default app; friends now install it |
| D109 ✅ | The site moves to kinethos-training.com; kinethos-ai.com keeps serving it for now, and apps installed before keep updating from it | The name says what Kinethos is: a training planner |
| D110 ✅ | Plans go base → hills → speed → threshold → race-specific; 0–2 quality sessions a week by level; sessions rotate formats (Norwegian-style threshold reps for the upper levels); hills with a no-hill alternative | Generated weeks were repetitive and almost all threshold; coaching practice and research put hills and speed early and vary the work |
| D111 🚧 | Apple Watch first: import a Strava export or activity files (done), then a Kinethos iPhone app that syncs Apple Health and puts sessions on the Watch | No server or desktop API for Apple Health; no paid third-party app for the athlete |
| D112 ✅ | Runs you did open in detail and compare with the planned run of their day, rep by rep when the laps line up | Judging how well a plan is followed needs more than "✓ Run 7 km" |
| D114 📋 | Season becomes the place to plan one build week by week, between Macro plan (years) and Week (days) | The planned-vs-actual charts told little about the blocks ahead and allowed no changes |
| D115 📋 | A coach view: several athletes, their plans edited in the app before the files are shared; the Share panel waits for it | Sharing felt like an afterthought for someone coaching several runners |
| D116 🚧 | Season shows one build: a chart of phases and weekly km with the race-day forecast on the same weeks, and a ledger of weeks by phase; weekly km, lighter weeks, phase ends and each week's key sessions change there, with what each option trains | Chosen from three mockups; one week axis makes a phase read straight down to its impact |
| D124 ✅ | Feedback from the app: Settings → Feedback opens your email app; an AWS pipeline in the EU has Claude tidy the report (personal details removed) and files it in the project's tracker without your address | Friends' bugs and ideas should reach the backlog without forwarding, and without the app sending anything itself |
| D123 ✅ | The backlog moves to Linear: weekly cycles, a Triage inbox for reports, phases as projects | The project grew past the roadmap's prose |
| D122 ✅ | Every version ships with release notes: the app shows what's new since your version when it offers an update and once after it installs; the website keeps the full [changelog](../changelog/) | People updating should know what changed without reading the decision log |
| D121 ✅ | The race-day forecast counts interval sessions toward threshold, and lets VO2max and threshold fade at half the rate while a block keeps its running volume | Easy running is reduced intensity, not stopping; intervals raise the threshold too (Stöggl & Sperlich 2014, Coyle 1985, Hickson 1985) |
| D120 ✅ | 10K plans get more threshold work: full threshold sessions and, from 65 km a week, threshold blocks in the long run; the 5K/10K threshold phase is a threshold block | A sub-38:30 test plan held under 30′ of threshold a week in its threshold phase (Esteve-Lanao 2007, Muñoz 2014) |
| D119 ✅ | The race-day forecast and the training profile work for any distance: the goal's own distance sets its fitness level, endurance is measured against what that distance needs (RUNALYZE's model), and the gap is picked among the qualities that decide the distance (VO2max and speed for a 5K … threshold, endurance and durability for a marathon) | The forecast only worked for marathon goals; research shows different distances rest on different qualities |
| D118 ✅ | A long-term goal's distance is picked, not pre-filled as a marathon; a time that doesn't fit its distance is refused; Macro plan reads races and goals → the years → the blocks | A 10K goal was read as a 39-minute marathon (VDOT 343) |
| D117 ✅ | Count downloads and installs from our own server logs (the update check says its version and operating system, nothing else; raw logs deleted after 90 days), website visits with a cookieless EU-hosted counter (GoatCounter), search with Google Search Console; no tracking of how the app is used, no Google Analytics | Before telling more people about Kinethos, know how many download it, keep it, and find the site, without giving up its privacy |
| D113 🚧 | A UI/UX audit against published practice (usability, WCAG 2.2, data presentation): 24 findings, all fixed in a first round | After nine phases of features, check the whole app with fresh eyes before more people use it |

## Ways of working

| ID | Decision | Why |
|---|---|---|
| D37 ✅ | The AI assistant never captures the screen; the author shares screenshots | Privacy |
| D38 ✅ | After every step: type-check, all tests, commit, push; UI verified on screenshots | Small, safe steps |
| D39 ✅ | Public writing only on approval, marked as AI-assisted, without personal details | Trust |
