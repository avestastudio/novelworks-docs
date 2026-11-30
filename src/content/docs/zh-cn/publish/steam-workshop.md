---
title: "发布到 Steam 创意工坊"
description: 通过“发布”菜单把你的故事分享到 Steam 创意工坊，之后再更新它，以及演示版和 itch.io 版中的情况。
---

在 NovelWorks 的 **Steam 版**中，你可以把故事发布到 Steam 创意工坊。之后，Steam 上的其他 NovelWorks 用户就可以把它添加到他们的资料库，并在 NovelWorks 中阅读。发布时需要打开 Steam。

玩家收到的是只能阅读的版本。发布窗口是这样说明的：“{tx.workshop.publish.receiveText}”

## “发布”菜单

在顶部栏中，点击 {ui.topBar.play} 旁边的 {ui.workshop.menu.button}。会打开一个小菜单：

- {ui.workshop.menu.publish} 会打开发布窗口。当你的故事已经在创意工坊上时，这一项会变成 {ui.workshop.menu.update}。
- {ui.topBar.exportZip} 会生成游戏的网页版。请看[网页导出](/novelworks-docs/zh-cn/publish/web-export/)。

![在顶部栏的“发布”按钮下打开的“发布”菜单。这个故事已经发布过，所以第一项提供的是更新。](/novelworks-docs/screenshots/publish-menu.png)

创意工坊这一项只在 Steam 版中提供。演示版和 itch.io 版会显示什么，在本页末尾有说明。

## 发布你的故事

选择 {ui.workshop.menu.publish}。会打开 {ui.workshop.publish.title} 窗口。

![发布窗口：左侧是封面，右侧是标题、简介、类型、敏感内容问题，以及谁可以看到。](/novelworks-docs/screenshots/workshop-publish-window.png)

1. **选择封面**。在 {ui.workshop.publish.cover} 下，从两个选项中选一个：
   - {ui.workshop.publish.coverPicture}：点击封面，从你的背景或 CG 中选一张，或选择 {ui.workshop.publish.noCover}。NovelWorks 一开始会使用你的第一个背景或 CG。
   - {ui.workshop.publish.coverTitleScreen}：NovelWorks 会在后台静音打开你的游戏，并截取它的标题画面。它会自动跳过“Made with NovelWorks”画面、你的片头图片和内容提示。如果你的项目没有背景也没有 CG，一开始就会选中这个选项。

   封面最宽为 1280 像素。
2. 检查 {ui.workshop.publish.titleLabel}。它一开始是你的游戏标题，最多可以有 128 个字符。
3. 填写 {ui.workshop.publish.description}，最多 8000 个字符。它会显示在 Steam 上。
4. 点击适合你故事的 {ui.workshop.publish.genre} 标签，想选几个都可以：{ui.workshop.genre.Romance}、{ui.workshop.genre.Mystery}、{ui.workshop.genre.Comedy}、{ui.workshop.genre.Drama}、{ui.workshop.genre.Fantasy}、{ui.workshop.genre.Horror}、{ui.workshop.genre.SliceOfLife} 或 {ui.workshop.genre.SciFi}。再次点击标签可以取消。
5. **回答敏感内容的问题**。这个回答是**必填**的。选择 {ui.workshop.publish.sensitiveNo}，或选择 {ui.workshop.publish.sensitiveYes} 并至少勾选一个话题：{ui.contentWarning.topic.violence}、{ui.contentWarning.topic.blood}、{ui.contentWarning.topic.death}、{ui.contentWarning.topic.suicide}、{ui.contentWarning.topic.selfHarm}、{ui.contentWarning.topic.abuse}、{ui.contentWarning.topic.horror}、{ui.contentWarning.topic.sexualContent}、{ui.contentWarning.topic.drugs}、{ui.contentWarning.topic.strongLanguage}、{ui.contentWarning.topic.flashingLights}。如果回答“有”，读者在资料库中打开故事之前，会在警告中看到这些话题。
6. 选择 {ui.workshop.visibility}：{ui.workshop.visibility.public}、{ui.workshop.visibility.friends} 或 {ui.workshop.visibility.private}。新故事一开始是 {ui.workshop.visibility.public}。
7. 点击 {ui.workshop.publish.publish}。

在表单填完之前，按钮一直是灰色的。表单下方有一行字说明还缺什么，例如“{tx.workshop.publish.needSensitive}”

在窗口底部，NovelWorks 会提醒你：“{tx.workshop.publish.agreement}”

### 发送过程中

NovelWorks 会先准备你的游戏（“{tx.workshop.progress.preparing}”），然后带着进度条把它发送到 Steam，最后显示“{tx.workshop.progress.committing}”。在完成之前，请不要关闭 NovelWorks。一次只能发送一项内容。

发送的内容是按照[网页导出](/novelworks-docs/zh-cn/publish/web-export/)相同方式准备的游戏：只包含游戏用到的图片、视频和声音，不包含你任何私人的写作资料。

### 完成之后

窗口会显示“{tx.workshop.result.storyPublished}”它还会告诉你，故事已经在 {ui.myPublications.tab} 中了，而 Steam 可能需要几分钟才会在 {ui.discover.tab} 中向其他人显示它。

- {ui.workshop.result.viewOnSteam} 会在 Steam 中打开故事的页面。
- {ui.workshop.result.done} 会关闭窗口。

如果封面无法生成，故事仍然会发布，只是没有封面，窗口会告诉你。你之后可以选择另一个封面再更新。

### Steam 创意工坊协议

Steam 要求每位创作者接受 Steam 创意工坊协议。如果你还没有接受，窗口会显示：“{tx.workshop.result.agreement}”在那之前，Steam 会一直隐藏你的故事。

## 更新你的故事

修改故事之后，在“发布”菜单中选择 {ui.workshop.menu.update}。窗口现在叫 {ui.workshop.publish.updateTitle}，一开始会填入你上次发布的内容：标题、简介、类型、敏感内容的回答和谁可以看到。什么都不会被清除。封面不会被记住：点击 {ui.workshop.publish.update} 之前请检查它，否则你的第一个背景会替换你之前选的封面。

- 如果你愿意，可以填写 {ui.workshop.publish.changeNote}（例如“{tx.workshop.publish.changeNotePlaceholder}”）。
- 点击 {ui.workshop.publish.update}。订阅者会自动收到新版本。

需要知道的是：

- NovelWorks 会在**这台电脑上**记住一个项目发布成了哪个创意工坊作品。在另一台电脑上，菜单会重新显示 {ui.workshop.menu.publish}，发布时会生成一个新故事。要在另一台电脑上更新同一个故事，请使用 {ui.myPublications.tab} → {ui.myPublications.edit}，并勾选 {ui.myPublications.edit.sendGame}。
- 只有发布故事的那个 Steam 账号才能更新它。如果登录的是另一个账号，NovelWorks 会改为发布一个新故事。
- 如果 NovelWorks 不知道上次谁可以看到这个故事，你必须重新选择：“{tx.workshop.publish.needVisibility}”它永远不会自己变成公开。
- 在 Steam 网站上设为**不公开列出**的故事，在 NovelWorks 中会显示为 {ui.workshop.visibility.private}。如果你保留 {ui.workshop.visibility.private}，那么在你发送新版本或修改它的信息时，它会继续保持不公开列出。

### 作为新故事发布

更新窗口中有一个 {ui.workshop.publish.asNew} 框。如果这个故事已经从 Steam 上删除，或者这个项目是另一个项目的副本，请勾选它。这样会生成一个新故事，创意工坊上已有的故事不会改变。

如果更新因为 Steam 无法接收而失败，窗口也会提供同样的按钮。

你也可以在 {ui.myPublications.tab} 中修改故事的信息（标题、简介、封面、类型、谁可以看到），而不用重新发送游戏。请看[资料库、发现和我的发布](/novelworks-docs/zh-cn/publish/workshop-library/)。

## 从项目界面发布

你不必打开项目就能发布它。

- 在项目界面上，点击项目那一行的 **…**（或右键点击它），然后选择 {ui.workshop.menu.publish}。
- 或者，在 {ui.library.title} 中，点击 {ui.myPublications.tab} 里的 {ui.myPublications.publish}（还没有发布任何故事时，也可以点击 {ui.discover.tab} 里的 {ui.discover.publish}），然后选择项目。

会打开同样的发布窗口。NovelWorks 会发布项目**保存过的**版本，直接从项目文件夹读取。项目不会被打开，也不会被修改。这种情况下，你不能为封面导入新图片：请选择项目中已有的图片，或使用标题画面截图。

如果项目在某个窗口中打开着，并且有未保存的更改，NovelWorks 会拒绝发布：“{tx.workshop.error.unsaved}”

## 如果没有发送成功

| 消息 | 怎么做 |
|---|---|
| 项目的 assets 文件夹中缺少故事使用的图片或视频：… | 消息会列出缺少的文件。重新导入它们，然后再发布。没有向 Steam 发送任何内容。 |
| {tx.workshop.error.steamClosed} | 打开 Steam，然后重试。如果窗口是在 Steam 关闭时打开的，窗口里会有一个 {ui.workshop.retry} 按钮。 |
| {tx.workshop.error.steam} | 检查你的网络连接。如果是更新，你也可以试试 {ui.workshop.publish.asNew}。 |
| {tx.workshop.error.export} | 保存你的项目，然后重试。 |
| {tx.workshop.error.notOwner} | 用发布它的账号登录 Steam。 |
| {tx.workshop.error.busy} | 等待当前的发送完成。 |
| {tx.workshop.error.unsaved} | 保存项目，或在项目内发布。 |

缺少文件的故事永远不会被发送：否则玩家会看到空白的背景或视频。

## 在演示版和 itch.io 版中

- **Steam 演示版**：“发布”菜单中会显示 {ui.workshop.menu.publish}，但它打开的窗口标题是 {ui.workshop.demo.title}，并提供 {ui.demoLimit.continue} 和 {ui.demoLimit.wishlist}。你的项目在完整版中可以原样打开。
- **itch.io 版和 itch.io 演示版**：“发布”菜单中只有 {ui.topBar.exportZip}。要分享你的游戏，请看[网页导出](/novelworks-docs/zh-cn/publish/web-export/)和[在 itch.io 上发布](/novelworks-docs/zh-cn/publish/itch-io/)。

## 创意工坊上的模板

你也可以在创意工坊上分享你的游戏界面模板。请看[模板](/novelworks-docs/zh-cn/game-ui/templates/)。

## 相关页面

- [资料库、发现和我的发布](/novelworks-docs/zh-cn/publish/workshop-library/)
- [内容提示](/novelworks-docs/zh-cn/game-ui/content-warning/)
- [网页导出](/novelworks-docs/zh-cn/publish/web-export/)
- [免费演示版](/novelworks-docs/zh-cn/getting-started/demo-edition/)
