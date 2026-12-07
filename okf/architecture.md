---
type: Architecture
description: How the userscript captures stream variants and plays them.
tags: [userscript, tiktok, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `tiktok-compression-bypass.user.js` (v1.1.0). It runs at `document-start`, `@grant none`, `@noframes`, on `https://www.tiktok.com/*`.

## Capture

- `record(url)` keeps URLs containing `/aweme/v1/play/` in a `Map` keyed by the `file_id` query param.
- `window.fetch` and `XMLHttpRequest.prototype.open` are wrapped to call `record`.
- `seed()` scans `performance.getEntriesByType("resource")` and the current `<video>` `currentSrc`.

## Playback

- `apply(url)` creates `#ttcb-ov`, a fixed overlay `<video>` sized to the original player. It copies mute, volume and current time, then hides the original.
- Scroll and resize listeners keep the overlay aligned.
- `restore()` removes the overlay and unhides the original.

## UI

- `#ttcb-chip` "HQ" button, bottom left. Alt+Q also toggles the panel, except when focus is in an input or textarea.
- Panel lists variants (label = `ratio` param plus last 10 chars of id), with Rescan, Restore and close buttons, and a log of the last 25 messages. The header is draggable.
