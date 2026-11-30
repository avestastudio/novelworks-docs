---
title: 结束画面
description: 故事讲完时显示的画面，以及它和“结局”片段有什么不同。
---

{ui.gameUI.theEnd} 是“故事结束时显示”的：当游戏走到某个场景的末尾，后面没有任何内容时就会出现。它**不是**[结局片段](/novelworks-docs/zh-cn/branching/endings/)的画面，后者会显示结局的名称。

## 你可以修改什么

- {ui.gameUIInspector.text}：用大号字显示的标题。默认是“完”。如果你把它清空，就不会显示标题。
- {ui.gameUIInspector.backgroundColor}：一种纯色，默认是黑色。
- {ui.gameUIInspector.skinBackground}：可选。它会盖住整个画面，叠在背景颜色之上。请看[图片皮肤](/novelworks-docs/zh-cn/game-ui/picture-skin/)。
- {ui.gameUIInspector.textColor}：默认是“{tx.gameUIInspector.sameAsTheTextColor}”。

在标题下方，游戏会显示“{tx.game.returnToTitle}”。这行文字不能修改，点击一下就会把玩家带回标题画面。

## 结局之后的制作人员名单

如果你开启了[制作人员名单](/novelworks-docs/zh-cn/game-ui/credits/)和{ui.credits.afterEnding}，玩家点击离开结局时，名单就会滚动播放。这对这个画面和[结局片段](/novelworks-docs/zh-cn/branching/endings/)都有效。名单关闭后，游戏会回到标题画面。
