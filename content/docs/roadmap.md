---
title: Roadmap
weight: 7
---

For where each phase stands today and what is left in it, see **[Project status](../project-status/)**.

The proof of concept was planned as four weeks of ~10 hours, starting late November 2026.

| | Scope | Status |
|---|---|---|
| **Week 1** | Strava snapshot import (since replaced by Garmin sync), *Where I stand* (load, fitness, volume, race estimates) | ✅ Done |
| **Week 2** | Races & goals, block library, multi-year timeline with drag-and-drop, macro checks | ✅ Done |
| **Week 3** | Structured workouts, week and season views, fitness tests, week checks, combined load | ✅ Done |
| **Week 4** | Race results as fitness, Garmin FIT encoder, app-wide undo, dd/mm/yyyy dates, navigation, Linux & macOS builds | ✅ Done |
| | *Send to watch* over USB (Garmin Training API later) | ⏳ Next |
| | Plan a real season in the app (after Valencia 2026) and write the retro | ⏳ Next |

## After the proof of concept

| Phase | Scope | Status |
|---|---|---|
| **1 · Plan library** | Research-based plans for 5K → marathon, 10–24 weeks, all levels; fit to a race or drag onto the timeline; new checks (single-run spike, quality caps, taper depth) | ✅ Done |
| **1b · Smarter blocks** | Weeks that follow each block's volume, checks when a block's settings don't fit its type (with one-click fixes), library defaults and a typical-week preview in the editor, replace a block from the library | ✅ Done |
| **2 · Garmin sync** | Activities, activity files and health data (HRV, sleep, resting HR, Body Battery) through Garmin's Personal API; attribution; privacy policy | ✅ Done · workouts to the watch wait for the Training API |
| **3 · Readiness & limiters** | Effective VDOT and marathon shape, three marathon predictions, cycling credit, training profile with limiter, recovery trends | 🔄 Shape analysis done · diagnostic sessions next |
| **3a · Methods & research** | Every number, prediction and check opens a card: formula with your values, evidence level (research, published model, Kinethos heuristic), verified sources; a Methods page lists them all | ✅ Done |
| **3b · Personal heart-rate zones** | Zones from your own 30′ tests (threshold heart rate) instead of watch defaults; time in zones from the activity files; an easy-run check; a heart-rate guide next to every planned pace | ✅ Done |
| **3c · Season forecast** | The blocks to your goal race, what each does to VO2max, speed, threshold, durability and endurance, and a range for each to race day, checked against your tests | ✅ Done |
| **4 · AI assistant** | An opt-in assistant that proposes plan changes you review as a diff (with the checks re-run) before anything is applied | Planned |
| **5 · Web app** | A hosted version with accounts, for friends to try | Planned |
| **6 · Friends edition** | Install on Windows, macOS or Linux; a first-run setup (your watch, your goal race, a recent result) instead of the author's defaults; plans shared as files between a coach and an athlete, with a progress file back; downloads and automatic updates | In progress: first-run setup and plan and progress files done; Windows builds and downloads next |
| **7 · More watches** | Apple Watch first: import your Strava export or FIT, GPX and TCX files from any watch (done), then a Kinethos iPhone app that syncs Apple Health and puts your sessions on the Watch; automatic sync for Polar and Coros later. No Strava API | In progress |
| **9 · Brand** | One look across app, icon and website: dark-first "instrument" style, the successive-summits mark, summit race markers, bundled fonts, a validated data palette, this site restyled | Done (December 2026) |
| **10 · Workout variety** | Plans that look coach-written: base → hills → speed → threshold → race-specific for every distance, two quality sessions a week for experienced runners, rotating threshold, interval and long-run formats, hills with a no-hill alternative | Done (December 2026) |
| **11 · UI/UX audit** | The whole app checked against published usability, accessibility and data-presentation practice: an at-a-glance summary, one marathon estimate as a range, wording for any watch, readable timeline, small-window layout, keyboard and screen-reader fixes | In progress (round 1 done December 2026) |
| **12 · Season view** | Season plans one build at a time: phases and weekly km you drag, the race-day forecast on the same weeks, weeks grouped by phase, lighter weeks and each week's key sessions chosen with what each option trains | Done (December 2026) |
| **13 · Coach view** | A coach mode: several athletes, their plans edited with the same Macro, Season and Week tools before the files are shared; replaces the Share panel | Planned |
| **14 · Reach** | Downloads per version, installs per version and operating system from the update check, website visits without cookies, search traffic; no tracking inside the app | Done (December 2026) |
| **8 · Coaching platform** | Athlete and coach accounts on the web app: a coach plans for several athletes, both see the same plan and checks, comments on sessions; server-side sync with Garmin, Coros, Polar and Suunto | Long term |

Order: 6 → 7 → 4 → 5 → 8. Why these watches: Garmin dominates data-focused runners, Apple Watch is the most common watch among new runners but has no desktop or web API (files only, or an iPhone app), Coros is the fastest-growing brand, and every brand exports FIT files.

Later: plan-vs-actual scoring, triathlon and Ironman, Hyrox, strength and mobility planning. The rules engine stays the source of truth throughout.
