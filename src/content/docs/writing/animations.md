---
title: "Animations: PNG sequences and Live2D"
description: Turn a folder of numbered PNG pictures from Live2D or any animation software into one animated picture, or import a GIF or animated WebP as it is.
---

An animated character, a flickering fire, a blinking sign: if your animation software can save your animation as pictures, NovelWorks can play it. The animation button in the **{ui.leftPanel.assets}** tab turns a folder of numbered PNG pictures (a "PNG sequence") into **one animated picture**. In your game it plays in a loop, like a GIF, and you use it like any other picture.

- The quality stays the same: the pictures are not compressed again.
- Transparency is kept, so a character keeps a see-through background around them.
- You can use it as a character's expression, a background, a CG or a prop.

NovelWorks does not open the project files of animation software (a Live2D model, for example). You first export your animation from that software as pictures, then bring the pictures into NovelWorks.

## Export a PNG sequence from your animation software

Live2D Cubism Editor, Spine and most animation programs can export an animation as a series of PNG pictures, one per frame. Each program does it in its own way: look for "export" and "PNG sequence" (or "image sequence") in its help. What NovelWorks needs:

- **PNG pictures**, one per frame, all in **one folder**. Put nothing else in that folder: every PNG file in it becomes a frame.
- **Numbered names**, such as `frame_001.png`, `frame_002.png`… NovelWorks plays them in the order of their numbers, so `frame_2` comes before `frame_10`.
- **The same size and format for every picture.** Export them all at once, with the same settings.
- **A transparent background** if the animation goes over something else, such as a character over a background.
- Note the speed of your animation (the number of pictures per second). NovelWorks asks for it.

Your software may also export a video. A video can be a character's expression too, as a WebM with a transparent background: see [Cinematics and characters in video](/novelworks-docs/writing/cinematics-and-video/).

## Import the animation

1. Open the **{ui.leftPanel.assets}** tab, on the left.
2. Click the small clapperboard button next to **{ui.assetsTab.import}**. Its tooltip says "{tx.assetsTab.importAnimationHelp}".
3. Choose what to import:
   - **On a Mac**, choose the folder of pictures.
   - **On Windows**, choose **one of the pictures** of the folder. NovelWorks takes the whole folder when the name of the picture ends with a number and another PNG of the folder has the same name with another number (`Breathing_001.png`, `Breathing_002.png`).
4. A window shows the name of the folder, the number of pictures and their size, and asks how fast the animation should play. Click the speed set in your animation software: **24**, **30** or **60** pictures per second. 30 is the usual choice. **{ui.animationImport.cancel}** stops here.
5. The editor says "{tx.animationImport.preparing}" while it makes the animated picture. This can take a little while for a long animation. One animation is made at a time.
6. The usual import window opens, with the type set to **{ui.assetTypes.characterSprite}**. Check the name and the type (change it to **{ui.assetTypes.background}** or **{ui.assetTypes.prop}** if you wish), then confirm. See [Images](/novelworks-docs/writing/assets/).

![The window that asks how fast the animation should play, with the three speeds.](/novelworks-docs/screenshots/animation-import-speed.png)

The new picture takes the name of the folder. It is an animated PNG file that loops forever.

## Use the animation

The animation is now a picture of your project, like the others:

- **As an expression**: add it to a character with **{ui.characterInspector.addExpression}**. See [Characters and expressions](/novelworks-docs/writing/characters/).
- **As a background**: choose it in the background picker of a moment. See [Staging a scene](/novelworks-docs/writing/staging/).
- **As a prop** of an exploration moment. See [Exploration](/novelworks-docs/features/exploration/).

## GIF, WebP and animated PNG files

You do not need the animation button for files that are already animated. **Animated GIF, WebP and PNG files** are imported as they are, with **{ui.assetsTab.import}** or by dropping them on the window. They move in the game.

If you choose one of these files with the animation button, NovelWorks imports it as it is too. A PNG that is not part of a numbered sequence is imported as a single picture.

## Limits

- At least **2 pictures**, and at most **1,000**.
- At most **50 MB** for all the pictures together, and for the animated picture.
- Only PNG pictures can make a sequence. Files whose name starts with a dot are ignored.
- The animation always loops. It has no sound.

## Messages

| Message | What to do |
|---|---|
| "{tx.animationImport.tooFewFrames}" | Choose a folder that holds at least 2 PNG pictures with numbered names. |
| "{tx.animationImport.differentFrames}" | Export all the pictures again in one go, with the same size and settings. |
| A message that a picture "can't be read as a PNG picture", with its name. | That file is damaged, or it is not a real PNG, or it is already an animated PNG. Export it again, or remove it from the folder. |
| "{tx.animationImport.unreadableAny}" | Same as above, for a picture NovelWorks could not name. |
| "{tx.animationImport.tooBig}" | Export the animation smaller (fewer pixels) or shorter (fewer pictures). |

## See also

- [Images](/novelworks-docs/writing/assets/)
- [Cinematics and characters in video](/novelworks-docs/writing/cinematics-and-video/)
- [Ambience and animated backgrounds](/novelworks-docs/writing/ambience-and-animated-backgrounds/)
