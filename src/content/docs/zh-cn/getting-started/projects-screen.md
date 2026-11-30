---
title: 项目界面与新建项目
description: 打开、查找和新建项目，以及项目文件夹里有什么。
---

**项目界面**是 NovelWorks 启动时最先看到的画面，你也可以点击顶部栏里的返回箭头回到这里。

## 项目列表

列表显示你的**最近项目**，最新的在最前面，最多 30 个。每一行显示：

- 一张图片：最后保存的游戏画面；如果没有，就是第一个背景；如果项目还没有图片，就是 NovelWorks 标志；
- 项目名称和它所在的文件夹；
- 你上次打开它的时间。

点击一行即可打开项目。

列表上方有：

- {ui.projectHub.open}：从你的电脑里打开一个项目文件夹。快捷键在 Mac 上是 **Cmd+O**，在 Windows 上是 **Ctrl+O**。
- {ui.projectHub.newProject}：开始一个新项目（**Cmd+N** / **Ctrl+N**）。
- {ui.uiTemplates.new}：把你某个项目的外观保存为模板，供你的所有项目使用。只要你至少有一个项目，它就会出现。由你选择项目；这个项目不会被打开，也不会被修改。请看[模板](/novelworks-docs/zh-cn/game-ui/templates/)。
- 搜索框（{ui.projectHub.searchProjects}）按名称或文件夹筛选。**Esc** 会清空搜索，向下箭头会跳到第一个结果。

每一行上的 **…** 按钮（或在行上点右键）会打开一个菜单：

- {ui.projectHub.open_ed077f}；
- Mac 上是{ui.projectHub.showInFinder}，Windows 上是{ui.projectHub.showInExplorer}；
- 在 Steam 版中，{ui.workshop.menu.publish}：为项目已保存的版本打开发布窗口，不需要打开项目。在你填写窗口并确认之前，什么都不会发送。在 Steam 演示版中，它会说明发布功能在完整版里。找不到项目文件夹时，这一项会变成灰色。请看[发布到 Steam 创意工坊](/novelworks-docs/zh-cn/publish/steam-workshop/)；
- {ui.projectHub.removeFromList}：只把项目从这个列表里移除。

如果你移动或删除了某个项目文件夹，它的那一行会变灰，并显示{ui.projectHub.folderNotFound}。点击{ui.projectHub.locate}，再选择文件夹的新位置。

屏幕左侧还有{ui.projectHub.reportABug}、版本号，以及在 itch.io 完整版尚未激活时出现的{ui.projectHub.activateNovelWorks}。

## 资料库（Steam 版）

在 Steam 版中，左栏的 {ui.projectHub.projects} 下面还有第二个部分：{ui.library.title}。它旁边的数字表示自你上次查看以来，创意工坊新发布了多少内容。资料库有三个标签页：

- {ui.discover.tab}：Steam 创意工坊里最新的故事和模板，一键就能添加；
- {ui.library.mineTab}：你添加的故事（在单独的窗口里阅读，只能读不能改），以及你添加的模板；
- {ui.myPublications.tab}：你发布过的所有内容，每一项都有一个 {ui.myPublications.edit} 按钮。

请看[资料库、发现和我的发布](/novelworks-docs/zh-cn/publish/workshop-library/)。在 Steam 演示版中，资料库只会说明它在完整版里。itch.io 版没有资料库。

## 新建项目

点击{ui.projectHub.newProject}。

![“新建项目”窗口：左边是可选的外观，下面是你自己的模板；右边是功能，以及项目的名称和位置。](/novelworks-docs/screenshots/new-project-look.png)

1. 输入{ui.newProjectScreen.projectName}。NovelWorks 会去掉文件夹名里不能包含的字符（`/ \ : * ? " < > |`），如果名称为空或已被占用，会告诉你。
2. 检查{ui.newProjectScreen.location}。它一开始是你上次用过的位置，或者是“文档 → NovelWorks”。点击{ui.newProjectScreen.browse}可以选择别的位置。{ui.newProjectScreen.willBeCreatedIn}这一行会显示最终的文件夹。
3. 选择一个{ui.newProjectScreen.look}：菜单和对话框的风格。从 NovelWorks 自带的外观中选一个（{ui.uiTemplates.look.classic}、{ui.uiTemplates.look.darkNight}、{ui.uiTemplates.look.soft}或{ui.uiTemplates.look.minimal}），或者在{ui.uiTemplates.tabMineLoading}下面选一个你保存过的模板。一开始选中的是{ui.uiTemplates.look.classic}。如果用的是你自己的模板，它的图片会被复制到新项目的 `assets` 文件夹里。之后你可以在游戏界面里更换外观。请看[模板](/novelworks-docs/zh-cn/game-ui/templates/)。如果某个保存的模板无法读取，NovelWorks 会显示“{tx.native.ipc.lookNotUsable}”，并且不会创建任何东西。
4. 可以勾选你的游戏需要的{ui.newProjectScreen.features}：{ui.shared.features.inventory}和{ui.shared.features.map}。它们默认都是关闭的，之后你可以随时打开或关闭，不会丢失任何内容。
5. 点击{ui.newProjectScreen.createProject}（或按 **Enter**）。按 **Esc** 取消。

NovelWorks 会创建文件夹，里面有一个 `project.json` 文件和一个 `assets` 文件夹（是空的，除非你选的外观带了图片），然后打开项目。项目里有一个场景“{tx.shared.project.firstScene}”，其中有一句空的对话。第一次生成备份时，会出现一个 `backups` 文件夹。

## 项目文件夹里有什么

- `project.json`：你的整个故事，都在这一个文件里。
- `assets`：你导入的图片、视频和声音。
- `backups`：`project.json` 的早期版本（请看[保存、备份与撤销](/novelworks-docs/zh-cn/getting-started/saving-and-undo/)）。

要把项目复制到另一台电脑，请复制整个文件夹。之后你可以用{ui.projectHub.open}打开它。

## 旧项目和新项目

- 用**旧**版本 NovelWorks 做的项目可以正常打开。升级之前，NovelWorks 会在 `backups` 里保存一份原件的完整副本，并显示一个带有{ui.store.showCopy}的提示条。在你保存之前，磁盘上不会有任何改动。
- 用**更新**版本的 NovelWorks 保存的项目无法打开。请先更新 NovelWorks。
