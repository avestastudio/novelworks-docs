---
title: "Library, Discover and My publications"
description: "Find and read stories from the Steam Workshop, add templates, and manage what you published, from the Library of the projects screen."
---

The **{ui.library.title}** is a section of the projects screen, in the **Steam version** of NovelWorks. It has three tabs:

- **{ui.discover.tab}**: the newest stories and templates published on the Steam Workshop, to add in one click;
- **{ui.library.mineTab}**: the stories and templates you added, to read or use;
- **{ui.myPublications.tab}**: everything you published, even private items.

Click **{ui.library.title}** in the left column of the projects screen. A number next to it counts the new Workshop items published since you last looked at **{ui.discover.tab}**.

The Library needs Steam to be open. If it is closed, the Library says "{tx.workshop.status.steamClosed}" with **{ui.workshop.retry}**.

## Discover

**{ui.discover.tab}** opens first. It shows, from the Workshop:

- **{ui.discover.newStories}**: the latest published stories;
- **{ui.discover.newTemplates}**: ready-made looks for your game;
- **{ui.discover.topRated}**: the stories with the most Steam votes, once there are at least 8 stories.

![The Discover tab: genre chips at the top, then rows of story and template cards. Here, the stories are already in the library (Read) and the template is already added.](/novelworks-docs/screenshots/library-discover.png)

The genre chips at the top (**{ui.discover.allGenres}**, then one chip per genre) show only the stories of that genre.

Each card shows the cover, the title, the author, the genre and when it was published. Labels on the cover:

- **{ui.discover.new}**: published less than 14 days ago;
- **{ui.library.sensitivePill}**: the creator said the story has sensitive content;
- on your own items that are not public, **{ui.discover.ownPrivate}** or **{ui.discover.ownFriends}**.

Your own new items (from the last 14 days, whoever can see them) come first, because Steam can take a few minutes to list a new item for everyone.

**{ui.library.refresh}** looks at the Workshop again.

### See all

**{ui.discover.seeAll}** shows every story (or every template), page by page. Sort them by **{ui.discover.sort.newest}**, **{ui.discover.sort.topRated}** or **{ui.discover.sort.mostPlayed}**. **{ui.discover.previous}** and **{ui.discover.next}** move between pages. The button **{ui.discover.tab}** at the top goes back.

### A story's page

Click a card to open its page. It shows the description, the genres, who created it, when it was published, how many people added it, and whether it has sensitive content.

- **{ui.discover.steamPage}** opens the item in Steam.
- **{ui.discover.theirCreations}** lists the other stories and templates of the same creator.

### Add

Click **{ui.discover.add}** on a card or on a story's page. NovelWorks subscribes to the item on Steam, and Steam downloads it. The button then reads **{ui.discover.added}**. Once a story is downloaded, the button becomes **{ui.library.read}**.

An added template goes to the Templates window of Game UI, in its Workshop tab. See [Templates](/novelworks-docs/game-ui/templates/).

If nothing is published yet, **{ui.discover.tab}** says so and offers **{ui.discover.publish}**.

## My library

**{ui.library.mineTab}** lists the stories and templates you added, with two tabs: stories and templates, each with its count. The search box finds an item by title, author or genre.

![The My library tab: the stories you added, each with its cover, its genres, a Read button and a … menu.](/novelworks-docs/screenshots/library-my-library.png)

Each card shows:

- the cover, the title, and the genres;
- **{ui.library.sensitivePill}** when the story has sensitive content;
- while Steam downloads it, a progress bar. "{tx.library.notInstalled}" when it has not started yet. The list looks again by itself every few seconds while something is downloading.

**{ui.library.findStories}** (or **{ui.library.findTemplates}**) opens the Workshop in Steam. When your library is still empty, **{ui.library.findStories}** takes you to **{ui.discover.tab}** instead. **{ui.library.refresh}** looks at the list again.

### Read a story

Click **{ui.library.read}**. The story opens in its own window, like a game. It is **read-only**: there are no editing tools, and nothing of your projects is reachable from it.

- If the creator said the story has sensitive content, a warning lists the topics first. Click **{ui.library.sensitive.read}** to open it, or **{ui.library.cancel}**.
- Each story keeps its own saves and read lines on this computer, apart from other stories and from your projects.
- While a story window is in front, the menu commands go to your editor window.

### The … menu of a card

- **{ui.library.menu.steamPage}**.
- **{ui.library.menu.reset}** (stories only): erases your saves and the lines you have read in this story, on this computer.
- **{ui.library.menu.report}**: Steam handles reports. NovelWorks opens the item's page in Steam, where you use its Report button.
- **{ui.library.menu.unsubscribe}**: the item leaves your Library. You can subscribe again on Steam.

### Templates

On the templates tab, **{ui.library.useTemplate}** tells you where to find the template: in Game UI, in any open project, in the Templates window, Workshop tab. **{ui.uiTemplates.new}** keeps the look of one of your projects as a template. See [Templates](/novelworks-docs/game-ui/templates/).

## My publications

**{ui.myPublications.tab}** lists every story and template you published with the Steam account signed in now, whoever can see it, newest first. The chips **{ui.myPublications.filter.all}**, **{ui.myPublications.filter.stories}** and **{ui.myPublications.filter.templates}** filter the list.

![The My publications tab: one row per published item, with its visibility, its numbers and an Edit button.](/novelworks-docs/screenshots/library-my-publications.png)

Each row shows the cover, the title, whether it is a story or a template, who can see it (**{ui.myPublications.pill.public}**, **{ui.myPublications.pill.friends}** or **{ui.myPublications.pill.private}**), how many people added it, its votes up, and when it was last updated.

**{ui.myPublications.publish}** at the top publishes a new story: NovelWorks asks which project first. See [Publish on the Steam Workshop](/novelworks-docs/publish/steam-workshop/).

### The … menu of a row

- **{ui.myPublications.menu.steamPage}**.
- **{ui.myPublications.menu.copyLink}**: copies the item's Steam address.
- **{ui.myPublications.menu.openProject}**: opens the project it was published from, when that project is in your recent projects on this computer.
- **{ui.myPublications.menu.delete}**: Steam does not let NovelWorks delete an item. Its Steam page opens, with Delete at the bottom right.

### Edit

Click **{ui.myPublications.edit}** on a row. Its page opens, where you can change:

- the **{ui.workshop.publish.titleLabel}** and the **{ui.workshop.publish.description}**;
- the cover: **{ui.myPublications.edit.changeCover}** picks one of the project's backgrounds or CGs, and **{ui.myPublications.edit.titleScreenCover}** takes a picture of its title screen. This needs the project on this computer: "{tx.myPublications.edit.coverNeedsProject}"
- the **{ui.workshop.publish.genre}** chips;
- the answer about sensitive content;
- **{ui.workshop.visibility}**.

For a template, the genres and the sensitive content question are not shown, and the cover stays the template's own picture.

Click **{ui.myPublications.edit.save}**. Without the box below, only the text, the picture and the settings change, at once: "{tx.myPublications.edit.saved}"

### Also send the new version of the game

Tick **{ui.myPublications.edit.sendGame}** to send the game again at the same time, like an update.

- NovelWorks uses the project the story was published from. If it does not know it, choose one under **{ui.myPublications.edit.pickProject}** among your recent projects.
- You can write what changed.
- A new answer about sensitive content needs this box, because players see the warning from inside the game: "{tx.myPublications.edit.sensitiveNeedsGame}"

For a template, the box reads **{ui.myPublications.edit.sendTemplate}**. It needs the template to still be in My templates on this computer.

When it is done: "{tx.myPublications.edit.savedWithGame}"

Only the Steam account that published an item can change it. A story set to unlisted on Steam's site shows as **{ui.myPublications.pill.private}**, and stays unlisted if you keep that setting.

## In the demo and the itch.io version

- **Steam demo**: the **{ui.library.title}** is on the projects screen, but it shows **{ui.library.demo.title}**, with **{ui.demoLimit.wishlist}**. Steam keeps the Workshop of the full game for the full game only, so the demo cannot read it.
- **itch.io version and itch.io demo**: there is no Library on the projects screen.

## Messages

| Message | What to do |
|---|---|
| {tx.library.openError.notInstalled} | Wait for the download to end. |
| {tx.library.openError.damaged} | Unsubscribe, then subscribe again in Steam. |
| {tx.discover.error.steam} | Check your internet connection, then click **{ui.workshop.retry}**. |
| Could not unsubscribe from "…". | Check that Steam is open, then try again. |
| "…" could not be added. | Check that Steam is open, then try again. |

## Related pages

- [Publish on the Steam Workshop](/novelworks-docs/publish/steam-workshop/)
- [The projects screen and new projects](/novelworks-docs/getting-started/projects-screen/)
- [Templates](/novelworks-docs/game-ui/templates/)
