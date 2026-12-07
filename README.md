> Maintained in [chirag127/copy-highlighted-links-userscript](https://github.com/chirag127/copy-highlighted-links-userscript). [Install](https://raw.githubusercontent.com/chirag127/copy-highlighted-links-userscript/main/copy-highlighted-links.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# copy-highlighted-links

[⭐ Star this Repo ⭐](https://github.com/chirag127/copy-highlighted-links-userscript)

Select any text on a page that contains links → trigger the Tampermonkey menu → every URL in the selection is copied to your clipboard, one per line.

> Userscript replacement for the open-source [Copy Highlighted Links](https://github.com/CraftedIntuition/copy-highlighted-links) Chrome extension by CraftedIntuition (CWS ID `bicbefnmikccjbindlnjbollkinbnhhp`). Same core behavior, plus plain-text URL detection (matches `http://`, `https://`, and bare `www.*` strings inside the selected text).

## Install

[Click here to install in Tampermonkey / Violentmonkey / ScriptCat](https://raw.githubusercontent.com/chirag127/copy-highlighted-links-userscript/main/copy-highlighted-links.user.js)

Managers check `@updateURL` and install an update only when `@version` is bumped. [LIKELY] Check timing depends on the manager.

## Usage

1. Select (highlight) any text on a webpage that contains links — anchor tags AND/OR plain-text URLs
2. Click the Tampermonkey/Violentmonkey/ScriptCat puzzle-piece icon → **Copy highlighted links**
3. URLs are now on your clipboard, one per line
4. Toast confirms the count (e.g. `Copied 5 links to clipboard`)

The menu command sets access key `c`, which works only while the manager's menu is open. [GUESS] Some managers may let you bind a global hotkey to a menu command; this is not verified.

## Honest difference from the original Chrome extension

The original lives in the browser's **right-click context menu** (`contexts: ["selection"]`). Userscripts cannot add native right-click menu items — that's a Chromium security boundary, not a script-engine limitation. So this userscript surfaces through the Tampermonkey extension menu (puzzle-piece icon → script name) instead. Same one-click experience, just a different click target.

**Workarounds for right-click feel:**
- **Access key** — open the manager menu, then press `c` (the script sets `accessKey: 'c'`). [GUESS] A true global hotkey depends on manager support and is not verified.
- **Tampermonkey's "Show this script's menu in the page context menu"** — Tampermonkey *can* surface its commands in the page's right-click menu on some Chromium versions; [GUESS] the setting name and location are not verified against Tampermonkey docs. Mileage varies by browser.

## Features

| | Upstream extension | This userscript |
|---|---|---|
| Copy `<a href>` from selection | ✅ | ✅ |
| Copy plain-text URLs (`https://...`, `www....`) from selection | ❌ | ✅ |
| Skip `javascript:`, `mailto:`, `tel:` anchors (same-page `#hash` links are still copied as full URLs) | [GUESS] not checked | ✅ |
| Handle multi-range selections | ❌ | ✅ |
| Handle selection entirely *inside* an `<a>` | ⚠️ partial | ✅ |
| Works on `http://` (non-secure) pages | ⚠️ depends on Clipboard API | ✅ (`GM_setClipboard` tried first; `navigator.clipboard` and `execCommand` are fallbacks) |
| Toast feedback | ✅ (chrome.notifications) | ✅ (DOM toast) |
| Cross-browser (Firefox/Safari) | ❌ Chromium-only | ✅ Tampermonkey-supported browsers |

[GUESS] The upstream column is taken from earlier notes and has not been re-checked against the upstream source. The userscript column was checked against `copy-highlighted-links.user.js` on 2026-12-07.

## Compatibility

| Manager | Status |
|---|---|
| Tampermonkey (Chrome/Edge/Firefox/Safari) | ✅ |
| Violentmonkey (Chrome/Firefox) | ✅ |
| ScriptCat (Chrome/Edge) | ✅ |
| Greasemonkey 4+ (Firefox legacy) | ⚠️ — uses `GM_*` not `GM.*`. The menu is registered only when `GM_registerMenuCommand` exists, so without it there is no menu entry. [LIKELY] Porting needs both `GM.setClipboard` and `GM.registerMenuCommand`. |

[GUESS] The ✅ rows have not been tested in each manager; they assume support for `GM_registerMenuCommand` and `GM_setClipboard`.

## Privacy

The script reads `<a href>` elements and rendered text inside your current page's selection. Nothing leaves your machine. No network requests, no telemetry, no analytics.

## License

MIT. See [LICENSE](LICENSE).

## Development

There is no build step, package manager or test suite. The script is a single file.

- Syntax check: `node --check copy-highlighted-links.user.js` (prints nothing and exits 0 when healthy).
- Manual test: install the script, select text with links on any page, run the menu command, paste the clipboard.
- Devtools: `window.__copyHighlightedLinks()` runs the same action from the page console. [GUESS] This global may not be visible from the page context under sandboxed managers.

## Configuration

There are no settings. The menu command uses access key `c`. Bump `@version` in the metadata block so managers pick up updates.

## Project layout

- `copy-highlighted-links.user.js`: the userscript (metadata block and code).
- `okf/`: OKF v0.3 knowledge bundle.
- `LICENSE`: MIT license.
