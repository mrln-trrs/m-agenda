---
id: wS6i3VImCN9Bgl0c7bef
title: Vector 16:9 export with automatic framing
excerpt: PDF and SVG with no raster images, on a 16:9 sheet that covers only the hours with activity.
status: draft
order: 2
tags: [decisión, exportación, pdf, svg]
---

## Context

The agenda must be shareable or printable without losing sharpness. A full 24-hour day leaves a lot of empty space if
activities only happen in the afternoon.

## Decision

Export goes to a single-page 16:9 sheet, vectors only. The PDF uses `printpdf` with standard Helvetica; the SVG is
1920×1080 and is clipped to the visible area. Framing runs from the first to the last activity of the week, with a
30-minute margin and a minimum range of one hour.

## Consequences

- Output is sharp at any size and embeds no images.
- Standard Helvetica means no custom fonts are embedded.
- Version 0.2.0 migrated to `printpdf` 0.13, which closed a `lopdf` security advisory. Text is trimmed by characters,
  not bytes, so titles with accents cannot cause a panic.
- A test writes the PDF to disk and checks the `%PDF` header, the size and the font.
