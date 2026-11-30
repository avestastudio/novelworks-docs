---
title: "Templates: a whole look in one click"
description: Give your game a whole look in one click, and keep your own look as a template for all your projects.
---

A template is a whole look for your game: fonts, colors, the dialogue box, the title screen, the menus and their pictures. You apply it in one click, and you can keep your own look as a template to use it again in your other projects.

A template only changes the look. Your story, your characters and your backgrounds stay as they are.

## Open the Templates window

In the **{ui.topBar.gameUI}** mode, click **{ui.uiTemplates.open}** at the top of the list of screens, on the left.

![The Templates window: template cards on the left, and on the right the preview of your game with the chosen template.](/novelworks-docs/screenshots/templates-window.png)

The window has three tabs:

- **{ui.uiTemplates.tabBuiltin}**: the looks that come with NovelWorks: **{ui.uiTemplates.look.classic}**, **{ui.uiTemplates.look.darkNight}**, **{ui.uiTemplates.look.soft}** and **{ui.uiTemplates.look.minimal}**.
- **{ui.uiTemplates.tabMineLoading}**: the templates you saved. The number of templates is shown next to the name.
- **{ui.uiTemplates.tabWorkshopSteam}**: templates from the Steam Workshop, in the Steam version only (see below).

Each card shows a small picture of the look: its background color, its buttons and its dialogue box. When a template has its own button and frame pictures, the card shows those real pictures.

## Try and apply a template

1. Click a card. The preview on the right, **{ui.uiTemplates.previewLabel}**, shows your game with that look: the pause menu over a line of dialogue. Nothing is changed in your project yet.
2. Click other cards to compare. Until you choose one, the bottom of the window says "{tx.uiTemplates.pickOne}"
3. Click **{ui.uiTemplates.apply}**. The window closes and your game takes the new look.

**{ui.uiTemplates.cancel}** closes the window without changing anything.

To go back, click **{ui.topBar.undo}** or press **Cmd+Z** / **Ctrl+Z**: the whole template is one step, so one undo brings your previous look back.

## What a template changes

- **A NovelWorks look** changes the font, the colors, the button style, the place, size and color of the dialogue box, and the title screen's background color. It has no pictures, and it never takes yours away: your picture skin and the pictures of your screens stay.
- **One of your own templates** changes every part it keeps (see below). Its pictures are copied into the assets of your project. A picture your project already has (the same file) is not copied a second time.

After applying a template, you can still change any setting by hand, screen by screen.

## Save my look as a template

When you like the look of your game, keep it for your other games:

1. In the **{ui.topBar.gameUI}** mode, click **{ui.uiTemplates.new}** under the **{ui.uiTemplates.open}** button. You can also click **{ui.uiTemplates.saveCurrent}** at the end of the **{ui.uiTemplates.tabMineLoading}** tab of the Templates window.
2. The window **{ui.uiTemplates.saveTitle}** opens. Under **{ui.uiTemplates.name}**, type a name (60 characters at most). NovelWorks suggests one from your game's title.
3. Under **{ui.uiTemplates.keeps}**, untick what you do not want to keep:
   - **{ui.uiTemplates.part.fontsColors}**: the font, the text color, the primary color and the button style;
   - **{ui.uiTemplates.part.skin}**: see [Picture skin](/novelworks-docs/game-ui/picture-skin/);
   - **{ui.uiTemplates.part.dialogue}**: its place, size, background, name and avatar settings;
   - **{ui.uiTemplates.part.title}**: its background and button style;
   - **{ui.uiTemplates.part.menus}**: the colors and button styles of the other screens, the quick menu and the notices.
4. Click **{ui.uiTemplates.save}**.

![The window Save my look as a template: the name, and the five parts the template can keep.](/novelworks-docs/screenshots/templates-save-my-look.png)

The pictures the template uses are copied into it. Your template is then in **{ui.uiTemplates.tabMineLoading}**, in all your projects.

A template never keeps your story: no logo, no title music, no credits lines, no button names.

You can also make a template from the projects screen, without opening the project: click **{ui.uiTemplates.new}** there, then choose the project whose look you want to keep. See [The projects screen](/novelworks-docs/getting-started/projects-screen/).

## Delete a template

In **{ui.uiTemplates.tabMineLoading}**, click the small cross on a card (**{ui.uiTemplates.delete}**). NovelWorks asks first: "{tx.uiTemplates.deleteMessage}"

You cannot rename a template. To change its name, save your look again under a new name, then delete the old one.

## Start a new project with a look

When you create a project, you can choose a NovelWorks look or one of your templates, so the project starts with it. See [The projects screen](/novelworks-docs/getting-started/projects-screen/).

## Templates from the Workshop

The Workshop is in the Steam version of NovelWorks only. In the itch.io version and in the demo, the **{ui.uiTemplates.tabWorkshopSteam}** tab is greyed out.

In the Steam version, the **{ui.uiTemplates.tabWorkshopSteam}** tab shows:

- **{ui.uiTemplates.newOnWorkshop}**: up to three of the newest templates on the Workshop that you have not added yet. Click **{ui.discover.add}** on one. Steam downloads it, then it shows up in the list below. Click its picture to open its page in Steam.
- **{ui.uiTemplates.addedOnWorkshop}**: the templates you added (subscribed to). You try and apply them like your own templates.
- **{ui.uiTemplates.findTemplates}** opens the Workshop in Steam, to look for more.

If Steam is not open, the tab says so. Open Steam, then click **{ui.workshop.retry}**.

### Share your template

In the Steam version, each card of **{ui.uiTemplates.tabMineLoading}** has a share button (**{ui.uiTemplates.share}**). It shares only the look of your game, never your story or your characters.

1. Click the share button of the card.
2. Check the **{ui.uiTemplates.shareName}**, and write a **{ui.workshop.publish.description}** if you want.
3. Choose **{ui.uiTemplates.shareVisibility}**: **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** or **{ui.workshop.visibility.private}**.
4. Click **{ui.uiTemplates.shareButton}**. By sharing, you accept the Steam Workshop agreement.

See [Publish on the Steam Workshop](/novelworks-docs/publish/steam-workshop/) for how the Workshop works.

## Special cases and limits

- A template made with a newer NovelWorks shows "{tx.uiTemplates.tooNew}" and cannot be applied.
- A picture that is missing from a template is left out: the template is applied without it.
- The preview shows up to 50 pictures of a template, 20 MB in all, and no picture bigger than 8 MB. A picture missing from the preview is still applied.

## Messages

- "{tx.uiTemplates.couldNotApply}": the template file is damaged. Your project is not changed.
- "{tx.uiTemplates.listError}": NovelWorks could not read the folder of your templates.
- "{tx.uiTemplates.workshopNeedsSteam}": shown when you point at the greyed-out Workshop tab in the itch.io versions (full version and demo).
- "{tx.uiTemplates.workshopNeedsFull}": shown when you point at the greyed-out Workshop tab in the Steam demo.

## Related pages

- [Picture skin](/novelworks-docs/game-ui/picture-skin/)
- [Game UI overview](/novelworks-docs/game-ui/game-ui-editor/)
- [Library, Discover and My publications](/novelworks-docs/publish/workshop-library/)
