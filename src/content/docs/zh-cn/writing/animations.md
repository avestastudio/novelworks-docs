---
title: "动画：PNG 序列和 Live2D"
description: 把 Live2D 或任何动画软件导出的一文件夹带编号的 PNG 图片变成一张动图，或直接导入 GIF 或动态 WebP。
---

一个会动的角色、一团闪烁的火焰、一块一闪一闪的招牌：只要你的动画软件能把动画存成图片，NovelWorks 就能播放它。{ui.leftPanel.assets}标签页中的动画按钮可以把一个装满带编号 PNG 图片的文件夹（“PNG 序列”）变成**一张动图**。在游戏中，它会像 GIF 一样循环播放，你可以像使用其他图片一样使用它。

- 画质保持不变：图片不会被再次压缩。
- 透明度会保留，所以角色周围的背景仍然是透明的。
- 你可以把它用作角色的表情、背景、CG 或道具。

NovelWorks 不能打开动画软件的项目文件（例如 Live2D 模型）。你要先在那个软件里把动画导出为图片，再把这些图片带进 NovelWorks。

## 从动画软件导出 PNG 序列

Live2D Cubism Editor、Spine 和大多数动画软件都能把动画导出为一系列 PNG 图片，每一帧一张。每个软件的做法都不一样：在它的帮助里查找“导出”和“PNG 序列”（或“图像序列”）。NovelWorks 需要的是：

- **PNG 图片**，每帧一张，全部放在**同一个文件夹**里。这个文件夹里不要放其他东西：里面的每个 PNG 文件都会成为一帧。
- **带编号的文件名**，例如 `frame_001.png`、`frame_002.png`……NovelWorks 按编号顺序播放它们，所以 `frame_2` 排在 `frame_10` 前面。
- **每张图片的尺寸和格式都相同**。用同样的设置一次性全部导出。
- 如果动画要叠在别的东西上（例如角色叠在背景上），要用**透明背景**。
- 记下动画的速度（每秒多少张图片）。NovelWorks 会问你。

你的软件也许还能导出视频。视频也可以作为角色的表情，前提是背景透明的 WebM：请看[过场动画和视频角色](/novelworks-docs/zh-cn/writing/cinematics-and-video/)。

## 导入动画

1. 打开左侧的{ui.leftPanel.assets}标签页。
2. 点击{ui.assetsTab.import}旁边的小场记板按钮。它的提示写着“{tx.assetsTab.importAnimationHelp}”。
3. 选择要导入的内容：
   - **在 Mac 上**，选择图片所在的文件夹。
   - **在 Windows 上**，选择文件夹中的**任意一张图片**。如果图片的文件名以数字结尾，并且文件夹里另一个 PNG 的文件名相同、只是数字不同（`Breathing_001.png`、`Breathing_002.png`），NovelWorks 就会读取整个文件夹。
4. 一个窗口会显示文件夹的名称、图片的数量和尺寸，并询问动画要以多快的速度播放。点击你在动画软件中设置的速度：每秒 **24**、**30** 或 **60** 张图片。通常选 30。{ui.animationImport.cancel}会在这里停止。
5. 制作动图时，编辑器会显示“{tx.animationImport.preparing}”。动画较长时可能需要一点时间。一次只制作一个动画。
6. 常规的导入窗口会打开，类型设为{ui.assetTypes.characterSprite}。检查名称和类型（如果需要，改为{ui.assetTypes.background}或{ui.assetTypes.prop}），然后确认。请看[素材](/novelworks-docs/zh-cn/writing/assets/)。

![询问动画播放速度的窗口，有三种速度可选。](/novelworks-docs/screenshots/animation-import-speed.png)

新图片会使用文件夹的名称。它是一个无限循环的动态 PNG 文件。

## 使用动画

现在，这个动画就是你项目里的一张图片，和其他图片一样：

- **作为表情**：用{ui.characterInspector.addExpression}把它加到角色上。请看[角色与表情](/novelworks-docs/zh-cn/writing/characters/)。
- **作为背景**：在片段的背景选择器中选择它。请看[布置场景](/novelworks-docs/zh-cn/writing/staging/)。
- **作为探索片段中的道具**。请看[探索](/novelworks-docs/zh-cn/features/exploration/)。

## GIF、WebP 和动态 PNG 文件

已经是动画的文件不需要用动画按钮。**动态 GIF、WebP 和 PNG 文件**可以用{ui.assetsTab.import}或直接拖到窗口上，原样导入。它们在游戏中会动起来。

如果你用动画按钮选了这类文件，NovelWorks 也会原样导入。不属于编号序列的 PNG 会作为单张图片导入。

## 限制

- 至少 **2 张图片**，最多 **1,000 张**。
- 所有图片加起来最多 **50 MB**，生成的动图也是如此。
- 只有 PNG 图片才能组成序列。文件名以点开头的文件会被忽略。
- 动画总是循环播放。它没有声音。

## 提示信息

| 提示信息 | 怎么办 |
|---|---|
| “{tx.animationImport.tooFewFrames}” | 选择一个至少有 2 张带编号文件名的 PNG 图片的文件夹。 |
| “{tx.animationImport.differentFrames}” | 用同样的尺寸和设置，一次性重新导出所有图片。 |
| 一条带有图片名称的提示，例如“无法将“…”读取为 PNG 图片。” | 这个文件已损坏，或者不是真正的 PNG，或者它本身已经是动态 PNG。重新导出它，或把它从文件夹中移除。 |
| “{tx.animationImport.unreadableAny}” | 同上，适用于 NovelWorks 无法说出名称的图片。 |
| “{tx.animationImport.tooBig}” | 把动画导出得更小（像素更少）或更短（图片更少）。 |

## 另请参阅

- [素材](/novelworks-docs/zh-cn/writing/assets/)
- [过场动画和视频角色](/novelworks-docs/zh-cn/writing/cinematics-and-video/)
- [氛围与动态背景](/novelworks-docs/zh-cn/writing/ambience-and-animated-backgrounds/)
