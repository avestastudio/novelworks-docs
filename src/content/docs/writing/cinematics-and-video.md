---
title: "Cinematics and characters in video"
description: Play a full-screen video with its sound in the middle of your story, and give a character an expression made of video.
---

A video can play two roles in your game:

- a {ui.moments.cinematic}: a full-screen video with its sound, such as an opening, a flashback or a dramatic scene. When it ends, the story goes on by itself;
- a **character's expression**: a short video that loops, such as a character who breathes and blinks. It is a WebM video with a transparent background.

Videos can also be [animated backgrounds](/novelworks-docs/writing/ambience-and-animated-backgrounds/).

## Add a cinematic

A cinematic is a kind of moment, like a line of dialogue or a choice.

1. Select the moment after which the video should play.
2. In the header of the timeline, above the cards, click **{ui.timeline.addOther}**, then **{ui.moments.cinematic}**. The new moment is added after the selected one.
3. The game screen says "{tx.cinematic.noVideoYet}". Click **{ui.cinematic.choose}**.
4. Pick a video of your project, or import a new one from the picker. A video imported here becomes a **{ui.assetTypes.cG}**. The picker shows the videos of type **{ui.assetTypes.background}** and **{ui.assetTypes.cG}**.

The settings are in the **{ui.inspectorTabs.text}** tab of the panel on the right. In the editor, the game screen shows the first picture of the video with a play sign. The timeline card shows the name of the video.

![The settings of a cinematic in the Text tab: the video, its volume, the music, skipping and the transition.](/novelworks-docs/screenshots/cinematic-settings.png)

## The settings of a cinematic

| Setting | What it does | For a new cinematic |
|---|---|---|
| The video, with **{ui.cinematic.change}** | The video that plays. {tx.cinematic.formats} | none |
| {ui.cinematic.volume} | The loudness of the video's sound, from 0 to 100 %. | 100 % |
| {ui.cinematic.stopMusic} | The music of the game goes silent while the video plays. It comes back on the next moment. | on |
| {ui.cinematic.skippable} | Players can pass the video before its end. Turn it off for a video they must watch to the end. | on |
| {ui.cinematic.transition} | **{ui.cinematic.fade}**: the video comes in and goes out through black. **{ui.cinematic.cut}**: no fade. | {ui.cinematic.fade} |

## What players see

- The video fills the screen over a black background, with a thin bar that shows how far it has played. The whole video stays visible: if its shape differs from your game's, there are black bars around it.
- The video always starts from the beginning. When it ends, the story goes on with the next moment, without a click.
- If players can skip it, a **{rt.game.skipCinematic}** button shows. They can also click, or press **Esc**, **Space** or **Enter**.

- The sound of the video follows the **{rt.optionsScreen.musicVolume}** volume of the game's options, times the volume you chose.
- The quick menu, and the Inventory and Map buttons, are hidden during a cinematic.
- On a cinematic that players cannot skip, **Esc** opens the pause menu, which pauses the video. If the video ended behind the pause menu, the story goes on when players come back.
- In **{rt.game.auto}** mode, the game waits for the end of the video. In **{rt.game.skip}** mode, a cinematic players can skip is passed; **{rt.game.skip}** stops on one they cannot skip.
- In a web browser, sound is not allowed before the player's first click or key press. If a cinematic comes before that, it plays without sound rather than not at all.

**{ui.topBar.play}** in the editor plays cinematics as your players will see them. See [Play your game](/novelworks-docs/testing/play/).

![A cinematic playing in Play mode: the video fills the screen, with the Skip button at the bottom right.](/novelworks-docs/screenshots/cinematic-playing.png)

## A cinematic without a video

A cinematic with no video, or whose video was deleted from your project, is passed: the game goes straight to the next moment. The editor warns you with "{tx.shared.problems.pickCinematicVideo}" or "{tx.shared.problems.cinematicVideoDeleted}". See [Problems](/novelworks-docs/testing/problems/).

If you delete a video, the cinematics that used it are left without a video.

## In Script mode

A cinematic is shown as a line `cinematic : ` followed by the name of its video. You cannot change it in the text: change its video and settings in the panel on the right. See [Script mode](/novelworks-docs/writing/script-mode/).

## In the exported game

The video of each cinematic goes into the `assets` folder of your exported game, as it is, without compression. A web game with large videos takes longer to load: NovelWorks tells you when you import more than 40 MB of video at once. See [Web export](/novelworks-docs/publish/web-export/).

## Characters in video

A character's expression can be a video instead of a picture. This is the way to use a Live2D animation, or any animation that your software exports as a video.

The video must be a **WebM with a transparent background** (an "alpha channel"). Only a WebM can keep the see-through space around the character.

1. Export your animation from your animation software as a WebM video with transparency. Each program does this in its own way: see its help.
2. In the **{ui.leftPanel.characters}** tab, select the character and click **{ui.characterInspector.addExpression}**, or click the picture of an expression to replace it (its tooltip says **{ui.characterInspector.changeImage}**).
3. Pick the video, or import it from the picker. You can also import it with **{ui.assetsTab.import}** and set its type to **{ui.assetTypes.characterSprite}**.

In the game, a video expression loops without sound, like an animated picture. In the editor, it shows its first picture.

Clothes cannot go on a video expression. The wardrobe says: "{tx.wardrobe.videoNoClothes}" See [Outfits and the wardrobe](/novelworks-docs/writing/outfits/).

### MP4 videos are refused for characters

An MP4 video cannot be a character's expression. If you choose one, NovelWorks shows a window titled "{tx.video.mp4CharacterTitle}", which explains:

- "{tx.video.mp4CharacterWhy}"
- "{tx.video.mp4CharacterHow}"
- "{tx.video.mp4CharacterElsewhere}"

Click **{ui.video.understood}**, then export the video again as WebM with transparency, or use a GIF or an animated WebP. You can also turn your animation into an animated picture: see [Animations: PNG sequences and Live2D](/novelworks-docs/writing/animations/).

## Video formats

| Use | Formats |
|---|---|
| Cinematic | MP4 or WebM |
| Background or CG | MP4 or WebM (it loops, without sound) |
| Character's expression | WebM with a transparent background only |

Videos are never refused because of their size.

## See also

- [Animations: PNG sequences and Live2D](/novelworks-docs/writing/animations/)
- [Characters and expressions](/novelworks-docs/writing/characters/)
- [Moments and dialogue](/novelworks-docs/writing/moments-and-dialogue/)
- [Images](/novelworks-docs/writing/assets/)
