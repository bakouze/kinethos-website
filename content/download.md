---
title: "Download Kinethos"
---

Kinethos is a free desktop app for Windows, macOS (Apple Silicon) and Linux. Your data stays on your computer: no account, no Kinethos server ([privacy](/privacy/)).

{{< callout type="info" >}}
Early version, made for a small group of runners coached by the author. The installers are **not code-signed yet**, so Windows and macOS warn you the first time; the steps below get past that. Once installed, Kinethos updates itself (signed updates; it asks before installing, and shows what's new since your version). What changed in each version: [Changelog](/docs/changelog/). Kinethos is free; if it helps your training, you can [support it](/support/).
{{< /callout >}}

{{< tabs >}}
  {{< tab name="Windows" >}}
  **[Download for Windows (64-bit)](/releases/Kinethos-windows-x64-setup.exe)**

  1. Run `Kinethos-windows-x64-setup.exe`. Windows SmartScreen may say *Windows protected your PC*: click **More info → Run anyway**.
  2. The installer puts Kinethos in your user account (no administrator rights needed) and adds it to the Start menu.
  {{< /tab >}}
  {{< tab name="macOS" >}}
  **[Download for macOS (Apple Silicon)](/releases/Kinethos-macos-arm64.dmg)**

  1. Open the `.dmg` and drag **Kinethos** to **Applications**.
  2. The first launch is blocked because the app isn't notarized by Apple: open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Kinethos.
  {{< /tab >}}
  {{< tab name="Linux" >}}
  **[Download the AppImage (x86-64)](/releases/Kinethos-linux-x86_64.AppImage)**

  It runs on most distributions:
  ```bash
  chmod +x Kinethos-linux-x86_64.AppImage && ./Kinethos-linux-x86_64.AppImage
  ```
  {{< /tab >}}
{{< /tabs >}}

## Then

On first launch a short setup asks for your watch, your goal race and a recent result, and builds a first plan; or skip that and open the plan file your coach sent you. See [Getting started](/docs/getting-started/).

**Watches:** Kinethos syncs with Garmin Connect today (with a personal API key you create). Coros, Polar and Apple Watch (through exported files) are next on the [roadmap](/docs/roadmap/).
