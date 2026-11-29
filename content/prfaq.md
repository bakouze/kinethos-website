---
title: "PR/FAQ"
description: "Kinethos, written backwards: the press release for the finished product, and the questions it raises."
toc: true
---

{{< callout type="info" >}}
At Amazon, new products start with a **"working backwards" document**: a press release written as if the product already exists, followed by FAQs. It forces you to explain the customer problem and the solution in plain words before writing any code. This is the PR/FAQ Kinethos was built from, updated with what the proof of concept actually does.
{{< /callout >}}

## Press release

### Kinethos: plan your next five years of training, not just your next race

*A private, local-first desktop app that turns your Garmin training history and long-term goals into a visual multi-year training plan you can drag, drop and check.*

**Kinethos** is a desktop app for self-coached endurance athletes who already know how to follow a 16-week plan but have no plan for everything around it. It syncs your Garmin history, shows where you stand across every sport you do, and lets you lay out the next one to five years as building blocks (marathon build, recovery, aerobic base, cycling season) on a single timeline. You zoom from multi-year milestones to a season of weekly volumes, to the structured sessions of next week, and Kinethos checks every change you make.

**The problem.** Most amateur athletes plan race by race. They follow a good plan, race, and then nothing. The weeks after a race are when motivation drops and fitness drains away. The rest of the year is shaped by habit: marathon after marathon, or running dropped for months of cycling. Bike commutes, gym sessions and runs live in separate silos, so nobody can tell whether Saturday's long ride builds the engine or ruins Sunday's long run. Elite athletes solve this with multi-year spreadsheets that amateurs have neither the time nor the knowledge to build.

**The solution.** Kinethos starts from your data. Sync your Garmin history and you see your fitness, fatigue and form across all sports, your recovery trends, your weekly volume, and a marathon prediction from how you actually train, all computed on your laptop and never uploaded anywhere else. Then you set your goals (*sub-3:00 at Valencia 2027, sub-2:50 by 2029, a spring cycling sportive*) and drag proven, editable building blocks onto your timeline. Kinethos flags what doesn't work: *"No recovery after Valencia Marathon 2027."* Zoom in, and each week becomes structured sessions with paces from your current fitness; move one, and it tells you when you've made a bad move: *"Long run (Wednesday) is right next to Intervals (Tuesday)."* with a one-click fix: *Move the long run back to Sunday*.

> "I always had a plan for the race and no plan for my life between races. Now the recovery block, the base and the next build are on one screen, and I can see how cycling to work every day actually fits in."
> *Kinethos creator and first user*

**How it works.**
1. **Sync** your Garmin data with your own personal API key. Everything stays in a local database on your machine.
2. **See where you stand**: fitness, fatigue and form across all sports, weekly volume, and your predicted marathon against your goal.
3. **Set races and goals** for the next one to five years.
4. **Lay out the macro plan** by dragging blocks onto the multi-year timeline. Kinethos checks tapers, recovery, gaps, volume jumps and whether your peak volume fits your goal.
5. **Plan the weeks**: every week is generated as structured sessions you can move and edit; the week checks catch back-to-back hard days, missing rest and load spikes.
6. **Measure and adjust**: a 30-minute test every 4–6 weeks (or a race result) updates your paces and your predicted marathon.

**Availability.** The proof of concept runs on Linux (including Omarchy) and macOS, needs no account, subscription or internet connection, and plans running and cycling. Triathlon and Hyrox will follow.

## External FAQ

**Who is it for?**
Self-coached runners who also ride, record everything on a Garmin watch, and have goals that span more than one race. First of all, its author. If it works, other athletes next.

**Does Kinethos give me a training plan?**
It gives you a **plan of plans**, and then the weeks inside it. Blocks come from an editable library with sensible defaults (ramp, cutback weeks, taper); each week is generated as structured sessions from a weekly pattern, and you can change anything for any week.

**Why not TrainingPeaks or a plan-generating app?**
They're great at the next race and the next week. Kinethos is built for the layer above: multi-year block sequencing, cross-sport load, and the gaps between plans. And it is offline and free.

**How do running, cycling and the gym combine?**
Every activity gets a training load on one scale (Strava's Relative Effort, or Garmin's training load rescaled to it). Loads add up to one fitness/fatigue picture, while running and cycling volume are tracked separately, so Kinethos can say both "your total load is fine" and "your running volume is too low for a sub-3".

**Where do the paces come from?**
From your current fitness only: Jack Daniels' VDOT model, fed by 30-minute all-out tests and race results. As fitness changes, every planned pace changes with it.

**Can it put workouts on my watch?**
Soon. Sessions are already encoded as Garmin FIT workout files with pace targets. They'll go to the watch through Garmin's Training API (access requested), or over USB until then.

**Is my data uploaded anywhere?**
No. The app fetches your own data from Garmin Connect when you sync, and stores everything locally. There is no Kinethos server. See the [privacy policy](/privacy/).

**Why Garmin and not Strava?**
Strava's API terms forbid using its data for analytics or AI, and limit caching to 7 days. Garmin's personal API returns your full history, the original activity files and your health data.

**Is this coaching or medical advice?**
No. Kinethos applies widely used training rules of thumb and always explains why it flags something. You decide.

## Internal FAQ

**Why build this instead of a spreadsheet?**
A spreadsheet can't sync your watch data, combine load across sports, zoom from five years to one week, generate structured sessions, or critique changes. Those things are the product.

**What's in the proof of concept?**
Running + cycling; *Where I stand*; races and three kinds of goals; the multi-year timeline with drag-and-drop blocks and macro checks; the season view; the week view with structured workouts, editing and week checks; fitness tests and race results; app-wide undo; Linux and macOS builds. Since then: a research-based plan library, Garmin sync (activities, activity files, health data), and shape analysis (three marathon predictions, a training profile with your limiter, recovery trends, target race pace). In progress: sending workouts to the watch. Later: time in zones and diagnostic sessions, plan-vs-actual scoring, an optional AI assistant, triathlon and Hyrox, a hosted version.

**Why rules and not AI?**
Rules are deterministic, testable and explainable, and they need no network. An optional AI layer can sit on top later, explaining or suggesting, without replacing them.

**How do we know it worked?**
When the author plans a full season in Kinethos and still opens it every week a month later.

**What could turn this into a product?**
Workouts sent straight to the watch, plan-vs-actual scoring, an opt-in AI assistant, triathlon and hybrid support, and possibly a hosted version, each only after the personal proof of concept has earned it.
