---
title: "PR/FAQ"
description: "Kinethos, written backwards: the press release for the finished product, and the questions it raises."
toc: true
---

{{< callout type="info" >}}
At Amazon, new products start with a **"working backwards" document**: a press release written as if the product already exists, followed by FAQs. It forces you to explain the customer problem and the solution in plain words before writing any code. This is the PR/FAQ Kinethos was built from, updated in December 2026 with what the app does today.
{{< /callout >}}

## Press release

### Kinethos: plan your next five years of training, not just your next race

*A private, local-first desktop app that turns your training history and long-term goals into a multi-year plan you can drag, drop and check, down to next Tuesday's session, with a reason behind every number.*

**Kinethos** is a desktop app for self-coached endurance athletes who already know how to follow a 16-week plan but have no plan for everything around it. It reads your history from Garmin or from your watch's files, shows where you stand across every sport you do, and lets you lay out the next one to five years as building blocks (marathon build, recovery, aerobic base, cycling season) on one timeline. You zoom from the years, to one build to a race, to the structured sessions of next week, and Kinethos checks every change you make and tells you what it does to race day.

**The problem.** Most amateur athletes plan race by race. They follow a good plan, race, and then nothing. The weeks after a race are when motivation drops and fitness drains away. The rest of the year is shaped by habit: marathon after marathon, or running dropped for months of cycling. Bike commutes, gym sessions and runs live in separate silos, so nobody can tell whether Saturday's long ride builds the engine or ruins Sunday's long run. Elite athletes solve this with multi-year spreadsheets that amateurs have neither the time nor the knowledge to build.

**The solution.** Kinethos starts from your data. Sync Garmin, or import a Strava export or your watch's activity files, and you see where you stand: your marathon estimate as a range against your goal, your training profile and its limiter (endurance, threshold, speed or durability), your fitness, fatigue and form across all sports, your recovery signals, and heart-rate zones from your own threshold tests, not the watch's defaults. All of it is computed on your laptop and never uploaded anywhere.

Then you set your goals (*sub-3:00 at Valencia 2027, sub-2:50 by 2029, a spring cycling sportive*) and build the years. A **research-based plan library** fits a plan to each race, for the 5K to the marathon and any level: base, then hills, speed, threshold and race-specific work, with zero to two quality sessions a week depending on your level, and sessions that change format from week to week. Kinethos flags what doesn't work: *"No recovery after Valencia Marathon 2027."*

Zoom in on one build and you shape it week by week: drag a phase's end, drag a week's volume, pick a lighter week or a different key session, and see **what each block does to five qualities** (VO2max, speed, threshold, durability, endurance) **and where each could be on race day**. Zoom in again and each week becomes structured sessions with paces from your current fitness and a heart-rate guide from your own zones, ready to export to a Garmin watch with pace targets. Move one and Kinethos tells you when it's a bad move: *"Long run (Wednesday) is right next to Intervals (Tuesday)"*, with a one-click fix. After a run, it shows next to the planned session: distance, paces and, rep by rep, how the intervals went.

Every number, chart and check opens a **method card**: how it's computed with your values, its evidence level (research, published model or Kinethos's own heuristic) and verified sources.

> "I always had a plan for the race and no plan for my life between races. Now the recovery block, the base and the next build are on one screen, I can see how cycling to work every day fits in, and I know what each block does for race day."
> *Kinethos creator and first user*

**How it works.**
1. **Set up in a few minutes.** Download Kinethos for Windows, macOS or Linux and answer a short setup: your watch, your goal race, a recent result. Garmin users sync with their own personal API key; Apple Watch and other watches import a Strava export or FIT, GPX and TCX files. Everything goes into a local database on your machine.
2. **See where you stand.** An at-a-glance summary, your marathon estimate as a range, your training profile and limiter, recovery trends, weekly volume across sports, and personal heart-rate zones with the time you spend in each.
3. **Set races and goals** for the next one to five years: A, B and C races, cycling events, long-term targets.
4. **Lay out the years (Macro plan).** Fit a library plan to a race or drag blocks onto the timeline. Kinethos checks recovery, tapers, gaps, volume jumps, block settings that don't fit their type, and whether your peak volume fits your goal, each with a reason and a fix.
5. **Shape the build (Season).** Pick a build to a race and change it week by week: phases, weekly km, lighter weeks, key sessions. The race-day forecast for each quality updates on the same timeline.
6. **Plan and run the weeks (Week).** Every week is generated as structured sessions you can move and edit, with hill sessions that carry a no-hill alternative. Week checks catch back-to-back hard days, missing rest and load spikes. Export a session to your Garmin watch; after the run, compare what you did with what was planned.
7. **Measure and adjust.** A 30-minute test every 4–6 weeks, or a race result, updates your paces, your heart-rate zones and your estimate, and scores the season forecast.

**Availability.** Kinethos is a free download for Windows, macOS and Linux, with signed automatic updates. It needs no account or subscription, works offline apart from syncing your own data and checking for updates, and plans running and cycling. A coach can send a plan as a file and get a progress file back. Triathlon and Hyrox will follow.

## External FAQ

**Who is it for?**
Self-coached runners, often riders too, whose goals span more than one race. It started as its author's own tool; friends are starting to use it for a first half or full marathon, with plans the author sends them as files.

**Which watches does it work with?**
Garmin directly, through your own personal API key: activities, the original activity files and daily health data. Any other watch through files: a Strava bulk export (Apple Watch users who record to Strava, for example) or FIT, GPX and TCX files exported from your watch's app. Watches without a training load get one from heart rate. A Kinethos iPhone app that reads Apple Health and puts sessions on the Apple Watch is planned.

**Does Kinethos give me a training plan?**
It gives you a **plan of plans**, and then the weeks inside it. The plan library builds research-based plans for the 5K, 10K, half and marathon, 10–24 weeks, at any volume, and fits them to your race. Every block is editable, and every week can be changed.

**Where do the sessions come from?**
From the phase of the plan. Base weeks bring strides, hill sprints and fartlek; then hill repeats, speed, threshold and race-specific work. Formats rotate from week to week (for example, threshold as 1 km reps, 10-minute reps or a tempo run), and Norwegian-style threshold reps are kept for experienced runners. In Season you can swap any key session for another format or type; Kinethos says what each option trains.

**How sure are the numbers?**
Each one says so. Method cards give the formula with your values, the evidence level and verified sources, and label Kinethos's own heuristics as such. The race-day forecast is a range, wide on purpose, and your next test shows whether it holds. See [Methods](/docs/methods/).

**Why not TrainingPeaks or a plan-generating app?**
They're great at the next race and the next week. Kinethos is built for the layer above: multi-year block sequencing, cross-sport load, the gaps between plans, and what a build does for race day. And it's private and free.

**How do running, cycling and the gym combine?**
Every activity gets a training load on one scale (Strava's Relative Effort, Garmin's training load rescaled to it, or a heart-rate load for other watches). Loads add up to one fitness and fatigue picture, while running and cycling volume are tracked separately, so Kinethos can say both "your total load is fine" and "your running volume is too low for a sub-3".

**Where do the paces and heart rates come from?**
From your current fitness: Jack Daniels' VDOT model, fed by 30-minute all-out tests and race results. Heart-rate zones come from the same tests (Friel's zones from your threshold heart rate). As your fitness changes, every planned pace and heart rate changes with it.

**Can it put workouts on my watch?**
Yes, as files: each session exports as a Garmin FIT workout with pace targets. Sending them straight to the watch waits for Garmin's Training API (access requested).

**Is my data uploaded anywhere?**
No. Kinethos only goes online to fetch your own data from Garmin when you sync and to check for updates, and you can turn both off. Everything is stored on your machine; there is no Kinethos server. See the [privacy policy](/privacy/).

**Why not the Strava API?**
Strava's API terms forbid using its data for analytics or AI and limit caching to 7 days. Your own Strava bulk export is fine, and Kinethos reads it.

**Can a coach use it?**
Today, a coach plans in Kinethos and sends the athlete a plan file; the athlete sends back a progress file with summaries (weeks planned vs done, intensity, tests), never raw data. A coach view for several athletes is next on the roadmap.

**Is this coaching or medical advice?**
No. Kinethos applies published training research and widely used rules of thumb, and always explains why it flags something. You decide.

## Internal FAQ

**Why build this instead of a spreadsheet?**
A spreadsheet can't sync your watch, combine load across sports, zoom from five years to one week, generate structured sessions, forecast race day, or critique changes. Those things are the product.

**What's built?**
The proof of concept (Macro, Season and Week views, structured workouts, checks, fitness tests, undo), then: the plan library and smarter blocks; Garmin sync of activities, activity files and health data; shape analysis (marathon estimate, training profile and limiter, recovery trends, target race pace); method cards behind every number; personal heart-rate zones and time in zones; the season forecast; workout variety by phase; imports for other watches; runs compared with their plan; the friends edition (setup, plan and progress files, Windows, signed updates); the brand; a UI/UX audit; and Season as one build week by week. Details in [Project status](/docs/project-status/).

**Why rules and not AI?**
Rules are deterministic, testable and explainable, and they need no network. An optional AI assistant can sit on top later, proposing changes you review, without replacing them.

**How do we know it worked?**
When the author plans a full season in Kinethos and still opens it every week a month later, and when a friend training for a first marathon does the same without help.

**What comes next?**
A coach view for several athletes, the Kinethos iPhone app for Apple Watch users, workouts sent straight to the watch, a week and block adherence score, strength sessions in plans, then an opt-in AI assistant, a hosted version, triathlon and Hyrox: each only after the earlier steps have earned it. See the [roadmap](/docs/roadmap/).
