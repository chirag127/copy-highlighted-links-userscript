---
type: Reference
description: Design decisions evident in the code and README.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
sources:
  - id: upstream
    resource: https://github.com/CraftedIntuition/copy-highlighted-links
    title: CraftedIntuition Copy Highlighted Links (as described in README.md; not re-checked)
---

# Decisions

- **Menu command, not context menu.** Userscripts cannot add native right-click items. The manager menu is used instead.
- **Duplicated collection logic.** Link collection matches `open-links-in-selection.user.js` and is copied, not shared. Managers have no reliable cross-script import.
- **Clipboard fallback chain.** `GM_setClipboard` first, since it avoids the gesture rule and works on `http://` pages.
- **Skip non-web schemes.** `javascript:`, `mailto:` and `tel:` are excluded. Hash anchors are not, because the check runs on the resolved `href`.
- **Plain-text URL detection.** Added beyond the upstream Chrome extension by CraftedIntuition[^upstream]. [GUESS] Upstream behavior is taken from README.md, not verified.

[^upstream]: https://github.com/CraftedIntuition/copy-highlighted-links
