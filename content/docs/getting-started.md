---
title: Getting started
weight: 1
---

## Install

Download Kinethos for Windows, macOS or Linux from the **[download page](/download/)**, which also has the first-launch steps (the installers aren't code-signed yet). Kinethos then updates itself: it checks for a new version when it starts (you can turn that off in **Settings → Updates**) and installs it when you agree.

Your data lives in the app's data folder (on Linux `~/.local/share/app.kinethos.desktop/`, on Windows `%APPDATA%\app.kinethos.desktop\`) and is never touched by installing or uninstalling.

## First steps

{{% steps %}}

### Follow the setup

On first launch a short setup asks for your watch, your goal race, a recent result (or a 30-minute test later), your heart rate and commute, and builds a first plan from the library. Got a plan from a coach instead? Skip that last step and open their file under **Macro plan → Share → Open a file**. The setup can be run again from **Settings**.

### Connect Garmin

Create a personal API key in Garmin Connect (**Settings → Personal API token**), paste it in Kinethos under **Settings → Garmin Connect**, and click **Sync Garmin**. The first sync brings in your history, 24 months of activity files and health data. Everything is stored locally. See [Garmin sync](../features/garmin-sync/).

### Apple Watch, Coros, Polar or Suunto

Choose **Apple Watch** or **Another watch** in the setup (or use **Settings → Activities from files**) and import your **Strava export**: on strava.com, *Settings → My Account → Download or delete your account → Request your archive*; Strava emails a zip within a few hours. Kinethos reads your whole history with the original files, skips activities it already has, and works out training load from heart rate when the watch doesn't give one. Single FIT, GPX or TCX files work too. A Kinethos iPhone app that syncs Apple Watch runs and puts your sessions on the Watch is in progress.

### Check where you stand

**Where I stand** shows your readiness, a marathon prediction from your actual training against your goal, your training profile (and its limiter), recovery trends, and load and volume.

### Set races and goals

In **Macro plan**, add your races (A/B/C priority, date, distance) and goals: a time at a race, a long-term target, or a consistency goal (e.g. at least 40 km a week).

### Lay out the blocks

Drag blocks from the library onto the running and cycling lanes: recovery, base, volume, maintenance, speed, build, taper, cycling. Fix what the **Checks** panel flags.

### Live in the weeks

Open any week to see its structured sessions, move them around, and let the week checks catch mistakes. Every 4–6 weeks, run the 30-minute fitness test and enter the result.

{{% /steps %}}
