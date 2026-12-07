---
id: MNrgNxCDPQhT9lbsomQm
title: Level of detail with hysteresis
excerpt: Three levels of detail based on pixel height, with a ±3 px band when switching levels.
status: draft
order: 1
tags: [decisión, zoom, interfaz]
---

## Context

A 30-minute activity is a few pixels tall when zoomed out and many when zoomed in. Always drawing the same content would
hide data or crowd it.

## Decision

Content depends on pixel height: under 38 px is LOD 0, 38 to 85 px is LOD 1 and 85 px or more is LOD 2. When switching
level, the threshold must be crossed by 3 px, depending on the previous level.

## Consequences

- When zooming at a threshold, the card does not change content on every frame.
- The thresholds are constants in the code (`src/engine/lod.rs`); the user cannot adjust them.
- `from_height_with_hysteresis` takes the previous level as an optional parameter.
