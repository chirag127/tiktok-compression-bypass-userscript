---
type: Architecture
description: How the userscript captures stream variants and plays them.
tags: [userscript, tiktok, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `tiktok-compression-bypass.user.js` (v1.1.0). It runs at `document-start`, `@grant none`, `@noframes`, on `https://www.tiktok.com/*`.

## Capture

- `record(url)` keeps URLs containing `/aweme/v1/play/` in a session-wide `Map` (`seen`) keyed by the `file_id` query param. It is never cleared, so variants from every video watched in the SPA session accumulate.
- `window.fetch` and `XMLHttpRequest.prototype.open` are wrapped to call `record`.
- `seed()` scans `performance.getEntriesByType("resource")` and the current `<video>` `currentSrc`.

## Playback

- `apply(url)` creates `#ttcb-ov`, a fixed overlay `<video>` sized to the original player. It copies mute, volume and current time, then sets `visibility:hidden` on the original. The original is not paused, so it likely keeps playing (and decoding, with sound if unmuted) underneath [LIKELY]. The overlay is not tied to a video: after the feed or route moves on, it stays and keeps playing the old stream.
- Scroll and resize listeners (added in `overlay()`) keep the overlay aligned. `restore()` never removes them, so each restore-then-Use cycle adds another pair.
- `restore()` removes the overlay and unhides the original.

## UI

- `#ttcb-chip` "HQ" button, bottom left. Alt+Q also toggles the panel, except when focus is in an input or textarea. Gotcha: the guard misses contenteditable fields (such as the comment box), breaking the no-shortcuts-while-typing rule, and reading `document.activeElement.tagName` throws if `activeElement` is null.
- Panel lists variants (label = `ratio` param plus last 10 chars of id), with Rescan, Restore and close buttons, and a log showing the last 25 messages (the buffer keeps 100). The header is draggable.
