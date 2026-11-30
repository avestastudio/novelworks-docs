---
title: Inventory screen
description: The Inventory button and the panel of items.
---

The **{ui.gameUI.inventory}** screen is the button players use to open their items, and the panel that lists them. It needs the [Inventory feature](/novelworks-docs/features/inventory/). When the feature is off, the page says so and offers to open Features.

## The button

- **{ui.gameUIInspector.label}**: the text of the button, the title of the panel and the name of the pause-menu entry. Default "Inventory".
- **{ui.gameUIInspector.cornerOfTheScreen}**: top left, top right (default), bottom left or bottom right.
- **{ui.gameUIInspector.buttonStyle}**: "{tx.gameUIInspector.sameAsFontsColors}" by default.

The button is hidden on the title screen, the end screen and while paused.

## Panel and button colors

These two colors paint **both the panel and the button**:

- **{ui.gameUIInspector.panelColor}**: "{tx.gameUIInspector.sameAsTheDialogueBox}" by default (with "{tx.gameUIInspector.text}" button style, the button has no background).
- **{ui.gameUIInspector.textColor}**: "{tx.gameUIInspector.sameAsTheTextColor}" by default.

The button and the panel can also use pictures instead of colors: **{ui.gameUIInspector.skinChoiceButtons}** and **{ui.gameUIInspector.skinChoiceFrame}**. By default they use the pictures set in {ui.gameUI.fontsColors}, if any. See [Picture skin](/novelworks-docs/game-ui/picture-skin/).

## What players get

Players open it with the button, the pause menu or the **I** key. It is a panel in the middle of the game with a grid of the items they own: a picture, the name, and for stackable items a count such as "×3". Selecting an item shows its description (or its name if it has none). It says "Nothing here yet." when empty. Esc, **I**, the × button or a click outside closes it. The story is paused while it is open.
