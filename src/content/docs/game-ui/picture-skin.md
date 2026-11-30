---
title: "Picture skin"
description: Use your own pictures for the buttons and frames of your game, and give menu screens a background picture.
---

The picture skin lets you draw the buttons and frames of your game with your own pictures, instead of plain colors. You set it once, and every screen uses it. Each screen can then keep it, use its own pictures, or go back to its colors.

## Set the picture skin

1. In the **{ui.topBar.gameUI}** mode, click **{ui.gameUI.fontsColors}** in the list of screens.
2. Find the **{ui.gameUIInspector.skinTitle}** section.
3. Under **{ui.gameUIInspector.skinButton}**, click **{ui.gameUIInspector.choose_c7f937}** and pick a picture of the type {ui.assetTypes.uI}, or import a new one (it gets that type).
4. Under **{ui.gameUIInspector.skinPanel}**, do the same for frames.

![The Picture skin section of Fonts & colors, with a button picture and a frame picture, and the preview using them.](/novelworks-docs/screenshots/picture-skin-fonts-colors.png)

- **The button picture** is used by the buttons of the menus, the choices, the quick menu, the title screen and the other screens.
- **The frame picture** is used by the menus, the save slots, the notices, and the dialogue box when it uses a color.

With no picture, buttons use the button style and colors, and frames use their colors, as before.

### The button under the pointer

Once a button picture is chosen, a second field appears: **{ui.gameUIInspector.skinButtonHover}**. It is optional. Pick a second picture here, for example a brighter version of the button. The game shows it when the pointer is over a button, and when a player reaches the button with the keyboard. Without it, the button keeps the same picture.

### Corners that keep their size

Buttons and frames come in many sizes. To keep your picture from looking squashed, leave **{ui.gameUIInspector.skinKeepCorners}** on (it is on by default): the corners keep their size, and only the edges and the middle stretch.

- **{ui.gameUIInspector.skinCornerSize}**: how much of your picture counts as a corner, from 1 to 50 % of the picture (25 % by default). Set it so each corner holds your whole ornament or rounded edge.
- Turn the switch off, and the whole picture stretches to the size of each button or frame.

A picture with a plain middle and decorated corners works best. Transparent parts of the picture stay transparent.

## Each screen: its own pictures or its colors

The screens with buttons or frames have a **{ui.gameUIInspector.skinChoiceButtons}** choice, and some a **{ui.gameUIInspector.skinChoiceFrame}** choice. Each has three options:

- **{ui.gameUIInspector.skinGeneral}** (the default): the picture set in **{ui.gameUI.fontsColors}**. If there is none yet, the screen uses its colors.
- **{ui.gameUIInspector.skinOwn}**: a picture for this screen only. Pick it in the fields that appear. They work like the ones in **{ui.gameUI.fontsColors}**: a picture under the pointer for buttons, and the corner settings.

- **{ui.gameUIInspector.skinNone}**: no picture on this screen. It uses the colors set below.

| Screen | Buttons | Frame |
|---|---|---|
| {ui.gameUI.titleScreen} | yes | |
| {ui.gameUI.choices} | yes | |
| {ui.gameUI.pauseMenu} | yes | yes |
| {ui.gameUI.saveLoad} | yes | yes (the slots) |
| {ui.gameUI.history} | yes | |
| {ui.gameUI.options} | yes | |
| {ui.quickMenu.title} | yes | |
| {ui.gameUI.inventory} | yes | yes |
| {ui.gameUI.mapButton} | yes | |
| {ui.gameUI.notices} | | yes |
| {ui.gameUI.contentWarning} | yes | |
| {ui.gameUI.credits} | yes | |
| {ui.gameUI.chapters} | yes | |

If you choose **{ui.gameUIInspector.skinOwn}** but do not pick a picture yet, the screen does not change.

![The Pause menu screen: its buttons and its frame use the general skin, and the right panel shows the three choices.](/novelworks-docs/screenshots/picture-skin-pause-menu.png)

### The dialogue box

When the dialogue box uses a **{ui.gameUIInspector.color}** background and **{ui.gameUI.fontsColors}** has a frame picture, the box uses that frame picture. Its background section then offers **{ui.gameUIInspector.skinGeneral}** or **{ui.gameUIInspector.skinNone}**. When the box uses its own **{ui.gameUIInspector.image}**, that image wins. See [Dialogue box](/novelworks-docs/game-ui/dialogue-box/).

## A background picture for menu screens

These screens can have a **{ui.gameUIInspector.skinBackground}**: {ui.gameUI.saveLoad}, {ui.gameUI.history}, {ui.gameUI.options}, {ui.gameUI.theEnd}, {ui.gameUI.contentWarning}, {ui.gameUI.credits} and {ui.gameUI.chapters}.

Pick a background or a UI picture. It covers the whole screen, over the background color and under the buttons and text. If the picture does not have the shape of the screen, its edges are cut off. Without a picture, the screen shows its background color.

The title screen has its own background setting. See [Title screen](/novelworks-docs/game-ui/title-screen/).

## Special cases and limits

- **Older projects** look exactly the same: a project with no picture skin keeps its colors everywhere.
- **High contrast.** A player who turns on {rt.optionsScreen.highContrast} in the game's options sees no skin pictures and no background pictures: buttons and frames get a white outline instead, so everything stays easy to see. See [Options and accessibility](/novelworks-docs/player/options-and-accessibility/).
- **Deleting a picture.** If you delete a picture the skin uses, it is taken off. A screen that had it as its own picture follows the general skin again.
- **Export.** The skin pictures and background pictures go into your exported game.
- **Templates.** A template can keep your picture skin and your background pictures, with the pictures themselves. See [Templates](/novelworks-docs/game-ui/templates/).

## Related pages

- [Fonts and colors](/novelworks-docs/game-ui/fonts-and-colors/)
- [Game UI overview](/novelworks-docs/game-ui/game-ui-editor/)
- [Templates](/novelworks-docs/game-ui/templates/)
