---
title: Notices (notifications)
description: "The short messages like \"You got: Key\", and how long they stay."
---

**{ui.gameUI.notices}** are short messages like "You got: Key". They need the [Inventory feature](/novelworks-docs/features/inventory/) to appear for items. The page says so when the feature is off.

## What you can change

- **{ui.gameUIInspector.position}**: top (default), center or bottom.
- **{ui.gameUIInspector.backgroundColor}**: "{tx.gameUIInspector.sameAsTheDialogueBox}" by default.
- **{ui.gameUIInspector.textColor}**: "{tx.gameUIInspector.sameAsTheTextColor}" by default.
- **{ui.gameUIInspector.skinChoiceFrame}**: by default, the frame picture set in {ui.gameUI.fontsColors}, if any. You can give the notices their own picture, or keep their colors. See [Picture skin](/novelworks-docs/game-ui/picture-skin/).
- **{ui.gameUIInspector.shownFor}**: how long "You got: …" and "You lost: …" stay on screen, 1 to 10 seconds (default 2.5).

## What they say

- "You got: Key" and "You lost: Key";
- for a stackable item that changes by more than one: "3 × Coin".

One notice is shown for all the items that change together. The same box also shows small system messages, for example "{tx.game.quickSaved}".
