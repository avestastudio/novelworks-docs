---
title: プレイヤーオプション
description: プレイヤーが文字サイズ、速度、フォント、コントラストを選ぶ画面と、制作者が決められることです。
---

「{ui.gameUI.options}」画面では、プレイヤーがゲームを自分に合わせて調整します。制作者が決められるのは見た目です。オプションの項目はどのゲームでも同じで、非表示にすることはできません。3つの音量は、ゲームにサウンドがあるときだけ表示されます。

## 変更できること

「{ui.gameUIInspector.screen}」の下:

- 「{ui.gameUIInspector.backgroundColor}」:初期設定はタイトル画面の色で、少し透けています。
- 「{ui.gameUIInspector.textColor}」:初期設定は「{tx.gameUIInspector.sameAsTheTextColor}」です。
- 「{ui.gameUIInspector.buttonStyle}」:ボタンのスタイルです。
- 「{ui.gameUIInspector.skinChoiceButtons}」:初期設定では、「{ui.gameUI.fontsColors}」で選んだボタンの画像があれば、それを使います。この画面だけの画像にすることも、色のままにすることもできます。[画像スキン](/novelworks-docs/ja/game-ui/picture-skin/)を参照してください。
- 「{ui.gameUIInspector.skinBackground}」:任意です。背景色の上から、画面全体をおおいます。[画像スキン](/novelworks-docs/ja/game-ui/picture-skin/)を参照してください。

## プレイヤーが選べること

| オプション | 選択肢 |
|---|---|
| 文字サイズ | 標準、大、特大 |
| テキスト速度 | 遅い、標準、速い、とても速い、即時 |
| オート速度 | 遅い、標準、速い |
| ディスレクシア対応フォント | オン、オフ |
| ハイコントラスト | オン、オフ |
| {rt.optionsScreen.musicVolume}、{rt.optionsScreen.soundVolume}、{rt.optionsScreen.voiceVolume}（ゲームにサウンドがあるときだけ） | 0〜100、5刻み |

サンプルのセリフで、文字の見え方を確認できます。{rt.optionsScreen.defaults}ですべてが元に戻ります。変更はすぐに反映されます。変更はゲームUIより**優先**され、そのプレイヤーにだけ適用され、ブラウザの中にゲームごとに保存されます。

プレイヤーがテキスト速度を選んでおらず、システムで視覚効果の軽減が求められている場合、テキストは即時に表示されます。

各オプションの詳細と、プレイヤーがこの画面を開く方法は、[オプションとアクセシビリティ](/novelworks-docs/ja/player/options-and-accessibility/)を参照してください。

## プレイヤーが見つける場所

タイトル画面とポーズメニューの「{rt.game.options}」ボタン、そして(表示している場合は)クイックメニューのオプションボタンです。Esc で閉じます。
