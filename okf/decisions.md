---
type: Reference
description: Design decisions evident in the code and README.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Menu command, not context menu.** Userscripts cannot add native right-click items. The manager menu is used instead.
- **Duplicated collection logic.** Link collection matches `open-links-in-selection.user.js` and is copied, not shared. Managers have no reliable cross-script import.
- **Clipboard fallback chain.** `GM_setClipboard` first, since it avoids the gesture rule and works on `http://` pages.
- **Skip non-web schemes.** `javascript:`, `mailto:`, `tel:` and hash anchors are excluded.
- **Plain-text URL detection.** Added beyond the upstream Chrome extension by CraftedIntuition.
