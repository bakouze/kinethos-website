---
title: "Privacy Policy"
date: 2026-11-29
---

*Last updated: 2 December 2026.*

Kinethos is a **desktop app** for planning endurance training. It is built to keep your data on your own computer. This policy explains what data it uses, where that data lives, what leaves your machine (very little), and what we do with the little we receive: website and download logs, update checks, and feedback you choose to send.

## 1. Who is responsible

Kinethos is a personal, non-commercial project by **Guillaume Boulanger**, who lives in Luxembourg. He is the controller, under the EU General Data Protection Regulation (GDPR), for the data described in sections 4, 10, 11 and 12. Contact: [privacy@kinethos-training.com](mailto:privacy@kinethos-training.com).

The data the app keeps on your computer (sections 2 to 5) never reaches us: you alone control it.

## 2. Where your data lives

Everything Kinethos stores is kept **on your computer**, in the app's data folder (on Linux `~/.local/share/app.kinethos.desktop/`, on macOS `~/Library/Application Support/app.kinethos.desktop/`, on Windows `%APPDATA%\app.kinethos.desktop\`):

- your training plan (races, goals, blocks, week edits) and fitness tests;
- your activities and daily health data synced from Garmin Connect, and the original activity files;
- your settings.

There is **no Kinethos account, no Kinethos server, and no tracking of how you use the app**. We never receive your training or health data.

## 3. Garmin Connect

If you connect Garmin Connect, Kinethos uses Garmin's API with a **personal API key you create** in Garmin Connect (Settings → Personal API token):

- **What is fetched:** your activity summaries (sport, date, distance, duration, heart rate, time in heart-rate zones, Garmin training load), the original activity files of your runs and rides from the last 24 months, and daily health data (resting heart rate, overnight HRV, sleep duration and score, Body Battery, average stress).
- **When:** only when you click **Sync**, and, if you leave it on, a short sync of the last 14 days when the app starts. Apart from the update check (section 4), this is the only network access Kinethos makes.
- **Your key** is checked with Garmin, then stored in a file only your user can read, in the app's data folder. It is never written to the database, logged, or sent anywhere except Garmin.
- **Revoking access:** delete the key in Kinethos (Settings → Remove key) and revoke it in Garmin Connect. Garmin's own privacy policy applies to your Garmin account: <https://www.garmin.com/privacy/connect>.

Kinethos shows Garmin data with a "Garmin Connect" credit, as Garmin's developer terms require.

## 4. App updates

When Kinethos starts (you can turn this off in Settings → Updates) or when you click **Check now**, it downloads one small public file, `kinethos-training.com/releases/latest.json` (installs from before December 2026 use the same file on kinethos-ai.com), to see whether a newer version exists; the same file carries the release notes the app shows. The request says which **version of Kinethos** you run, your **operating system** (Windows, macOS or Linux) and your processor type (for example `?v=0.9.0&os=darwin&arch=aarch64`), so we can count how many installs use each version. Nothing else is sent: no identifier, nothing about you or your training. Like any website, the server sees your IP address in its access logs (section 10). Turning the update check off stops these requests. An update is only downloaded and installed when you click **Install**, and only if it carries the Kinethos signature.

**Why we may:** our legitimate interest in delivering working, signed updates and knowing which versions are in use (GDPR Article 6(1)(f)).

## 5. Strava exports, activity files and how the data is used

You can import your **Strava export** (the archive Strava emails you from *Settings → My Account → Download or delete your account*) or single activity files (FIT, GPX, TCX) from any watch. They are read from your disk and stored locally like everything else. Kinethos does not connect to Strava.

The data is used only to compute what the app shows you: training load, fitness and form, training paces, race predictions, your training profile, recovery trends and the checks on your plan. All of it is computed on your machine with published formulas and rules of thumb that the app names and explains. It is **not medical advice**.

## 6. Artificial intelligence

The app uses **no artificial intelligence** and sends no data to any AI service. Feedback emails you choose to send us are read by an AI model to file them (section 11). An optional AI assistant is on the roadmap. If it ships, it will be **off by default**, will ask for your explicit consent before any of your data is processed by an AI system, will let you withdraw that consent at any time, and this policy will say which provider is used and for what.

## 7. Sharing

Kinethos does not sell your data, and the app sends none of your training or health data anywhere. You can choose to share with a coach or an athlete yourself: **plan files** and **progress files** (Macro plan → Share) are files saved on your computer that you send however you like. A progress file holds weekly summaries (running km planned and done, number of runs, longest run, time per intensity), your 30-minute tests, races and goals, your current fitness and your plan ahead. It holds **no** activity names, routes, heart-rate recordings or daily health data.

For the data we do receive (sections 4, 10 and 11), these services process it on our behalf, under their data processing terms (supporting Kinethos through Ko-fi is described in section 12):

| Service | What for | Where |
|---|---|---|
| Amazon Web Services (CloudFront, S3, SES, Lambda, Bedrock) | Website, downloads and update file; receiving feedback and privacy emails; the AI summary of feedback | EU (Ireland) for stored data; CloudFront serves files from locations worldwide |
| GoatCounter | Website visit counts, no cookies | EU (Finland, Germany) |
| Linear | The project's issue tracker, where feedback is filed (section 11) | Our workspace is in Linear's EU region; Linear's processing outside the EU is covered by the EU standard contractual clauses in its data processing agreement |

## 8. Deleting the data on your computer

Uninstalling the app leaves its data folder in place so a reinstall keeps your plan. To delete everything, remove the app's data folder (paths in section 2), or use **Settings → Start over**. Your data in Garmin Connect is not affected.

## 9. Future hosted version

A hosted web version with accounts may come later. It would have its own terms and privacy policy, published here **before** any data is collected. It would cover data hosting in the EU, deletion on request, and consent for Garmin data and any AI processing.

## 10. This website, downloads and update checks

- **Access logs.** The servers that deliver this website, the downloads and the update file (Amazon CloudFront) record each request: the page or file, the time, your IP address, your browser's user agent and the referring page. We use them only to count downloads per version, update checks per version and operating system, and page views, and to keep the service secure. The raw logs are stored in a private bucket in the EU (Ireland) and **deleted automatically after 90 days**; we keep only the counts.
- **Visitor statistics.** This website counts visits with [GoatCounter](https://www.goatcounter.com/help/privacy), hosted in the EU (Finland and Germany). It sets **no cookies**, stores no IP addresses or full user agents, and keeps only daily totals (pages, referrers, browser, operating system, country, screen size). The app itself never contacts GoatCounter.
- **Search.** We use Google Search Console to see how this website appears in Google's search results. It adds nothing to the website and collects nothing from your visit.

There is no advertising tracker, no Google Analytics and no cookie on this website.

**Why we may:** our legitimate interest in running a secure website and knowing how many people download and use Kinethos (GDPR Article 6(1)(f)).

## 11. Feedback

**Settings → Feedback** writes a bug report or an idea and opens your email app with it; Kinethos itself sends nothing. The report includes the app's version, your operating system and what you typed. Sending it is **entirely voluntary**: nothing happens until you send that email to feedback@kinethos-training.com yourself. **Please leave out health details**, and crop screenshots to the part that matters. Then:

- **Receiving.** The email is received by Amazon SES in the EU (Ireland) and stored, with your address and any screenshots, in a private bucket in Ireland. These raw emails are **deleted automatically after 90 days**.
- **AI summary.** An AI model (Anthropic's Claude, run on Amazon Bedrock in the EU) reads the report to write a title and a short summary, suggest which part of the app it concerns, spot duplicates, and **remove personal details** such as health information or other people's names. It is used only for that and makes no decision about you.
- **The project's tracker.** The title, the summary, your report with personal details removed and your screenshots are filed as an issue in Linear (see the table in section 7). **Your email address is not put in Linear.** Issues are kept as the record of why Kinethos changed, for as long as Kinethos is developed; if a screenshot or your report shows something you'd rather we didn't keep, ask and we remove it.
- **Writing back.** If you tick *Write back to me* (or simply email us), your address is kept in the private bucket in Ireland so we can thank you and tell you when the fix or idea ships. It is deleted once we've done that, and **at the latest 12 months after the issue is closed**. Untick it and we won't write back.

**Why we may:** our legitimate interest in handling the reports you choose to send and improving Kinethos (GDPR Article 6(1)(f)); for *Write back to me*, your consent (Article 6(1)(a)), which you can withdraw at any time by asking us.

## 12. Supporting Kinethos

Supporting Kinethos is optional and happens outside the app: the [support page](/support/) links to [Ko-fi](https://ko-fi.com). Ko-fi and its payment processors (Stripe or PayPal) handle the payment under their own privacy policies; we never see your card or bank details. Ko-fi shows us the name and message you choose to leave and the amount, which we keep in our Ko-fi account to thank you and for our accounts, for as long as the law requires us to keep accounting records. **Why we may:** your contribution (GDPR Article 6(1)(b)) and our legal obligations for accounting (Article 6(1)(c)).

## 13. Your rights

For the data we hold about you (sections 4, 10, 11 and 12) you can ask for **access** to it, its **correction** or **deletion**, to **restrict** its processing, to **object** to it, and to receive it in a portable format, and you can withdraw a consent at any time. Write to [privacy@kinethos-training.com](mailto:privacy@kinethos-training.com); we answer within one month. Access logs hold no name, so for those we may need the date and IP address concerned to find your requests.

If you think we handle your data wrongly, you can complain to the Luxembourg data protection authority, the **Commission nationale pour la protection des données** (CNPD, 15 Boulevard du Jazz, L-4370 Belvaux, [cnpd.public.lu](https://cnpd.public.lu/en/particuliers/faire-valoir/formulaire-plainte.html)), or to the authority where you live. We'd appreciate the chance to fix it first.

## 14. Changes to this policy

When Kinethos starts handling data differently, this page changes first and the date at the top is updated. Significant changes are also listed in the [changelog](/docs/changelog/).

## 15. Contact

Questions about this policy or your data: [privacy@kinethos-training.com](mailto:privacy@kinethos-training.com).
