---
title: Brand
weight: 8
---

How Kinethos looks, and why. The values live in one file in the app's code (`brand/tokens.json`), which generates both the app's styles and this website's.

## The idea

Kinethos is *kinesis* (movement) and *ethos* (character, habit): training as character built over years. The look is an **instrument**: calm, exact, data first. Dark by default, one brand colour, numbers in a monospaced face, nothing that shouts.

## The mark

<div style="display:flex;flex-wrap:wrap;gap:24px;align-items:center;margin:16px 0">
  <div style="background:#090D11;border-radius:8px;padding:20px"><img src="/logo-dark.svg" alt="Primary mark" width="120" height="120"></div>
  <div style="background:#090D11;border-radius:8px;padding:20px"><img src="/brand-mark-6c.svg" alt="Secondary mark" width="120" height="120"></div>
  <div style="background:#090D11;border-radius:8px;padding:20px"><img src="/brand-mark-small.svg" alt="Small mark" width="48" height="48"></div>
</div>

- **Primary mark: successive summits.** A past climb, the next one, and the goal with a snow cap, joined by a measured, rising trend. Each season a bigger mountain. Used for the app icon, this website and documents.
- **Secondary mark: built from weeks.** The same three climbs drawn as weekly training volume, rising through a build and dropping for the taper. Used where the data shows: loading, syncing, empty charts. The two marks resolve into each other while Kinethos loads.
- **Small sizes:** under 32 px both become two summits on a line.
- **Races in the app** are summits too: the A race filled with a snow cap, a B race outlined, a C race small, a date to be confirmed dashed.

Keep clear space of a quarter of the mark's width around it; don't recolour, rotate or outline it.

## Colour

| Name | Hex | Role |
|---|---|---|
| Night | `#090D11` | ground (dark) |
| Slate | `#0F151B` | surfaces |
| Ridge | `#1F2932` | lines |
| Mist | `#8C9AA6` | secondary text |
| Snow | `#E6EDF2` | text |
| **Glacier deep** | `#2F8FD0` | brand, actions, the goal |
| **Ice cap** | `#E9F6FD` | highlight, the summit |
| Ink | `#071017` | text on glacier deep |

In the light theme the brand blue darkens to `#1F74B0` (white text on it). Brand colours are for the interface only. Charts use a separate **data palette** (blue, orange, aqua, violet, green), checked for colour blindness and contrast in both themes. Text never takes a data colour.

## Type

- **Inter Tight** for headings and the wordmark, set in capitals with wide spacing: KINETHOS.
- **Inter** for text.
- **JetBrains Mono** for numbers: paces, times, distances, loads.

All three are open fonts (SIL Open Font License), bundled with the app and served from this site; nothing is fetched from a font service.

## Voice

Plain, specific and honest. Every number says where it comes from and how strong the evidence is; rules of thumb are called rules of thumb. No hype, no streaks, no badges: Kinethos is a planning instrument, not a motivation app.
