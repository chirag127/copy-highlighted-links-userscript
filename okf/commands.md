---
type: Playbook
description: Checks and manual tests for the userscript.
tags: [userscript, commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package.json, build or automated tests exist.

## Syntax check

```sh
node --check copy-highlighted-links.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Manual test

1. Install the raw script URL in Tampermonkey, Violentmonkey or ScriptCat.
2. Select text with links and choose **Copy highlighted links** from the manager menu.
3. Healthy result: toast `Copied N links to clipboard` (`Copied 1 link to clipboard` for one), and the clipboard holds one URL per line.
4. With no links selected (or a collapsed selection), the toast reads `No links found in selection`.
5. If every clipboard method fails, the toast reads `Clipboard copy failed (page may block clipboard access)` and the URLs are logged with `console.warn`. Checked against the code 2026-12-07.
