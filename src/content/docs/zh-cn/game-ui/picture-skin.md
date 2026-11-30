---
title: "图片皮肤"
description: 用你自己的图片来绘制游戏的按钮和边框，并给菜单画面加上背景图片。
---

有了图片皮肤，你就可以用自己的图片来绘制游戏的按钮和边框，而不是只用纯色。只需设置一次，每个画面都会使用它。之后，每个画面可以保留它、使用自己的图片，或者回到它的颜色。

## 设置图片皮肤

1. 在{ui.topBar.gameUI}模式下，点击画面列表中的{ui.gameUI.fontsColors}。
2. 找到{ui.gameUIInspector.skinTitle}部分。
3. 在{ui.gameUIInspector.skinButton}下，点击{ui.gameUIInspector.choose_c7f937}，选择一张类型为{ui.assetTypes.uI}的图片，或导入一张新图片（它会获得这个类型）。
4. 在{ui.gameUIInspector.skinPanel}下，用同样的方法为边框选图。

![“字体和颜色”中的图片皮肤部分：一张按钮图片、一张边框图片，以及使用它们的预览。](/novelworks-docs/screenshots/picture-skin-fonts-colors.png)

- **按钮的图片**用于菜单、选择、快捷菜单、标题画面和其他画面中的按钮。
- **边框的图片**用于菜单、存档栏位、提示，以及使用颜色背景时的对话框。

没有图片时，按钮使用按钮样式和颜色，边框使用它们的颜色，和以前一样。

### 指针下的按钮

选好按钮图片后，会出现第二个栏位：{ui.gameUIInspector.skinButtonHover}。它是可选的。你可以在这里选第二张图片，例如更亮一些的按钮。当指针停在按钮上，或者玩家用键盘移到这个按钮时，游戏会显示它。没有这张图片时，按钮保持同一张图片。

### 保持大小的角

按钮和边框有各种尺寸。为了不让你的图片看起来被压扁，请保持{ui.gameUIInspector.skinKeepCorners}开启（默认开启）：四个角保持原来的大小，只有边缘和中间部分会拉伸。

- {ui.gameUIInspector.skinCornerSize}：图片中有多少算作角，从图片的 1 到 50 %（默认 25 %）。设置时，让每个角刚好包含你完整的装饰或圆角。
- 关闭这个开关后，整张图片会拉伸到每个按钮或边框的大小。

中间朴素、四角有装饰的图片效果最好。图片中透明的部分仍然保持透明。

## 每个画面：自己的图片或颜色

带有按钮或边框的画面有一个{ui.gameUIInspector.skinChoiceButtons}选项，有些还有一个{ui.gameUIInspector.skinChoiceFrame}选项。每个选项都有三种选择：

- {ui.gameUIInspector.skinGeneral}（默认）：在{ui.gameUI.fontsColors}中设置的图片。如果还没有设置，画面会使用它的颜色。
- {ui.gameUIInspector.skinOwn}：只用于这个画面的图片。在出现的栏位中选择它。这些栏位和{ui.gameUI.fontsColors}中的一样：按钮有指针悬停时的图片，还有角的设置。

- {ui.gameUIInspector.skinNone}：这个画面不使用图片，而使用下面设置的颜色。

| 画面 | 按钮 | 边框 |
|---|---|---|
| {ui.gameUI.titleScreen} | 是 | |
| {ui.gameUI.choices} | 是 | |
| {ui.gameUI.pauseMenu} | 是 | 是 |
| {ui.gameUI.saveLoad} | 是 | 是（存档栏位） |
| {ui.gameUI.history} | 是 | |
| {ui.gameUI.options} | 是 | |
| {ui.quickMenu.title} | 是 | |
| {ui.gameUI.inventory} | 是 | 是 |
| {ui.gameUI.mapButton} | 是 | |
| {ui.gameUI.notices} | | 是 |
| {ui.gameUI.contentWarning} | 是 | |
| {ui.gameUI.credits} | 是 | |
| {ui.gameUI.chapters} | 是 | |

如果你选择了{ui.gameUIInspector.skinOwn}但还没有选图片，画面不会改变。

![暂停菜单画面：它的按钮和边框使用通用皮肤，右侧面板显示三种选择。](/novelworks-docs/screenshots/picture-skin-pause-menu.png)

### 对话框

当对话框使用{ui.gameUIInspector.color}背景，并且{ui.gameUI.fontsColors}中有边框图片时，对话框会使用这张边框图片。这时它的背景部分会提供{ui.gameUIInspector.skinGeneral}或{ui.gameUIInspector.skinNone}。当对话框使用自己的{ui.gameUIInspector.image}时，以这张图片为准。请看[对话框](/novelworks-docs/zh-cn/game-ui/dialogue-box/)。

## 菜单画面的背景图片

这些画面可以有{ui.gameUIInspector.skinBackground}：{ui.gameUI.saveLoad}、{ui.gameUI.history}、{ui.gameUI.options}、{ui.gameUI.theEnd}、{ui.gameUI.contentWarning}、{ui.gameUI.credits}和{ui.gameUI.chapters}。

选择一张背景或界面图片。它会铺满整个画面，位于背景颜色之上、按钮和文字之下。如果图片的比例和画面不同，它的边缘会被裁掉。没有图片时，画面显示它的背景颜色。

标题画面有自己的背景设置。请看[标题画面](/novelworks-docs/zh-cn/game-ui/title-screen/)。

## 特殊情况和限制

- **旧项目**看起来完全一样：没有图片皮肤的项目在所有地方都保留原来的颜色。
- **开启高对比度时**。在游戏选项中开启{rt.optionsScreen.highContrast}的玩家看不到皮肤图片和背景图片：按钮和边框会改为白色轮廓，让一切都清楚易见。请看[选项与无障碍](/novelworks-docs/zh-cn/player/options-and-accessibility/)。
- **删除图片后**。如果你删除了皮肤用到的图片，它会被移除。原本把它当作自己图片的画面会重新跟随通用皮肤。
- **导出**。皮肤图片和背景图片会放进你导出的游戏。
- **模板**。模板可以保留你的图片皮肤和背景图片，连同图片本身一起。请看[模板](/novelworks-docs/zh-cn/game-ui/templates/)。

## 相关页面

- [字体和颜色](/novelworks-docs/zh-cn/game-ui/fonts-and-colors/)
- [游戏界面概览](/novelworks-docs/zh-cn/game-ui/game-ui-editor/)
- [模板](/novelworks-docs/zh-cn/game-ui/templates/)
