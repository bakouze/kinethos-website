---
title: Garmin sync
weight: 7
---

Kinethos gets your training from **Garmin Connect**, through Garmin's Personal API. Garmin is the source of your watch data. The Strava API restricts analytics and AI use of its data and allows caching it for only 7 days, which rules it out for a training planner.

## Connect

1. In Garmin Connect, open **Settings → Personal API token** and create a key.
2. In Kinethos, open **Settings → Garmin Connect**, paste the key and click **Save key**. Kinethos checks it with Garmin before saving it to a file only your user can read.
3. Click **Sync Garmin** (top right).

## What comes in

| Data | First sync | Later syncs |
|---|---|---|
| **Activity summaries**: sport, distance, time, heart rate, time in HR zones, Garmin training load | last 24 months (**Full sync** in Settings: the whole history) | last 14 days |
| **Activity files** (original FIT: per-second pace, HR, cadence, power, laps), runs and rides | last 24 months, downloaded in resumable batches of 25 | up to 25 per sync |
| **Daily health**: resting HR, overnight HRV (with Garmin's status and balanced range), sleep and score, Body Battery, stress | last 24 months | last 14 days |

- **Sync on start:** a quick sync of the last 14 days when the app opens. You can turn it off in Settings.
- **Strava snapshots** you imported earlier are merged: each activity is matched to its Garmin twin by start time. Strava's Relative Effort and commute flag are kept, and nothing is duplicated.
- **Load:** an activity's load is Strava's Relative Effort when known, else Garmin's training load rescaled to the same scale (a factor learned from activities that have both, ≈ 2.9).
- **Activities without a file:** when Garmin has no original file for an activity, it's marked *not available* and never retried.
- **Recording errors** are left out of load and volume (e.g. a 3.9 km ride recorded with 226 hours of moving time).

## Workouts to the watch

Sending planned workouts straight to your Garmin calendar needs Garmin's **Training API** (business tier); access has been requested. Until then, workouts are exported as FIT files: see [Garmin workouts](../garmin/).
