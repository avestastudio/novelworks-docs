---
title: "世界观：你的游戏世界"
description: 把你对游戏世界的所有设定放在一处：角色资料、人物关系、地点、故事开始前发生的事，以及你的灵感。玩家永远看不到这些内容。
---

世界观是你存放游戏世界设定的地方：你的角色是谁、他们彼此有什么感情、故事发生的地点、故事开始前发生过什么，还有你零散的灵感。它是你自己的笔记本。**这里的任何内容都不会进入你的游戏。**

## 打开世界观

在顶部栏中，点击 {ui.topBar.world}。它和其他模式放在一起，位于 {ui.topBar.storyMap} 和 {ui.topBar.gameUI} 之间。

世界观的顶部有五个标签页：{ui.world.tabCharacters}、{ui.world.tabRelations}、{ui.world.tabPlaces}、{ui.world.tabTimeline} 和 {ui.world.tabIdeas}。旁边有一把锁提醒你：“{tx.world.neverExported}”。用来添加内容的按钮在同一栏的右侧，会随标签页而变化。

你在这里做的一切都可以用 **Cmd+Z** / **Ctrl+Z** 撤销，即使资料还开着也可以。这些内容会和你的项目一起保存。

## 角色

每个角色都有一张卡片，用默认表情作为头像。卡片上显示资料的第一行、一个随着你填写而变满的进度条；如果是游戏中已有的角色，还会显示他说了多少句台词、出现在几个场景中。

![世界观的“角色”标签页：每个角色一张卡片，带有头像，以及显示资料填写进度的进度条。](/novelworks-docs/screenshots/universe-characters.png)

### 角色资料

点击一张卡片即可打开资料。资料里有八个框，每个框都有一个问题来帮助你：

![角色的资料：左侧是头像，右侧是八个框，下方是这个角色说话的场景。](/novelworks-docs/screenshots/universe-character-sheet.png)

- {ui.world.fieldSummary}
- {ui.world.fieldGoal}
- {ui.world.fieldFear}
- {ui.world.fieldSecret}
- {ui.world.fieldSpeech}
- {ui.world.fieldAge}
- {ui.world.fieldLikes}
- {ui.world.fieldDislikes}

想写多少就写多少。你输入的内容会随时保存。

在这些框的下方：

- {ui.world.theirLinks} 列出与这个角色有关系的人。点击其中一个，即可前往[关系](#关系)。
- {ui.world.inYourStory} 列出这个角色说话或出现在画面中的场景，以及台词数量。NovelWorks 会帮你统计。点击一个场景即可打开它。

### 写作时查看资料

在 {ui.topBar.story} 模式中，在 {ui.leftPanel.characters} 标签页里选中一个角色。检查器会显示一个小小的 {ui.world.inTheUniverse} 框，里面是你已经写好的 {ui.world.fieldSummary}、{ui.world.fieldGoal} 和 {ui.world.fieldSpeech}。框里的按钮 {ui.world.openSheet}（这些框为空时是 {ui.world.fillSheet}）会带你前往资料。

### 只存在于构想中的角色

你可以在角色加入游戏之前就描述他。点击 {ui.world.addIdeaCharacter}，然后给他起个名字并填写资料。他的卡片上会显示 {ui.world.notInGameYet}。

在他的资料底部：

- {ui.world.makeReal} 会把他加入游戏的角色中。请先给他起名字：没有名字时按钮是灰色的。他的资料和关系都会保留。之后 NovelWorks 会在 {ui.leftPanel.characters} 标签页中显示他，你可以在那里添加他的表情。在演示版中，演示版的角色数量限制同样适用：请看[演示版与完整版](/novelworks-docs/zh-cn/getting-started/demo-edition/)。
- {ui.world.removeIdea} 会删除这个构思，连同他的关系。

如果你关闭了一个新构思的资料，却什么都没写，它不会被保留。

## 关系

{ui.world.tabRelations} 标签页会画出一张关系网，包括你的角色、你构思的角色，以及位于中间的 {ui.world.player}。

![“关系”标签页：角色围绕着玩家，由彩色线条相连，每条线上都有几句话。](/novelworks-docs/screenshots/universe-relationships.png)

### 连接两个人

1. 点击 {ui.world.linkPeople}。
2. 先点击第一个人，再点击第二个人。（再次点击第一个人可以取消，然后点击其他人。）新的关系一开始是 {ui.world.kindFriendship}。
3. 关系出现了，它的面板会在右侧打开。

如果这两个人之间已经有关系，NovelWorks 会打开那段关系，而不会再建一段。要停止连接，请点击 {ui.world.cancel}。

### 随故事变化的关系

在关系网上方，有三个按钮用来选择故事的阶段：{ui.world.stageStart}、{ui.world.stageMiddle} 和 {ui.world.stageEnd}。每段关系在每个阶段都可以写几句话，这样你就能看出两个人是如何走近或疏远的。切换阶段，线条上的文字也会跟着变化。在这个阶段还没写内容的关系会显示 {ui.world.toWrite}。

在关系的面板中：

- 写下这段关系在你所选阶段的状态；
- 选择它的 {ui.world.linkType}：{ui.world.kindFriendship}、{ui.world.kindLove}、{ui.world.kindRivalry}、{ui.world.kindFamily} 或 {ui.world.kindSecret}。每种类型在关系网上都有自己的颜色；
- 在 {ui.world.whatChangesIt} 中，你可以选择一个[变量](/novelworks-docs/zh-cn/branching/variables/)。这只是给你自己的提醒：它不会改变游戏中的任何东西；
- {ui.world.removeLink} 会删除这段关系。

### 在关系网中移动

- **拖动**一个人，把他放到你喜欢的位置。NovelWorks 会记住这个位置。
- **点击**一个人，可以在右侧看到他的所有关系，以及 {ui.world.openSheet}。其他人的线条会变淡。
- **点击**线条上的文字，可以打开那段关系。

## 地点

{ui.world.tabPlaces} 标签页会为你导入的每个背景自动生成一张卡片。你也可以用 {ui.world.addIdeaPlace} 添加一个还没有图片的地点：它的卡片上会显示 {ui.world.noBackgroundYet}。

点击一张卡片即可打开地点。你可以填写：

- {ui.world.fieldPlaceName}
- {ui.world.fieldFeeling}
- {ui.world.fieldMemory}
- {ui.world.fieldDetails}

左侧是这个地点的图片：

- 加号按钮可以为地点添加一个背景（图片或视频），或导入一个新背景。一个地点可以有多个背景，例如同一条街的白天和夜晚。一个背景只能属于一个地点：把它加到这里，就会把它从另一个地点移走；
- 小图片上的叉号会把它移出这个地点（当地点有不止一张图片时）。它会重新拥有一张自己的卡片。

{ui.world.inYourStory} 列出使用了这个地点某个背景的场景。点击一个场景即可打开它。

{ui.world.clearPlace} 会清除你为这个地点写的内容。由背景生成的地点会变回每个背景一张普通卡片。没有图片的地点构思会消失。新建后留空的地点构思，在你关闭时不会被保留。

## 编年史

{ui.world.tabTimeline} 标签页有两行。

**{ui.world.beforeTheGame}**：你的故事开始之前发生的事。点击 {ui.world.addEvent}（或这一行末尾的 {ui.world.add}），然后填写：

- {ui.world.whatHappened}，给事件起一个简短的名字；
- {ui.world.inAFewWords}；
- {ui.world.whoWasThere}：点击角色的头像来添加或移除他们。

{ui.world.earlier} 和 {ui.world.later} 可以在这一行中移动事件。{ui.world.removeEvent} 会删除它。

**{ui.world.duringTheGame}**：你的场景，按照场景列表中的顺序排列，带有各自的第一个背景和[写作状态](/novelworks-docs/zh-cn/writing/notes/)。点击一个场景，在 {ui.world.inAFewWords} 中写下它的摘要。这和场景本身的摘要是同一个，所以凡是显示场景摘要的地方，你都能看到它。面板中还会显示 {ui.world.whoIsThere} 和一个按钮 {ui.world.openScene}。

## 灵感

{ui.world.tabIdeas} 标签页是一块看板，卡片可以随意摆放。有四个按钮可以添加卡片：

- {ui.world.noteIdea}：一个关于故事的灵感；
- {ui.world.noteRule}：在你的世界里永远成立的事；
- {ui.world.noteCheck}：之后需要确认的事；
- {ui.world.noteImage}：项目中的一张图片（背景、CG、角色图片或道具），或者你新导入的图片。

每张卡片都有标题，除了图片卡片以外，还有一段文字。拖动卡片顶部的横条可以移动它。叉号会删除它。

在 {ui.world.noteIdea} 卡片上，{ui.world.makeScene} 会新建一个场景：卡片的标题作为场景名，卡片的文字作为场景摘要。这个场景会出现在你的场景列表和[剧情地图](/novelworks-docs/zh-cn/branching/story-map/)上。卡片仍然留在看板上。

## 删除内容时

- **删除一个角色**：如果他的资料中有文字，或者他有关系，警告中会列出“{tx.shared.references.universeSheet}”。他的资料和关系会随他一起删除，他也会从编年史的事件中被移除。
- **删除一个背景**：只显示这张图片的地点会随之消失。你命名过或描述过的地点会保留，只是没有这张图片了。看板上的图片卡片会被删除。

**{ui.topBar.undo}**（**Cmd+Z** / **Ctrl+Z**）可以把这些全部恢复。角色或图片的右键菜单中有 {ui.contextMenus.showUsages}，它也会列出世界观中用到它的地方。

## 玩家能看到什么

什么也看不到。当你[把游戏导出为网页版](/novelworks-docs/zh-cn/publish/web-export/)或把它发布到 [Steam 创意工坊](/novelworks-docs/zh-cn/publish/steam-workshop/)时，世界观不会包含在内。你的秘密依然是秘密。

它会保留在你的项目文件 `project.json` 中，所以你把项目文件夹交给谁，谁就能读到它。

## 相关页面

- [角色与表情](/novelworks-docs/zh-cn/writing/characters/)
- [笔记、摘要和写作状态](/novelworks-docs/zh-cn/writing/notes/)
- [剧情地图](/novelworks-docs/zh-cn/branching/story-map/)
- [变量](/novelworks-docs/zh-cn/branching/variables/)
