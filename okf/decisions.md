---
type: Reference
description: Design decisions recorded in the code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Capture requests, not page data. The code comment says TikTok no longer hydrates `__UNIVERSAL_DATA_FOR_REHYDRATION__` on watch pages, so no bitrate table is available.
- Use an overlay video. Setting `src` on TikTok's own `<video>` leaves it in `NETWORK_NO_SOURCE`, per the code comment. AGENTS.md says not to revert this.
- Chip on the left. TikTok's own buttons use the right edge.
- One file, bump `@version`, keep `@updateURL`/`@downloadURL` on raw main (AGENTS.md).
- Why a second identical `.user.js` file exists is not documented. [GUESS] It matches the repo name for an older install URL.
