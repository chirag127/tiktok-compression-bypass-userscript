# tiktok-compression-bypass

Single-file userscript. `tiktok-compression-bypass.user.js` at repo root IS the product. No build, no deps.

## Method

Captures stream URLs from performance entries and the page fetch/XHR paths. The selected URL plays in a separate video overlay aligned with the original player; restore removes that overlay and restores the original visibility. Do not revert to assigning the original player source: the page player takes control of it.

## Rules

- One file. Bump @version, keep @updateURL/@downloadURL on raw main.
- Preserve review before account changes: dry run, then one confirmation, then execution. Read-only capture/export and playback controls are not evidence of an account-write confirmation gate.
- Keep work bounded and preserve pacing where requests or account writes are involved. Never fire shortcuts while typing. Open tool interfaces only on explicit user action.

## Install docs

https://github.com/chirag127/userscript-install-guide - link it, never duplicate install steps.

## Test

Install only through the normal approval flow when separately authorized. Check the documented action on a matching page and inspect console errors; do not perform account changes merely to test documentation.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check tiktok-compression-bypass.user.js` from this repository. This checks syntax, not installed or live-site behavior.
