---
title: "Privacy Policy"
date: 2026-11-29
---

*Last updated: 30 November 2026.*

Kinethos is a **desktop app** for planning endurance training. It is built to keep your data on your own computer. This policy explains what data it uses, where that data lives, and what leaves your machine (very little).

## 1. Where your data lives

Everything Kinethos stores is kept **on your computer**, in the app's data folder (on Linux `~/.local/share/app.kinethos.desktop/`, on macOS `~/Library/Application Support/app.kinethos.desktop/`, on Windows `%APPDATA%\app.kinethos.desktop\`):

- your training plan (races, goals, blocks, week edits) and fitness tests;
- your activities and daily health data synced from Garmin Connect, and the original activity files;
- your settings.

There is **no Kinethos account, no Kinethos server, no analytics and no telemetry**. We (the people behind Kinethos) never receive your data.

## 2. Garmin Connect

If you connect Garmin Connect, Kinethos uses Garmin's API with a **personal API key you create** in Garmin Connect (Settings → Personal API token):

- **What is fetched:** your activity summaries (sport, date, distance, duration, heart rate, time in heart-rate zones, Garmin training load), the original activity files of your runs and rides from the last 24 months, and daily health data (resting heart rate, overnight HRV, sleep duration and score, Body Battery, average stress).
- **When:** only when you click **Sync**, and, if you leave it on, a short sync of the last 14 days when the app starts. Apart from the update check (section 3), this is the only network access Kinethos makes.
- **Your key** is checked with Garmin, then stored in a file only your user can read, in the app's data folder. It is never written to the database, logged, or sent anywhere except Garmin.
- **Revoking access:** delete the key in Kinethos (Settings → Remove key) and revoke it in Garmin Connect. Garmin's own privacy policy applies to your Garmin account: <https://www.garmin.com/privacy/connect>.

Kinethos shows Garmin data with a "Garmin Connect" credit, as Garmin's developer terms require.

## 3. App updates

When Kinethos starts (you can turn this off in Settings → Updates) or when you click **Check now**, it downloads one small public file, `kinethos-training.com/releases/latest.json` (installs from before December 2026 use the same file on kinethos-ai.com), to see whether a newer version exists. Nothing about you or your data is sent: it is a plain download, like opening a web page. Like any website, the server sees your IP address in its standard access logs. An update is only downloaded and installed when you click **Install**, and only if it carries the Kinethos signature.

## 4. Strava exports and activity files

You can import your **Strava export** (the archive Strava emails you from *Settings → My Account → Download or delete your account*) or single activity files (FIT, GPX, TCX) from any watch. They are read from your disk, and the activities and their original files are stored locally like everything else. Kinethos does not connect to Strava. Older Strava snapshot files can still be imported the same way.

## 5. How the data is used

Only to compute what the app shows you: training load, fitness and form, training paces, race predictions, your training profile, recovery trends and the checks on your plan. All of it is computed on your machine with published formulas and rules of thumb that the app names and explains. It is **not medical advice**.

## 6. Artificial intelligence

The current app uses **no artificial intelligence** and sends no data to any AI service. An optional AI assistant is on the roadmap. If it ships, it will be **off by default**, will ask for your explicit consent before any of your data is processed by an AI system, will let you withdraw that consent at any time, and this policy will say which provider is used and for what.

## 7. Sharing

Kinethos does not sell, share or transfer your data to anyone. The outbound connections are to Garmin, to fetch your own data with your own key, and the update check above.

You can choose to share with a coach or an athlete yourself: **plan files** and **progress files** (Macro plan → Share) are files saved on your computer that you send however you like. A progress file holds weekly summaries (running km planned and done, number of runs, longest run, time per intensity), your 30-minute tests, races and goals, your current fitness and your plan ahead. It holds **no** activity names, routes, heart-rate recordings or daily health data. Kinethos never sends these files anywhere itself.

## 8. Deleting your data

Uninstalling the app leaves its data folder in place so a reinstall keeps your plan. To delete everything, remove the app's data folder (paths in section 1). Your data in Garmin Connect is not affected.

## 9. Future hosted version

A hosted web version with accounts may come later. It would have its own terms and privacy policy, published here **before** any data is collected. It would cover data hosting in the EU, deletion on request, and consent for Garmin data and any AI processing.

## 10. Contact

Questions about this policy or your data: [privacy@kinethos-ai.com](mailto:privacy@kinethos-ai.com).
