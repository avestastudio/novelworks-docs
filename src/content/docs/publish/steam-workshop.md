---
title: "Publish on the Steam Workshop"
description: "Share your story on the Steam Workshop from the Publish menu, update it later, and what happens in the demo and the itch.io version."
---

In the **Steam version** of NovelWorks, you can publish your story on the Steam Workshop. Other NovelWorks users on Steam then add it to their Library and read it in NovelWorks. Publishing needs Steam to be open.

Players receive a version to read only. The publish window says it this way: "{tx.workshop.publish.receiveText}"

## The Publish menu

In the top bar, next to **{ui.topBar.play}**, click **{ui.workshop.menu.button}**. A small menu opens:

- **{ui.workshop.menu.publish}** opens the publish window. Once your story is on the Workshop, this item reads **{ui.workshop.menu.update}**.
- **{ui.topBar.exportZip}** makes the web version of your game. See [Web export](/novelworks-docs/publish/web-export/).

![The Publish menu open under the Publish button of the top bar. This story is already published, so the first item offers to update it.](/novelworks-docs/screenshots/publish-menu.png)

The Workshop item is only in the Steam version. What the demo and the itch.io version show instead is explained at the end of this page.

## Publish your story

Choose **{ui.workshop.menu.publish}**. The window **{ui.workshop.publish.title}** opens.

![The publish window: the cover on the left, the title, description, genres, the sensitive content question and who can see it on the right.](/novelworks-docs/screenshots/workshop-publish-window.png)

1. **Choose the cover.** Under **{ui.workshop.publish.cover}**, pick one of two choices:
   - **{ui.workshop.publish.coverPicture}**: click the cover to choose one of your backgrounds or CGs, or **{ui.workshop.publish.noCover}**. NovelWorks starts with your first background or CG.
   - **{ui.workshop.publish.coverTitleScreen}**: NovelWorks opens your game in the background, without sound, and takes a picture of its title screen. It skips the "Made with NovelWorks" screen, your intro pictures and the content warning by itself. If your project has no background and no CG, this choice is selected at the start.

   The cover is made at most 1280 pixels wide.
2. Check the **{ui.workshop.publish.titleLabel}**. It starts with your game's title. It can have up to 128 characters.
3. Write the **{ui.workshop.publish.description}**, up to 8000 characters. It is shown on Steam.
4. Click the **{ui.workshop.publish.genre}** chips that fit your story, as many as you like: {ui.workshop.genre.Romance}, {ui.workshop.genre.Mystery}, {ui.workshop.genre.Comedy}, {ui.workshop.genre.Drama}, {ui.workshop.genre.Fantasy}, {ui.workshop.genre.Horror}, {ui.workshop.genre.SliceOfLife} or {ui.workshop.genre.SciFi}. Click a chip again to remove it.
5. **Answer the sensitive content question.** This answer is **required**. Choose **{ui.workshop.publish.sensitiveNo}**, or **{ui.workshop.publish.sensitiveYes}** and tick at least one topic: {ui.contentWarning.topic.violence}, {ui.contentWarning.topic.blood}, {ui.contentWarning.topic.death}, {ui.contentWarning.topic.suicide}, {ui.contentWarning.topic.selfHarm}, {ui.contentWarning.topic.abuse}, {ui.contentWarning.topic.horror}, {ui.contentWarning.topic.sexualContent}, {ui.contentWarning.topic.drugs}, {ui.contentWarning.topic.strongLanguage}, {ui.contentWarning.topic.flashingLights}. With a yes, readers see these topics in a warning before the story opens in their Library.
6. Choose **{ui.workshop.visibility}**: **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** or **{ui.workshop.visibility.private}**. A new story starts on **{ui.workshop.visibility.public}**.
7. Click **{ui.workshop.publish.publish}**.

The button stays grey until the form is complete. A line under the form says what is missing, for example "{tx.workshop.publish.needSensitive}"

At the bottom of the window, NovelWorks reminds you: "{tx.workshop.publish.agreement}"

### While it is sent

NovelWorks prepares your game ("{tx.workshop.progress.preparing}"), sends it to Steam with a progress bar, then says "{tx.workshop.progress.committing}" Keep NovelWorks open until it is done. Only one thing is sent at a time.

What is sent is your game prepared the same way as a [web export](/novelworks-docs/publish/web-export/): only the pictures, videos and sounds the game uses, and none of your private writing data.

### When it is done

The window says "{tx.workshop.result.storyPublished}" It also tells you that the story is already in **{ui.myPublications.tab}**, and that Steam can take a few minutes to show it to others in **{ui.discover.tab}**.

- **{ui.workshop.result.viewOnSteam}** opens the story's page in Steam.
- **{ui.workshop.result.done}** closes the window.

If the cover could not be made, the story is still published, without a cover, and the window says so. You can choose another cover later and update.

### The Steam Workshop agreement

Steam asks every creator to accept the Steam Workshop agreement. If you have not accepted it yet, the window says: "{tx.workshop.result.agreement}" Until then, Steam keeps your story hidden.

## Update your story

When you change your story, choose **{ui.workshop.menu.update}** in the Publish menu. The window is now called **{ui.workshop.publish.updateTitle}** and starts with what you published last time: title, description, genres, sensitive content answer and who can see it. Nothing is erased. The cover is not remembered: check it before you click **{ui.workshop.publish.update}**, or your first background replaces the cover you chose before.

- Write **{ui.workshop.publish.changeNote}** if you like (for example "{tx.workshop.publish.changeNotePlaceholder}").
- Click **{ui.workshop.publish.update}**. Subscribers get the new version automatically.

Good to know:

- NovelWorks remembers on **this computer** which Workshop item a project was published as. On another computer, the menu shows **{ui.workshop.menu.publish}** again, and publishing makes a new story. To update the same story from another computer, use **{ui.myPublications.tab}** → **{ui.myPublications.edit}** and tick **{ui.myPublications.edit.sendGame}**.
- Only the Steam account that published the story can update it. Signed in with another account, NovelWorks publishes a new story instead.
- If NovelWorks does not know who could see the story last time, you must choose again: "{tx.workshop.publish.needVisibility}" It never becomes public by itself.
- A story set to **unlisted** on Steam's own site shows as **{ui.workshop.visibility.private}** in NovelWorks. If you keep **{ui.workshop.visibility.private}**, it stays unlisted when you send a new version or change its details.

### Publish as a new story

The update window has a box **{ui.workshop.publish.asNew}**. Tick it if the story was deleted from Steam, or if this project is a copy of another one. A new story is made, and the story already on the Workshop does not change.

If an update fails because Steam could not receive it, the window offers the same button.

You can also change the details of a story (title, description, cover, genres, who can see it) without sending the game again, from **{ui.myPublications.tab}**. See [Library, Discover and My publications](/novelworks-docs/publish/workshop-library/).

## Publish from the projects screen

You do not have to open a project to publish it.

- On the projects screen, click **…** on a project's row (or right-click it) and choose **{ui.workshop.menu.publish}**.
- Or, in the **{ui.library.title}**, click **{ui.myPublications.publish}** in **{ui.myPublications.tab}** (or **{ui.discover.publish}** in **{ui.discover.tab}** while no story is published yet), then choose the project.

The same publish window opens. NovelWorks publishes the **saved** version of the project, read from its folder. The project is not opened or changed. In this case, you cannot import a new picture for the cover: choose one already in the project, or the title screen capture.

If the project is open in a window with unsaved changes, NovelWorks refuses: "{tx.workshop.error.unsaved}"

## If it is not sent

| Message | What to do |
|---|---|
| Some pictures or videos your story uses are missing from the project's assets folder: … | The message names the missing files. Import them again, then publish. Nothing was sent to Steam. |
| {tx.workshop.error.steamClosed} | Open Steam, then try again. When the window opens while Steam is closed, it has a **{ui.workshop.retry}** button. |
| {tx.workshop.error.steam} | Check your connection. For an update, you can also try **{ui.workshop.publish.asNew}**. |
| {tx.workshop.error.export} | Save your project and try again. |
| {tx.workshop.error.notOwner} | Sign in to Steam with the account that published it. |
| {tx.workshop.error.busy} | Wait until the current sending is finished. |
| {tx.workshop.error.unsaved} | Save the project, or publish from inside it. |

A story is never sent with missing files: players would get empty backgrounds or videos.

## In the demo and the itch.io version

- **Steam demo**: the Publish menu shows **{ui.workshop.menu.publish}**, but it opens a window titled **{ui.workshop.demo.title}**, with **{ui.demoLimit.continue}** and **{ui.demoLimit.wishlist}**. Your projects open unchanged in the full version.
- **itch.io version and itch.io demo**: the Publish menu has only **{ui.topBar.exportZip}**. To share your game, see [Web export](/novelworks-docs/publish/web-export/) and [Publish on itch.io](/novelworks-docs/publish/itch-io/).

## Templates on the Workshop

You can also share your Game UI templates on the Workshop. See [Templates](/novelworks-docs/game-ui/templates/).

## Related pages

- [Library, Discover and My publications](/novelworks-docs/publish/workshop-library/)
- [Content warning](/novelworks-docs/game-ui/content-warning/)
- [Web export](/novelworks-docs/publish/web-export/)
- [The free demo](/novelworks-docs/getting-started/demo-edition/)
