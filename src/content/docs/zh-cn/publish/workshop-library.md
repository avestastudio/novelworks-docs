---
title: "资料库、发现和我的发布"
description: 在项目界面的资料库中，查找并阅读 Steam 创意工坊上的故事，添加模板，管理你发布的作品。
---

{ui.library.title} 是项目界面中的一个区域，只在 NovelWorks 的 **Steam 版**中提供。它有三个标签页：

- {ui.discover.tab}：Steam 创意工坊上最新发布的故事和模板，一键即可添加；
- {ui.library.mineTab}：你添加的故事和模板，可以阅读或使用；
- {ui.myPublications.tab}：你发布的所有作品，包括私密作品。

在项目界面的左栏中点击 {ui.library.title}。它旁边的数字表示自你上次查看 {ui.discover.tab} 以来，创意工坊上新发布了多少作品。

资料库需要打开 Steam 才能使用。如果 Steam 没有打开，资料库会显示“{tx.workshop.status.steamClosed}”，并提供 {ui.workshop.retry} 按钮。

## 发现

{ui.discover.tab} 会最先打开。它显示创意工坊上的：

- {ui.discover.newStories}：最新发布的故事；
- {ui.discover.newTemplates}：现成的游戏外观；
- {ui.discover.topRated}：Steam 点赞最多的故事，在至少有 8 个故事之后才会显示。

![“发现”标签页：顶部是类型标签，下面是一行行故事和模板卡片。这里的故事已经在库中（阅读），模板也已经添加。](/novelworks-docs/screenshots/library-discover.png)

顶部的类型标签（{ui.discover.allGenres}，然后每个类型一个标签）只显示该类型的故事。

每张卡片显示封面、标题、作者、类型和发布时间。封面上的标签：

- {ui.discover.new}：发布不到 14 天；
- {ui.library.sensitivePill}：创作者表示故事含有敏感内容；
- 在你自己的非公开作品上，显示 {ui.discover.ownPrivate} 或 {ui.discover.ownFriends}。

你自己的新作品（最近 14 天内发布的，不论谁能看到）会排在最前面，因为 Steam 可能需要几分钟才能让所有人看到一个新作品。

{ui.library.refresh} 会重新查看创意工坊。

### 查看全部

{ui.discover.seeAll} 会分页显示所有故事（或所有模板）。可以按 {ui.discover.sort.newest}、{ui.discover.sort.topRated} 或 {ui.discover.sort.mostPlayed} 排序。{ui.discover.previous} 和 {ui.discover.next} 用来翻页。顶部的 {ui.discover.tab} 按钮可以返回。

### 故事的页面

点击一张卡片即可打开它的页面。页面上显示简介、类型、创作者、发布时间、添加人数，以及是否含有敏感内容。

- {ui.discover.steamPage} 会在 Steam 中打开这个作品。
- {ui.discover.theirCreations} 列出同一位创作者的其他故事和模板。

### 添加

在卡片上或故事的页面上点击 {ui.discover.add}。NovelWorks 会在 Steam 上订阅这个作品，然后由 Steam 下载。按钮随后会变成 {ui.discover.added}。故事下载完成后，按钮会变成 {ui.library.read}。

添加的模板会出现在游戏界面的“模板”窗口中的创意工坊标签页里。请看[模板](/novelworks-docs/zh-cn/game-ui/templates/)。

如果还没有任何作品发布，{ui.discover.tab} 会告诉你，并提供 {ui.discover.publish}。

## 我的库

{ui.library.mineTab} 列出你添加的故事和模板，分为两个标签页：故事和模板，各自显示数量。搜索框可以按标题、作者或类型查找作品。

![“我的库”标签页：你添加的故事，每个都有封面、类型、阅读按钮和 … 菜单。](/novelworks-docs/screenshots/library-my-library.png)

每张卡片显示：

- 封面、标题和类型；
- 故事含有敏感内容时，显示 {ui.library.sensitivePill}；
- Steam 下载时显示进度条。还没开始下载时显示“{tx.library.notInstalled}”。有内容正在下载时，列表每隔几秒会自动重新查看。

{ui.library.findStories}（或 {ui.library.findTemplates}）会在 Steam 中打开创意工坊。当你的库还是空的时，{ui.library.findStories} 会改为带你前往 {ui.discover.tab}。{ui.library.refresh} 会重新查看列表。

### 阅读故事

点击 {ui.library.read}。故事会像游戏一样在单独的窗口中打开。它是**只读**的：没有编辑工具，也无法从那里访问你的任何项目。

- 如果创作者表示故事含有敏感内容，会先显示一个警告，列出相关话题。点击 {ui.library.sensitive.read} 打开它，或点击 {ui.library.cancel}。
- 每个故事在这台电脑上都有自己独立的存档和已读台词，和其他故事、和你的项目都分开。
- 当故事窗口在最前面时，菜单命令会作用于你的编辑器窗口。

### 卡片的 … 菜单

- {ui.library.menu.steamPage}。
- {ui.library.menu.reset}（仅限故事）：清除你在这台电脑上这个故事的存档和已读台词。
- {ui.library.menu.report}：举报由 Steam 处理。NovelWorks 会在 Steam 中打开作品的页面，你可以在那里使用它的举报按钮。
- {ui.library.menu.unsubscribe}：作品会离开你的资料库。你可以在 Steam 上重新订阅。

### 模板

在模板标签页中，{ui.library.useTemplate} 会告诉你在哪里找到模板：在任意打开的项目中，进入游戏界面，打开“模板”窗口的创意工坊标签页。{ui.uiTemplates.new} 会把你某个项目的外观保存为模板。请看[模板](/novelworks-docs/zh-cn/game-ui/templates/)。

## 我的发布

{ui.myPublications.tab} 列出你用当前登录的 Steam 账号发布的所有故事和模板，不论谁能看到，最新的排在最前面。{ui.myPublications.filter.all}、{ui.myPublications.filter.stories} 和 {ui.myPublications.filter.templates} 这几个标签可以筛选列表。

![“我的发布”标签页：每个已发布的作品一行，显示可见范围、各项数字和编辑按钮。](/novelworks-docs/screenshots/library-my-publications.png)

每一行显示封面、标题、它是故事还是模板、谁能看到（{ui.myPublications.pill.public}、{ui.myPublications.pill.friends} 或 {ui.myPublications.pill.private}）、添加人数、点赞数，以及最后更新时间。

顶部的 {ui.myPublications.publish} 用来发布新故事：NovelWorks 会先问你要发布哪个项目。请看[发布到 Steam 创意工坊](/novelworks-docs/zh-cn/publish/steam-workshop/)。

### 每一行的 … 菜单

- {ui.myPublications.menu.steamPage}。
- {ui.myPublications.menu.copyLink}：复制作品的 Steam 地址。
- {ui.myPublications.menu.openProject}：打开发布这个作品的项目（当这个项目在这台电脑的最近项目中时）。
- {ui.myPublications.menu.delete}：Steam 不允许 NovelWorks 删除作品。会打开它的 Steam 页面，删除按钮在右下方。

### 编辑

在某一行上点击 {ui.myPublications.edit}。会打开它的页面，你可以在那里修改：

- {ui.workshop.publish.titleLabel} 和 {ui.workshop.publish.description}；
- 封面：{ui.myPublications.edit.changeCover} 会从项目的背景或 CG 中选一张，{ui.myPublications.edit.titleScreenCover} 会截取它的标题画面。这需要项目在这台电脑上：“{tx.myPublications.edit.coverNeedsProject}”
- {ui.workshop.publish.genre} 标签；
- 关于敏感内容的回答；
- {ui.workshop.visibility}。

如果是模板，不会显示类型和敏感内容的问题，封面也保持模板自己的图片。

点击 {ui.myPublications.edit.save}。如果不勾选下面的框，只有文字、图片和设置会立即更改：“{tx.myPublications.edit.saved}”

### 同时发送游戏的新版本

勾选 {ui.myPublications.edit.sendGame}，就会同时重新发送游戏，相当于一次更新。

- NovelWorks 会使用发布这个故事的项目。如果它不知道是哪个项目，请在 {ui.myPublications.edit.pickProject} 下从你的最近项目中选择一个。
- 你可以写下有哪些改动。
- 对敏感内容做出新的回答时，需要勾选这个框，因为玩家看到的警告来自游戏内部：“{tx.myPublications.edit.sensitiveNeedsGame}”

如果是模板，这个框显示为 {ui.myPublications.edit.sendTemplate}。这需要模板仍在这台电脑的“我的模板”中。

完成后：“{tx.myPublications.edit.savedWithGame}”

只有发布作品的那个 Steam 账号才能修改它。在 Steam 网站上设为“不公开列出”的故事会显示为 {ui.myPublications.pill.private}，如果你保留这个设置，它会继续保持不公开列出。

## 在演示版和 itch.io 版中

- **Steam 演示版**：项目界面上有 {ui.library.title}，但它显示 {ui.library.demo.title}，并提供 {ui.demoLimit.wishlist}。Steam 只让完整版使用完整版游戏的创意工坊，所以演示版无法读取它。
- **itch.io 版和 itch.io 演示版**：项目界面上没有资料库。

## 消息

| 消息 | 怎么做 |
|---|---|
| {tx.library.openError.notInstalled} | 等待下载完成。 |
| {tx.library.openError.damaged} | 在 Steam 中取消订阅，然后重新订阅。 |
| {tx.discover.error.steam} | 检查网络连接，然后点击 {ui.workshop.retry}。 |
| 无法取消订阅“…”。 | 确认 Steam 已打开，然后重试。 |
| 无法添加“…”。 | 确认 Steam 已打开，然后重试。 |

## 相关页面

- [发布到 Steam 创意工坊](/novelworks-docs/zh-cn/publish/steam-workshop/)
- [项目界面与新建项目](/novelworks-docs/zh-cn/getting-started/projects-screen/)
- [模板](/novelworks-docs/zh-cn/game-ui/templates/)
