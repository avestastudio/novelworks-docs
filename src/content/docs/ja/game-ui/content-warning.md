---
title: コンテンツに関する警告
description: 始める前に、センシティブな内容についてプレイヤーに知らせます。
---

「{ui.gameUI.contentWarning}」は、イントロの画像のあと、タイトル画面の前に表示されます。プレイヤーはこれを読んで、「{rt.game.continue}」をクリックします。

## オンにする

「{ui.contentWarning.enabled}」をオンにします。初期設定はオフです。

## 表示する内容

- 「{ui.contentWarning.topics}」:11個のトピックから選んでチェックします。暴力、流血、死、自殺、自傷、虐待、ホラー、性的な内容、薬物、強い言葉、点滅する光です。チェックしたものが、プレイヤーの画面の「{tx.contentWarning.contains}」の下に、いつもこの順番で並びます。
- 「{ui.contentWarning.message}」:一覧の下に表示される自由な文章です。たとえば、やさしい一言や相談先の案内などです。省略できます。

## 表示されるタイミング

「{ui.contentWarning.when}」の下:

- 「{ui.contentWarning.firstLaunch}」(初期設定):各プレイヤーが、ゲームを初めて起動したときに表示されます。ブラウザに記憶されます。
- 「{ui.contentWarning.everyLaunch}」:ゲームを起動するたびに表示されます。

エディターのプレイモードでは、プレイを押すたびに表示されます。

## 見た目

「{ui.gameUIInspector.screen}」の下:「{ui.gameUIInspector.backgroundColor}」(初期設定はタイトル画面の色)、「{ui.gameUIInspector.textColor}」、「{ui.gameUIInspector.buttonStyle}」です。この画面には「{ui.gameUIInspector.skinChoiceButtons}」の選択もあります(初期設定では、「{ui.gameUI.fontsColors}」で選んだボタンの画像があれば、それを使います)。画面全体をおおう「{ui.gameUIInspector.skinBackground}」も任意で設定できます。[画像スキン](/novelworks-docs/ja/game-ui/picture-skin/)を参照してください。

## プレイヤーの操作

先に進む方法は「{rt.game.continue}」ボタンだけで、画面が開いたときにこのボタンにフォーカスがあります。ほかの場所をクリックしても飛ばせません。キーボードでは、**Tab** を押してもボタンから動かず、**Enter** または **Space** で押せます。
