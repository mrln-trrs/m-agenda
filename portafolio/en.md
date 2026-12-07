---
id: dV87AgBMP0ywj7KVOWf6
title: M-Agenda — desktop weekly planner in Rust with a vector canvas and zoom
excerpt: Desktop weekly planner with a continuous vector canvas, zoom-based level of detail and 16:9 export to PDF and SVG. Experimental status.
status: draft
name: M-Agenda
summary: Desktop weekly planner in Rust, with a continuous vector canvas, level-of-detail zoom and 16:9 export.
projectStatus: active
stack: [Rust, egui, eframe, printpdf, chrono, serde]
repoUrl: https://github.com/mrln-trrs/m-agenda
startedAt: 2026-09-04
sections: [architecture, decisions]
---

A planner with fixed cells forces you to round the time. **M-Agenda** (Chronovex) draws the week on a continuous
canvas: the seven days on the X axis and the minutes of the day on the Y axis, as a real value. As you zoom in or out,
each activity shows more or less detail.

The project is **experimental** (v0.2.0). The interface, the coordinate engine and the exporters work and have tests.
The agenda is not yet saved to disk: activities are lost when the application closes.

- **Canvas:** continuous minutes, adaptive grid and simultaneous activities split into lanes.
- **Zoom:** three levels of detail (LOD 0, 1 and 2) with a ±3 px hysteresis to avoid flicker.
- **Export:** vector PDF with `printpdf` and a 1920×1080 SVG, with automatic 16:9 framing.
- **Windows:** agenda and options in native eframe windows; activities are edited in a dialog.
- **Tests:** coordinates, LOD, overlaps and vector export. No continuous integration.
