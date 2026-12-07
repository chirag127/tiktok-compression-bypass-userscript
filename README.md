> Maintained in [chirag127/tiktok-compression-bypass-userscript](https://github.com/chirag127/tiktok-compression-bypass-userscript). [Install](https://raw.githubusercontent.com/chirag127/tiktok-compression-bypass-userscript/main/tiktok-compression-bypass.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# TikTok Compression Bypass

Swaps the re-encoded stream for the highest-bitrate source TikTok already shipped to the page.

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
- Live streams usually expose one source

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
- `AGENTS.md` - agent rules.
- `okf/` - knowledge bundle.
