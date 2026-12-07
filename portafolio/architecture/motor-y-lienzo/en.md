---
id: QWDlg2A8vYDvl1MCZzcF
title: Coordinate engine and canvas
excerpt: How the code is organized, how minutes are projected to pixels, and what is implemented and what is not.
status: draft
order: 1
tags: [arquitectura, rust, egui]
---

## Modules

The code lives in `src/` and is split by responsibility. The engine does not depend on the interface, so it is tested
separately in `tests/`.

```mermaid
flowchart LR
  app[app.rs<br/>state and top bar] --> canvas[ui/canvas<br/>grid, camera, drawing]
  app --> vp[viewports<br/>options, editing, export]
  canvas --> engine[engine<br/>coordinates, LOD, overlaps]
  canvas --> model[model<br/>activity, range, agenda]
  vp --> export[export<br/>PDF, SVG, framing]
  export --> engine
  export --> model
  app --> config[config<br/>settings and theme]
```

## Coordinate space

The X axis splits the usable width into seven equal columns (Monday to Sunday). The Y axis uses the minutes of the day
as a real number in `[0, 1440)`, with no 15, 30 or 60 minute cells. `TimelineTransform` stores the visible origin
minute and the vertical scale factor `sy` (pixels per minute), and uses them to convert minutes to position and height.

## Level of detail and overlaps

The height of an activity in pixels decides what is drawn: bar and time (LOD 0), title, time and place (LOD 1), or the
full detail with notes, tasks and links (LOD 2). Activities that coincide on the same day are sorted by start time and
split into lanes; each one gets its lane and the total number of lanes in its group.

## Windows

The agenda and the options use native windows (eframe viewports). Editing an activity is a dialog. Export
computes the automatic 16:9 framing (`ExportFraming`): from the first to the last activity, plus 30 minutes.

## Status

- Implemented: canvas with zoom and scrolling, zoom-out limit, F11, LOD, lanes, editing, PDF and SVG export, and tests
  for coordinates, LOD, overlaps and export.
- Not implemented: saving the agenda to disk. Activities live in memory and the app starts from a sample week.
- Maintenance pending: egui/eframe 0.29 and rfd 0.15 are behind their latest versions.
