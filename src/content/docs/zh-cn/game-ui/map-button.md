---
title: 地图按钮
description: 打开地图的按钮，以及它的外观。
---

{ui.gameUI.mapButton} 画面就是打开[地图](/novelworks-docs/zh-cn/features/map/)的按钮的外观。它需要地图功能。功能关闭时，这个页面会说明这一点，并提供打开功能库的入口。

## 你可以修改什么

- {ui.gameUIInspector.label}：按钮上的文字和暂停菜单里这一项的文字。默认是“{tx.theme.map}”。
- {ui.gameUIInspector.cornerOfTheScreen}：左上（默认）、右上、左下或右下。
- {ui.gameUIInspector.buttonStyle}：默认是“{tx.gameUIInspector.sameAsFontsColors}”。
- {ui.gameUIInspector.skinChoiceButtons}：默认使用在 {ui.gameUI.fontsColors} 中设置的按钮图片（如果有的话）。你可以给这个画面单独设置一张图片，或者保留它的颜色。请看[图片皮肤](/novelworks-docs/zh-cn/game-ui/picture-skin/)。

这个按钮使用对话框的颜色，它的颜色不能单独设置。

## 玩家能得到什么

玩家也可以从暂停菜单打开地图，或者按 **M** 键。在地图上，一个外观相同的 {rt.game.back} 按钮会带他们回到原来的地方。

按钮何时显示是地图的一项设置（始终显示，或在剧情第一次展示地图之后）。请参阅[地图](/novelworks-docs/zh-cn/features/map/)。
