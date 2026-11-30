---
title: 免费演示版
description: NovelWorks 演示版能做什么、不能做什么，以及它与完整版的关系。
---

**NovelWorks Demo** 是免费版本。你可以使用完整的编辑器和试玩模式，所以能从头到尾制作并测试一个游戏。

## 限制：导出的游戏最多 5 个场景

在演示版里，**只要场景不超过 5 个**并且不超出下面的限制，你就可以导出游戏。统计的场景就是{ui.leftPanel.scenes}标签页里列出的那些。（地图工作区自带的隐藏场景不计算在内。）

如果你的项目超出了这些限制，文件菜单里的{ui.native.menu.exportForWeb}，或者顶栏 {ui.workshop.menu.button} 菜单里的 {ui.topBar.exportZip}，都会打开一个标题为{ui.demoExportDialog.exportYourGame}的窗口。它会说明哪里超出了限制：场景数量，以及其他超出演示版的内容。它提供两个按钮：

- {ui.demoExportDialog.getTheFullVersion}会打开 NovelWorks 页面，你可以在那里获取完整版。在 Steam 演示版中，这个按钮是{ui.demoLimit.wishlist}。
- {ui.demoExportDialog.notNow}会关闭窗口。

编辑和试玩时，场景、片段和图片的数量不受限制。想导出更长的游戏，请删除一些场景，或者获取完整版。

## 在演示版中可以添加多少

演示版开放所有功能，但你添加的内容不能超过下表：

| 内容 | 演示版允许 |
|---|---|
| 角色 | 3 |
| 每个角色的服装 | 2 |
| 效果 | 25 种中的 10 种：两种登场、两种退场、两种反应、两种画面效果和两种转场 |
| 粒子 | 5 种中的 2 种：雨和雪 |
| 每个片段的镜头 | 2 |
| 声音文件 | 5 |
| 变量 | 5 |
| 物品 | 3 |

达到限制时，会有一个窗口告诉你，上面有{ui.demoLimit.continue}和一个通往完整版的按钮。不会丢失任何内容。带锁的效果仍然可以在效果窗口里试用，但不能添加到片段中。

已经超出这些限制的项目（例如用完整版做的项目）可以正常打开，你也可以继续编辑。但在符合限制之前，它不能从演示版导出。

## 导出的演示版游戏会显示什么

用演示版导出的游戏带有标记：

- 开场画面显示“**Made with NovelWorks Demo**”，而不是通常的标语；
- 游戏运行时，角落里会一直显示一个小小的 **NovelWorks Demo** 标志。

你的项目文件本身不会有任何变化，用完整版导出的游戏则没有这两种标记。

## 演示版中的 Steam 创意工坊

Steam 让每个游戏的创意工坊只属于这个游戏，而演示版在 Steam 上是一个单独的应用。所以创意工坊在 Steam 完整版里：

- 在 Steam 演示版中，{ui.workshop.menu.button} 菜单里的 {ui.workshop.menu.publish} 会打开一个标题为 {ui.workshop.demo.title} 的窗口，里面有 {ui.demoLimit.continue} 和 {ui.demoLimit.wishlist}。
- 项目界面的 {ui.library.title} 会显示 {ui.library.demo.title}，并带有 {ui.demoLimit.wishlist}。
- itch.io 演示版既没有创意工坊这一项，也没有资料库。

请看[发布到 Steam 创意工坊](/novelworks-docs/zh-cn/publish/steam-workshop/)和[资料库、发现和我的发布](/novelworks-docs/zh-cn/publish/workshop-library/)。

## 演示版和完整版一起用

- 两个版本使用**相同的项目格式**。在演示版里做的项目可以不做任何改动直接在完整版里打开，反过来也一样。
- 演示版和完整版可以并排安装，所以你可以两个都留着。演示版有自己的设置和自己的最近项目列表，也绝不会动完整版的许可证。它的窗口和“关于”窗口的标题都是 **NovelWorks Demo**。
- 想去掉这些限制和标记，请获取完整版，并参阅[安装与激活](/novelworks-docs/zh-cn/getting-started/install-and-activate/)。
