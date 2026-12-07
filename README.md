> Maintained in [chirag127/tiktok-compression-bypass-userscript](https://github.com/chirag127/tiktok-compression-bypass-userscript). [Install](https://raw.githubusercontent.com/chirag127/tiktok-compression-bypass-userscript/main/tiktok-compression-bypass.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# TikTok Compression Bypass

Lists the `/aweme/v1/play/` stream variants TikTok already requested on the page and lets you play one of them in place of the default stream. The list shows each variant's `ratio` param and the end of its `file_id`; it does not rank by bitrate, so you pick the source yourself.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/tiktok-compression-bypass-userscript/main/tiktok-compression-bypass.user.js
```

## Usage

Open a video, press the HQ chip (Alt+Q), pick a source from the list. Nothing is downloaded.

## Limits

- Only offers encodes the page already received
- Switching restarts the buffer
- The variant list is never cleared: sources from every video watched in the session pile up in one list
- The overlay stays over the player after the feed or route moves to another video, and keeps playing the old stream; press Restore
- TikTok's own `<video>` is only hidden (`visibility:hidden`), not paused, so it likely keeps playing underneath, with sound if unmuted [LIKELY]
- Only `/aweme/v1/play/` requests are captured; LIVE pages use other stream endpoints and probably show no sources [GUESS]
- Alt+Q is skipped only in input and textarea fields, not in contenteditable fields such as the comment box

## Risk

Gray: playback only, no re-hosting.

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).

## How it works

The script records every `/aweme/v1/play/` request the page makes (fetch, XHR and the performance buffer), keyed by `file_id`. Pressing "Use" plays that URL in an overlay `<video>` laid over TikTok's player. "Restore" removes the overlay.

## Configuration

None. There are no settings. The hotkey (Alt+Q) and match pattern (`https://www.tiktok.com/*`) are fixed in the script header and code.

## Test

```
node --check tiktok-compression-bypass.user.js
```

This checks syntax only. Live behavior needs a manual check on a TikTok video page.

## Layout

- `tiktok-compression-bypass.user.js` - the userscript (the product).
- `tiktok-compression-bypass-userscript.user.js` - byte-identical copy of the same script.
- `LICENSE` - MIT license.
- `AGENTS.md` - agent rules.
- `okf/` - knowledge bundle.
