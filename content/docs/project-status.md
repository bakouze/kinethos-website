---
title: Project status
weight: 8
---

*Updated 1 December 2026.* Where every phase stands, what is left in each, and what comes next. The [roadmap](../roadmap/) explains the phases; the [decision log](../decisions/) records why.

**Current version: 0.10.5** for Windows, macOS and Linux ([download](/download/)); installed apps update themselves. What changed in each version: [Changelog](/docs/changelog/).

## At a glance

| Phase | Status | Left to do |
|---|---|---|
| **0 · Close the first version** | In progress | The author's December marathon: compare the result with the app's predictions, write the retrospective, plan the next season in Kinethos |
| **1 · Plan library** | ✅ Done | — |
| **1b · Smarter blocks** | ✅ Done | — |
| **2 · Garmin sync** | Almost done | Workouts sent to the watch (waiting for Garmin's business access; USB file export as the fallback); heart-rate targets in exported workouts |
| **3 · Readiness & limiters** | In progress | Specificity, critical speed, diagnostic sessions, and checking the predictions against a real race |
| **3a · Methods & research** | ✅ Done | — |
| **3b · Personal heart-rate zones** | ✅ Done | — |
| **3c · Season forecast** | ✅ Done | Score the forecast against the next race |
| **4 · AI assistant** | Planned | Not started |
| **5 · Web app** | Planned | Not started |
| **6 · Friends edition** | ✅ Done | A first coached athlete going through it end to end; guides per watch (with phase 7); code-signed installers |
| **7 · More watches** | In progress | 7a done (Strava export and activity files, heart-rate load); the Kinethos iPhone app (Apple Health in, sessions on the Watch); Polar and Coros |
| **8 · Coaching platform** | Long term | Builds on the web app |
| **9 · Brand** | ✅ Done | New screenshots on this site |
| **10 · Workout variety** | ✅ Done | Strength sessions and a training-monotony check, later |
| **12 · Season view** | ✅ Done | Forecasts for builds to other distances than the marathon |
| **13 · Coach view** | Planned | Not started |
| **14 · Reach** | ✅ Done | A first monthly report once the logs have built up |
| **11 · UI/UX audit** | In progress | Round 1 done (24 fixes); next: the Share panel, a coach reading progress, a screen-reader pass, a session with a first-time athlete, then the website |

## Done

- **Plan library (1, 1b):** research-based plans from the 5K to the marathon, 10–24 weeks, at any volume; weeks that follow the volume (runs per week, capped easy runs, a kept rest day); checks that a block's settings fit its type, with one-click fixes; key 32 km long runs in marathon builds.
- **Garmin sync (2):** activities, original activity files and daily health data through your own Garmin key; start-up sync.
- **Methods & research (3a):** every number, chart and rule has a method card with its evidence level and verified sources ([Methods](../methods/)).
- **Heart-rate zones (3b):** personal zones from your 30-minute tests, measured max heart rate, time in zones, an easy-run check, heart-rate guides in workouts.
- **Season forecast (3c):** what each block trains, and a range per quality to race day, scored by tests.
- **Friends edition (6):** a first-run setup, no built-in personal defaults, plan files from a coach and progress files back, Windows support, downloads and signed automatic updates, *Start over*.
- **Brand (9):** the dark-first "instrument" look, the successive-summits mark, summits as race markers, bundled fonts, a validated data palette ([Brand](../brand/)).
- **Forecast for every distance (D119):** the race-day forecast and the training profile work for 5K, 10K, half and marathon goals, each judged on the qualities that decide its distance.
- **10K threshold dose and forecast doses (D120, D121):** more threshold work in 10K plans (full sessions, threshold blocks in the long run from 65 km a week); the forecast counts intervals toward threshold and fades fitness more slowly while volume holds.
- **Release notes (D122):** the app shows what's new when it offers an update and after it installs; see the [Changelog](../changelog/).
- **Feedback (D124):** Settings → Feedback sends a bug or an idea by email; it's filed in the project's tracker after an AI tidy-up, without your address ([privacy policy](/privacy/), section 11).
- **Reach (14):** downloads and installs counted from our own server logs, website visits without cookies, search traffic; nothing tracked inside the app ([privacy policy](/privacy/)).
- **Season view (12):** one build at a time: drag phases and weekly km, see the race-day forecast on the same weeks, choose lighter weeks and each week's key sessions with what each option trains ([Season](../features/season/)).
- **Workout variety (10):** plans for every distance go base → hills → speed → threshold → race-specific, with 0–2 quality sessions a week by level, sessions that rotate formats week to week, and hill sessions with a no-hill alternative ([Plan library](../features/plan-library/)).

## Left in the open phases

**Phase 0 · Close the first version**
- Enter the December marathon result and compare it with the three predictions and the season forecast.
- A retrospective of the first version, and a guided planning session for the next season using the plan library and the training profile.

**Phase 2 · Garmin sync**
- Send structured workouts to the watch through Garmin's Training API once business access is granted; a USB file export until then.
- Heart-rate targets next to paces in exported workouts.

**Phase 3 · Readiness & limiters**
- **Specificity:** race-pace kilometres in the last 8–12 weeks against what the goal needs.
- **Critical speed and D′** from your best efforts, to tell aerobic power from threshold.
- **Diagnostic sessions:** a 3K or mile trial, 2×20′ at threshold, a long run with a race-pace finish, each scheduled when its data is stale.
- **Backtest:** readiness has to explain a real race result after the fact before the phase closes.

**Phase 6 · Friends edition**
- A first coached athlete installs Kinethos, imports their data and follows a plan sent as a file.
- Setup guides per watch, once phase 7 adds more watches; week-level edits inside plan files.
- Code-signed installers, so Windows and macOS stop warning on first launch.

## Next

1. **Close phase 0** after the December marathon, then plan the next season in Kinethos.
2. **Finish phase 3**, backtest first.
3. **Phase 7 · More watches:** Apple Watch first, for a runner's first marathon in May 2027: Strava export and activity files (done), then the Kinethos iPhone app with Apple Health sync and sessions on the Watch (TestFlight); Polar and Coros after.
4. **Phase 4 · AI assistant:** changes proposed as reviewable diffs, then a local MCP server for Claude, then an optional chat. The AI proposes, the rules check, you decide.
5. **Phase 5 · Web app** on AWS, then **phase 8**, a coaching platform with athlete and coach accounts.

**Waiting on others:** Garmin business access (workouts to the watch) and code-signing certificates.
