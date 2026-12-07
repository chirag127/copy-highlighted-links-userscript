---
type: Architecture
description: Structure and data flow of copy-highlighted-links.user.js.
tags: [userscript, architecture, clipboard]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `copy-highlighted-links.user.js`. It runs on all pages (`@match *://*/*`, `@run-at document-end`).

## Flow

1. `GM_registerMenuCommand('Copy highlighted links', run, { accessKey: 'c' })` registers the menu item.
2. `run()` calls `collectLinksFromSelection()`.
3. Collection uses a `Set`, which removes exact string duplicates only (plain-text `https://example.com` and resolved href `https://example.com/` both survive):
   - Plain-text URLs from `selection.toString()` matched by `URL_RE`. Bare `www.` gets `https://` prepended.
   - The next two steps are skipped when focus is in a textarea or text input; only plain-text matching does.
   - `<a href>` elements that intersect each range.
   - Ancestors of range start and end, to catch selections inside one link.
   - `javascript:`, `mailto:` and `tel:` hrefs are skipped. The check tests the resolved `a.href`, so `#hash` anchors become full URLs and are copied.
4. `writeClipboard()` tries `GM_setClipboard`, then `navigator.clipboard.writeText`, then a hidden textarea with `document.execCommand('copy')`.
5. `toast()` shows a fixed DOM message for 2500 ms, then fades and removes it 300 ms later, with the count or an error.

`window.__copyHighlightedLinks` exposes `run` as a global.
