---
title: Getting started
weight: 1
---

{{< callout type="warning" >}}
Kinethos is a **personal proof of concept** and isn't publicly distributed yet. This page describes how it's installed and used today; public builds may come later. Interested? [hello@kinethos-ai.com](mailto:hello@kinethos-ai.com)
{{< /callout >}}

## Install

{{< tabs >}}
  {{< tab name="Linux (Omarchy / Arch)" >}}
  An Arch package is built from the source checkout:
  ```bash
  cd packaging/arch && makepkg -si
  ```
  Kinethos then appears in the app launcher.
  {{< /tab >}}
  {{< tab name="Linux (AppImage)" >}}
  A self-contained `Kinethos_<version>_<arch>.AppImage` (it bundles WebKit) runs on most distributions:
  ```bash
  chmod +x Kinethos_*.AppImage && ./Kinethos_*.AppImage
  ```
  {{< /tab >}}
  {{< tab name="macOS" >}}
  An Apple Silicon `.dmg` is built in CI. The app is ad-hoc signed but not notarized, so the first launch needs
  **System Settings → Privacy & Security → Open Anyway** (or `xattr -dr com.apple.quarantine /Applications/Kinethos.app`).
  {{< /tab >}}
{{< /tabs >}}

Your data lives in the app's data folder (on Linux `~/.local/share/app.kinethos.desktop/`) and is never touched by installing or uninstalling.

## First steps

{{% steps %}}

### Connect Garmin

Create a personal API key in Garmin Connect (**Settings → Personal API token**), paste it in Kinethos under **Settings → Garmin Connect**, and click **Sync Garmin**. The first sync brings in your history, 24 months of activity files and health data. Everything is stored locally. See [Garmin sync](../features/garmin-sync/).

### Check where you stand

**Where I stand** shows your readiness, a marathon prediction from your actual training against your goal, your training profile (and its limiter), recovery trends, and load and volume.

### Set races and goals

In **Macro plan**, add your races (A/B/C priority, date, distance) and goals: a time at a race, a long-term target, or a consistency goal (e.g. at least 40 km a week).

### Lay out the blocks

Drag blocks from the library onto the running and cycling lanes: recovery, base, volume, maintenance, speed, build, taper, cycling. Fix what the **Checks** panel flags.

### Live in the weeks

Open any week to see its structured sessions, move them around, and let the week checks catch mistakes. Every 4–6 weeks, run the 30-minute fitness test and enter the result.

{{% /steps %}}
