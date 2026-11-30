---
title: "过场动画和视频角色"
description: 在故事中途播放一段带声音的全屏视频，并用视频给角色做表情。
---

视频在你的游戏中可以有两种用途：

- {ui.moments.cinematic}：一段带声音的全屏视频，例如片头、回忆或一场戏剧性的场面。播放结束后，故事会自动继续；
- **角色的表情**：一段循环播放的短视频，例如一个会呼吸、会眨眼的角色。它是一段背景透明的 WebM 视频。

视频也可以用作[动态背景](/novelworks-docs/zh-cn/writing/ambience-and-animated-backgrounds/)。

## 添加过场动画

过场动画是一种片段，就像一句对话或一个选择。

1. 选中视频要在其后播放的那个片段。
2. 在时间轴顶部（卡片上方）点击{ui.timeline.addOther}，然后点击{ui.moments.cinematic}。新片段会添加在选中的片段之后。
3. 游戏画面会显示“{tx.cinematic.noVideoYet}”。点击{ui.cinematic.choose}。
4. 选择项目中的一个视频，或在选择器中导入一个新视频。在这里导入的视频会成为{ui.assetTypes.cG}。选择器会显示类型为{ui.assetTypes.background}和{ui.assetTypes.cG}的视频。

设置位于右侧面板的{ui.inspectorTabs.text}标签页中。在编辑器里，游戏画面会显示视频的第一帧，并带有一个播放标志。时间轴上的卡片会显示视频的名称。

![“文本”标签页中过场动画的设置：视频、音量、音乐、跳过和过渡。](/novelworks-docs/screenshots/cinematic-settings.png)

## 过场动画的设置

| 设置 | 作用 | 新过场动画的默认值 |
|---|---|---|
| 视频，以及{ui.cinematic.change} | 要播放的视频。{tx.cinematic.formats} | 无 |
| {ui.cinematic.volume} | 视频声音的大小，从 0 到 100 %。 | 100 % |
| {ui.cinematic.stopMusic} | 视频播放时，游戏音乐会停下。到下一个片段时音乐恢复。 | 开 |
| {ui.cinematic.skippable} | 玩家可以在视频结束前跳过它。如果这段视频必须看完，就关闭它。 | 开 |
| {ui.cinematic.transition} | {ui.cinematic.fade}：视频经由黑屏淡入和淡出。{ui.cinematic.cut}：不淡入淡出。 | {ui.cinematic.fade} |

## 玩家看到的内容

- 视频在黑色背景上铺满画面，并有一条细细的进度条显示播放到了哪里。整段视频始终完整可见：如果它的比例和你的游戏不同，周围会出现黑边。
- 视频总是从头开始播放。播放结束后，故事会进入下一个片段，无需点击。
- 如果玩家可以跳过，画面上会出现{rt.game.skipCinematic}按钮。他们也可以点击，或按 **Esc**、**空格** 或 **回车**。

- 视频的声音跟随游戏选项中的{rt.optionsScreen.musicVolume}音量，再乘以你设置的音量。
- 过场动画期间，快捷菜单以及物品栏和地图按钮会隐藏。
- 在玩家无法跳过的过场动画中，**Esc** 会打开暂停菜单，视频随之暂停。如果视频在暂停菜单后面播放完了，玩家回来时故事会继续。
- 在{rt.game.auto}模式下，游戏会等视频播放完。在{rt.game.skip}模式下，可以跳过的过场动画会被跳过；遇到不能跳过的过场动画时，{rt.game.skip}会停下。
- 在网页浏览器中，玩家第一次点击或按键之前不允许播放声音。如果过场动画出现在这之前，它会无声播放，而不是不播放。

编辑器中的{ui.topBar.play}会按玩家看到的样子播放过场动画。请看[试玩你的游戏](/novelworks-docs/zh-cn/testing/play/)。

![试玩模式中正在播放的过场动画：视频铺满画面，右下角是“跳过”按钮。](/novelworks-docs/screenshots/cinematic-playing.png)

## 没有视频的过场动画

没有视频、或者视频已从项目中删除的过场动画会被跳过：游戏直接进入下一个片段。编辑器会用“{tx.shared.problems.pickCinematicVideo}”或“{tx.shared.problems.cinematicVideoDeleted}”提醒你。请看[问题](/novelworks-docs/zh-cn/testing/problems/)。

如果你删除了一个视频，用到它的过场动画就会没有视频。

## 在剧本模式中

过场动画显示为一行 `cinematic : `，后面跟着视频的名称。你不能在文本里修改它：请在右侧面板中更换视频和设置。请看[剧本模式](/novelworks-docs/zh-cn/writing/script-mode/)。

## 在导出的游戏中

每个过场动画的视频都会原样放进导出游戏的 `assets` 文件夹，不做压缩。带有大视频的网页游戏加载时间更长：当你一次导入超过 40 MB 的视频时，NovelWorks 会提醒你。请看[网页导出](/novelworks-docs/zh-cn/publish/web-export/)。

## 视频角色

角色的表情可以是一段视频，而不是一张图片。这样就可以使用 Live2D 动画，或任何由你的软件导出为视频的动画。

视频必须是**背景透明的 WebM**（带有“alpha 通道”）。只有 WebM 能保留角色周围的透明区域。

1. 在你的动画软件中，把动画导出为带透明度的 WebM 视频。每个软件的做法都不一样：请查看它的帮助。
2. 在{ui.leftPanel.characters}标签页中，选中角色并点击{ui.characterInspector.addExpression}，或点击某个表情的图片来替换它（它的提示写着{ui.characterInspector.changeImage}）。
3. 选择视频，或在选择器中导入它。你也可以用{ui.assetsTab.import}导入它，并把类型设为{ui.assetTypes.characterSprite}。

在游戏中，视频表情会无声循环播放，就像一张动图。在编辑器里，它显示第一帧。

视频表情不能穿衣服。衣橱会提示：“{tx.wardrobe.videoNoClothes}”请看[服装与衣橱](/novelworks-docs/zh-cn/writing/outfits/)。

### 角色不能使用 MP4 视频

MP4 视频不能作为角色的表情。如果你选了一个，NovelWorks 会显示一个标题为“{tx.video.mp4CharacterTitle}”的窗口，其中说明：

- “{tx.video.mp4CharacterWhy}”
- “{tx.video.mp4CharacterHow}”
- “{tx.video.mp4CharacterElsewhere}”

点击{ui.video.understood}，然后把视频重新导出为带透明度的 WebM，或者使用 GIF 或动态 WebP。你也可以把动画变成一张动图：请看[动画：PNG 序列和 Live2D](/novelworks-docs/zh-cn/writing/animations/)。

## 视频格式

| 用途 | 格式 |
|---|---|
| 过场动画 | MP4 或 WebM |
| 背景或 CG | MP4 或 WebM（循环播放，无声音） |
| 角色的表情 | 只能是背景透明的 WebM |

视频绝不会因为文件大小而被拒绝。

## 另请参阅

- [动画：PNG 序列和 Live2D](/novelworks-docs/zh-cn/writing/animations/)
- [角色与表情](/novelworks-docs/zh-cn/writing/characters/)
- [片段与对话](/novelworks-docs/zh-cn/writing/moments-and-dialogue/)
- [素材](/novelworks-docs/zh-cn/writing/assets/)
