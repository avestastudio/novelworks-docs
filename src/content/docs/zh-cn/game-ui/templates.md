---
title: "模板：一键换上整套外观"
description: 一键给你的游戏换上整套外观，并把你自己的外观保存为模板，在所有项目中使用。
---

模板是游戏的一整套外观：字体、颜色、对话框、标题画面、各个菜单以及它们的图片。只需点击一下就能应用。你也可以把自己的外观保存为模板，在其他项目里再次使用。

模板只改变外观。你的剧情、角色和背景都保持不变。

## 打开模板窗口

在{ui.topBar.gameUI}模式下，点击左侧画面列表顶部的{ui.uiTemplates.open}。

![模板窗口：左边是模板卡片，右边是套用所选模板后的游戏预览。](/novelworks-docs/screenshots/templates-window.png)

窗口有三个标签页：

- {ui.uiTemplates.tabBuiltin}：NovelWorks 自带的外观：{ui.uiTemplates.look.classic}、{ui.uiTemplates.look.darkNight}、{ui.uiTemplates.look.soft}和{ui.uiTemplates.look.minimal}。
- {ui.uiTemplates.tabMineLoading}：你保存的模板。名称旁边会显示模板的数量。
- {ui.uiTemplates.tabWorkshopSteam}：来自 Steam 创意工坊的模板，只在 Steam 版中可用（见下文）。

每张卡片都会显示这套外观的小图：背景颜色、按钮和对话框。如果模板带有自己的按钮和边框图片，卡片会显示这些真实的图片。

## 试用并应用模板

1. 点击一张卡片。右边的预览{ui.uiTemplates.previewLabel}会显示你的游戏换上这套外观后的样子：一句对话上方的暂停菜单。此时你的项目还没有任何改动。
2. 点击其他卡片进行比较。在你选定之前，窗口底部会显示“{tx.uiTemplates.pickOne}”
3. 点击{ui.uiTemplates.apply}。窗口会关闭，你的游戏换上新的外观。

{ui.uiTemplates.cancel}会关闭窗口，不做任何改动。

想要恢复，点击{ui.topBar.undo}或按 **Cmd+Z** / **Ctrl+Z**：整个模板算作一步，所以撤销一次就能找回之前的外观。

## 模板会改变什么

- **NovelWorks 自带的外观**会改变字体、颜色、按钮样式、对话框的位置、大小和颜色，以及标题画面的背景颜色。它不带图片，也绝不会拿走你的图片：你的图片皮肤和各个画面的图片都会保留。
- **你自己的模板**会改变它保存的每个部分（见下文）。它的图片会被复制到你项目的素材中。你的项目里已有的图片（同一个文件）不会再复制一次。

应用模板之后，你仍然可以逐个画面手动修改任何设置。

## 把我的外观保存为模板

如果你喜欢游戏现在的外观，可以把它留给你的其他游戏：

1. 在{ui.topBar.gameUI}模式下，点击{ui.uiTemplates.open}按钮下方的{ui.uiTemplates.new}。你也可以在模板窗口{ui.uiTemplates.tabMineLoading}标签页的末尾点击{ui.uiTemplates.saveCurrent}。
2. {ui.uiTemplates.saveTitle}窗口会打开。在{ui.uiTemplates.name}下输入一个名称（最多 60 个字符）。NovelWorks 会根据你的游戏标题建议一个名称。
3. 在{ui.uiTemplates.keeps}下，取消勾选你不想保留的部分：
   - {ui.uiTemplates.part.fontsColors}：字体、文字颜色、主色和按钮样式；
   - {ui.uiTemplates.part.skin}：请看[图片皮肤](/novelworks-docs/zh-cn/game-ui/picture-skin/)；
   - {ui.uiTemplates.part.dialogue}：它的位置、大小、背景、姓名和头像设置；
   - {ui.uiTemplates.part.title}：它的背景和按钮样式；
   - {ui.uiTemplates.part.menus}：其他画面、快捷菜单和提示的颜色与按钮样式。
4. 点击{ui.uiTemplates.save}。

![“把我的外观保存为模板”窗口：名称，以及模板可以保留的五个部分。](/novelworks-docs/screenshots/templates-save-my-look.png)

模板用到的图片会被复制进模板里。之后，你的模板就会出现在所有项目的{ui.uiTemplates.tabMineLoading}中。

模板绝不会保存你的剧情：不含标志、标题音乐、制作人员名单，也不含按钮名称。

你也可以在项目界面里制作模板，而不必打开项目：在那里点击{ui.uiTemplates.new}，然后选择你想保留其外观的项目。请看[项目界面](/novelworks-docs/zh-cn/getting-started/projects-screen/)。

## 删除模板

在{ui.uiTemplates.tabMineLoading}中，点击卡片上的小叉（{ui.uiTemplates.delete}）。NovelWorks 会先询问：“{tx.uiTemplates.deleteMessage}”

模板不能重命名。想改名的话，用新名称再保存一次你的外观，然后删除旧的模板。

## 用一套外观开始新项目

创建项目时，你可以选择一套 NovelWorks 外观或你的某个模板，让项目一开始就使用它。请看[项目界面](/novelworks-docs/zh-cn/getting-started/projects-screen/)。

## 来自创意工坊的模板

创意工坊只在 NovelWorks 的 Steam 版中提供。在 itch.io 版和演示版中，{ui.uiTemplates.tabWorkshopSteam}标签页是灰色的。

在 Steam 版中，{ui.uiTemplates.tabWorkshopSteam}标签页会显示：

- {ui.uiTemplates.newOnWorkshop}：创意工坊上最多三个你还没添加的最新模板。点击其中一个的{ui.discover.add}。Steam 会下载它，然后它会出现在下面的列表中。点击它的图片可以在 Steam 中打开它的页面。
- {ui.uiTemplates.addedOnWorkshop}：你添加（订阅）的模板。试用和应用的方法与你自己的模板相同。
- {ui.uiTemplates.findTemplates}会在 Steam 中打开创意工坊，让你寻找更多模板。

如果 Steam 没有打开，标签页会提示你。打开 Steam，然后点击{ui.workshop.retry}。

### 分享你的模板

在 Steam 版中，{ui.uiTemplates.tabMineLoading}的每张卡片上都有一个分享按钮（{ui.uiTemplates.share}）。它只分享游戏的外观，绝不会分享你的剧情或角色。

1. 点击卡片上的分享按钮。
2. 检查{ui.uiTemplates.shareName}，如果愿意，可以写一段{ui.workshop.publish.description}。
3. 选择{ui.uiTemplates.shareVisibility}：{ui.workshop.visibility.public}、{ui.workshop.visibility.friends}或{ui.workshop.visibility.private}。
4. 点击{ui.uiTemplates.shareButton}。分享即表示你接受 Steam 创意工坊协议。

关于创意工坊如何运作，请看[发布到 Steam 创意工坊](/novelworks-docs/zh-cn/publish/steam-workshop/)。

## 特殊情况和限制

- 用更新版本的 NovelWorks 制作的模板会显示“{tx.uiTemplates.tooNew}”，无法应用。
- 模板中缺失的图片会被跳过：模板会在没有这张图片的情况下应用。
- 预览最多显示一个模板的 50 张图片，总共 20 MB，且单张图片不超过 8 MB。预览中缺少的图片仍然会被应用。

## 提示信息

- “{tx.uiTemplates.couldNotApply}”：模板文件已损坏。你的项目不会被改动。
- “{tx.uiTemplates.listError}”：NovelWorks 无法读取你的模板文件夹。
- “{tx.uiTemplates.workshopNeedsSteam}”：在 itch.io 版（完整版和演示版）中，鼠标指向灰色的创意工坊标签页时显示。
- “{tx.uiTemplates.workshopNeedsFull}”：在 Steam 演示版中，鼠标指向灰色的创意工坊标签页时显示。

## 相关页面

- [图片皮肤](/novelworks-docs/zh-cn/game-ui/picture-skin/)
- [游戏界面概览](/novelworks-docs/zh-cn/game-ui/game-ui-editor/)
- [库、发现和我的发布](/novelworks-docs/zh-cn/publish/workshop-library/)
