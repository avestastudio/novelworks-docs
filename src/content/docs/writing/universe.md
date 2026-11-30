---
title: "The Universe: your game’s world"
description: "Keep everything you know about your world in one place: character sheets, relationships, places, what happened before, and your ideas. Players never see it."
---

The Universe is where you keep what you know about your game's world: who your characters are, how they feel about each other, the places of your story, what happened before it starts, and your loose ideas. It is a notebook for you. **Nothing in it goes into your game.**

## Open the Universe

In the top bar, click {ui.topBar.world}. It sits among the modes, between {ui.topBar.storyMap} and {ui.topBar.gameUI}.

At the top of the Universe you find five tabs: {ui.world.tabCharacters}, {ui.world.tabRelations}, {ui.world.tabPlaces}, {ui.world.tabTimeline} and {ui.world.tabIdeas}. Next to them, a lock reminds you: "{tx.world.neverExported}". The button for adding something is on the right of the same bar, and changes with the tab.

Everything you do here can be undone with **Cmd+Z** / **Ctrl+Z**, even while a sheet is open, and it is saved with your project.

## Characters

Each of your characters has a card, with their default expression as a portrait. The card shows the first line of their sheet, a bar that fills as you write, and, for a character of your game, how many lines they speak and in how many scenes.

![The Characters tab of the Universe: one card per character, with a portrait and a bar that shows how much of the sheet is written.](/novelworks-docs/screenshots/universe-characters.png)

### The character sheet

Click a card to open the sheet. It has eight boxes, each with a question to help you:

![A character's sheet: the portrait on the left, the eight boxes on the right, and below, the scenes where the character speaks.](/novelworks-docs/screenshots/universe-character-sheet.png)

- {ui.world.fieldSummary}
- {ui.world.fieldGoal}
- {ui.world.fieldFear}
- {ui.world.fieldSecret}
- {ui.world.fieldSpeech}
- {ui.world.fieldAge}
- {ui.world.fieldLikes}
- {ui.world.fieldDislikes}

Write as much or as little as you like. Your text is kept as you type.

Below the boxes:

- {ui.world.theirLinks} lists the people this character is linked to. Click one to go to the [relationships](#relationships).
- {ui.world.inYourStory} lists the scenes where the character speaks or is on screen, with the number of lines. NovelWorks works it out for you. Click a scene to open it.

### See the sheet while you write

In the {ui.topBar.story} mode, select a character in the {ui.leftPanel.characters} tab. The inspector shows a small {ui.world.inTheUniverse} box with their {ui.world.fieldSummary}, {ui.world.fieldGoal} and {ui.world.fieldSpeech}, when you have written them. Its button, {ui.world.openSheet} (or {ui.world.fillSheet} when those boxes are empty), takes you to the sheet.

### Characters you only imagine

You can describe a character before they exist in your game. Click {ui.world.addIdeaCharacter}, then give them a name and fill the sheet. Their card says {ui.world.notInGameYet}.

At the bottom of their sheet:

- {ui.world.makeReal} adds them to your game's characters. Give them a name first: the button stays grey without one. Their sheet and links stay. NovelWorks then shows them in the {ui.leftPanel.characters} tab, where you can add their expressions. In the demo, the demo's number of characters applies: see [Demo and full edition](/novelworks-docs/getting-started/demo-edition/).
- {ui.world.removeIdea} deletes the idea, with their links.

If you close the sheet of a new idea without writing anything, it is not kept.

## Relationships

The {ui.world.tabRelations} tab draws a web of your characters, the characters you imagine, and {ui.world.player}, in the middle.

![The Relationships tab: characters around the player, linked by colored lines with a few words on each.](/novelworks-docs/screenshots/universe-relationships.png)

### Link two people

1. Click {ui.world.linkPeople}.
2. Click the first person, then the second person. (Click the first person again to cancel, then click someone else.) A new link starts as {ui.world.kindFriendship}.
3. The link appears, and its panel opens on the right.

If the two people were already linked, NovelWorks opens their link instead of making a second one. To stop linking, click {ui.world.cancel}.

### A link that changes over the story

Above the web, three buttons choose a moment of your story: {ui.world.stageStart}, {ui.world.stageMiddle} and {ui.world.stageEnd}. Each link has a few words for each of these moments, so you can follow how two people grow closer or apart. Change the moment, and the words on the lines change with it. A link with nothing written for that moment says {ui.world.toWrite}.

In the panel of a link:

- write where the link stands at the moment you chose;
- pick its {ui.world.linkType}: {ui.world.kindFriendship}, {ui.world.kindLove}, {ui.world.kindRivalry}, {ui.world.kindFamily} or {ui.world.kindSecret}. Each one has its own color on the web;
- in {ui.world.whatChangesIt}, you can pick one of your [variables](/novelworks-docs/branching/variables/). It is only a reminder for you: it changes nothing in the game;
- {ui.world.removeLink} deletes the link.

### Move around the web

- **Drag** a person to place them where you like. NovelWorks remembers it.
- **Click** a person to see all their links on the right, and {ui.world.openSheet}. The lines of other people fade.
- **Click** the words on a line to open that link.

## Places

The {ui.world.tabPlaces} tab has a card for each background you imported: NovelWorks makes these cards by itself. You can also add a place that has no picture yet with {ui.world.addIdeaPlace}: its card says {ui.world.noBackgroundYet}.

Click a card to open the place. You can write:

- {ui.world.fieldPlaceName}
- {ui.world.fieldFeeling}
- {ui.world.fieldMemory}
- {ui.world.fieldDetails}

On the left, the place's pictures:

- the plus button adds a background (a picture or a video) to the place, or imports a new one. One place can have several backgrounds, for example the same street by day and by night. A background belongs to one place only: adding it here takes it out of another place;
- the cross on a small picture takes it out of the place, when the place has more than one. It goes back to having a card of its own.

{ui.world.inYourStory} lists the scenes that use one of the place's backgrounds. Click one to open it.

{ui.world.clearPlace} erases what you wrote about a place. A place made from backgrounds goes back to a plain card for each background. A place idea with no picture disappears. A new place idea left empty is not kept when you close it.

## Chronicle

The {ui.world.tabTimeline} tab has two rows.

**{ui.world.beforeTheGame}**: what happened before your story starts. Click {ui.world.addEvent} (or {ui.world.add} at the end of the row) and fill in:

- {ui.world.whatHappened}, a short name for the event;
- {ui.world.inAFewWords};
- {ui.world.whoWasThere}: click the portraits of your characters to add or remove them.

{ui.world.earlier} and {ui.world.later} move the event in the row. {ui.world.removeEvent} deletes it.

**{ui.world.duringTheGame}**: your scenes, in the order of your scene list, with their first background and their [writing status](/novelworks-docs/writing/notes/). Click one to write its summary in {ui.world.inAFewWords}. This is the same summary as the scene's own, so you see it everywhere the scene's summary appears. The panel also shows {ui.world.whoIsThere} and a button, {ui.world.openScene}.

## Ideas

The {ui.world.tabIdeas} tab is a board of cards you can place freely. Four buttons add a card:

- {ui.world.noteIdea}: an idea for your story;
- {ui.world.noteRule}: something that is always true in your world;
- {ui.world.noteCheck}: something to verify later;
- {ui.world.noteImage}: a picture from your project (a background, a CG, a character picture or a prop), or a new one you import.

Each card has a title and, except for pictures, a text. Drag a card by its top band to move it. The cross deletes it.

On an {ui.world.noteIdea} card, {ui.world.makeScene} creates a new scene with the card's title as its name and the card's text as its summary. The scene appears in your scene list and on the [story map](/novelworks-docs/branching/story-map/). The card stays on the board.

## When you delete something

- **A character**: the warning lists "{tx.shared.references.universeSheet}" when their sheet has text or they have links. Their sheet and links are deleted with them, and they are taken out of the events of the chronicle.
- **A background**: a place that only showed this picture disappears with it. A place you named or described stays, without the picture. A picture card on the board is deleted.

**{ui.topBar.undo}** (**Cmd+Z** / **Ctrl+Z**) brings all of it back. The right-click menu of a character or a picture has {ui.contextMenus.showUsages}, which also lists where the Universe uses it.

## What players see

Nothing. When you [export your game for the web](/novelworks-docs/publish/web-export/) or publish it on the [Steam Workshop](/novelworks-docs/publish/steam-workshop/), the Universe is left out. Your secrets stay secret.

It stays in your project file, `project.json`, so anyone you give your project folder to can read it.

## Related pages

- [Characters](/novelworks-docs/writing/characters/)
- [Notes, summaries and writing status](/novelworks-docs/writing/notes/)
- [The story map](/novelworks-docs/branching/story-map/)
- [Variables](/novelworks-docs/branching/variables/)
