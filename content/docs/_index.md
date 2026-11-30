---
title: Documentation
toc: false
---

Kinethos is a **local-first desktop app for macro training planning**: it turns your Garmin training history and long-term goals into a multi-year plan of training blocks, the weeks inside them, and structured sessions, and checks every change with rules you can read.

{{< cards >}}
  {{< card link="getting-started/" title="Getting started" subtitle="Install, import, first plan" >}}
  {{< card link="features/" title="Features" subtitle="Where I stand · Macro plan · Season · Week · Fitness · Garmin" >}}
  {{< card link="training-model/" title="Training model" subtitle="Load, fitness, VDOT paces, weekly patterns" >}}
  {{< card link="methods/" title="Methods & research" subtitle="Every number and check, its evidence level and verified sources" >}}
  {{< card link="checks/" title="Checks" subtitle="Every rule and threshold, and why" >}}
  {{< card link="architecture/" title="Architecture" subtitle="Tauri, TypeScript, Rust, SQLite; tests" >}}
  {{< card link="decisions/" title="Decision log" subtitle="Every product and design decision, with its reasoning" >}}
  {{< card link="roadmap/" title="Roadmap" subtitle="What's done, what's next" >}}
{{< /cards >}}

## In one picture

```mermaid
flowchart LR
  S[Garmin Connect] --> I[Sync]
  I --> W[Where I stand<br/>fitness · volume · VDOT]
  G[Races & goals] --> M[Macro plan<br/>blocks on a timeline]
  W --> M
  M --> SE[Season<br/>planned vs actual]
  M --> WK[Week<br/>structured sessions]
  T[30′ tests · race results] --> W
  WK --> F[Garmin FIT workouts]
  C{{Checks}} -.-> M
  C -.-> SE
  C -.-> WK
```
