---
title: "画像スキン"
description: ゲームのボタンと枠に自分の画像を使い、メニュー画面に背景画像を付けます。
---

画像スキンを使うと、ゲームのボタンと枠を、単色ではなく自分の画像で描けます。一度設定すれば、すべての画面で使われます。そのうえで、画面ごとに、スキンをそのまま使うか、専用の画像を使うか、色に戻すかを選べます。

## 画像スキンを設定する

1. 「{ui.topBar.gameUI}」モードで、画面の一覧の「{ui.gameUI.fontsColors}」をクリックします。
2. 「{ui.gameUIInspector.skinTitle}」のセクションを探します。
3. 「{ui.gameUIInspector.skinButton}」の下の「{ui.gameUIInspector.choose_c7f937}」をクリックし、タイプが {ui.assetTypes.uI} の画像を選ぶか、新しい画像を読み込みます(そのタイプになります)。
4. 「{ui.gameUIInspector.skinPanel}」の下で、枠についても同じようにします。

![「フォントと色」の画像スキンのセクション。ボタンの画像と枠の画像があり、プレビューでそれらが使われています。](/novelworks-docs/screenshots/picture-skin-fonts-colors.png)

- ボタンの画像は、メニュー、選択肢、クイックメニュー、タイトル画面、そのほかの画面のボタンに使われます。
- 枠の画像は、メニュー、セーブ枠、通知、そして色を使うときのダイアログボックスに使われます。

画像がないときは、これまでどおり、ボタンはボタンスタイルと色を、枠は色を使います。

### ポインターが乗ったボタン

ボタンの画像を選ぶと、2つ目の欄「{ui.gameUIInspector.skinButtonHover}」が現れます。これは任意です。ここに2枚目の画像、たとえばボタンを明るくしたものを選びます。ポインターがボタンの上にあるときと、プレイヤーがキーボードでボタンに移ったときに、ゲームがこの画像を表示します。なければ、ボタンは同じ画像のままです。

### 大きさを保つ角

ボタンや枠の大きさはさまざまです。画像がつぶれて見えないように、「{ui.gameUIInspector.skinKeepCorners}」はオンのままにしてください(初期設定はオンです)。角は大きさを保ち、伸びるのは辺と中央だけです。

- 「{ui.gameUIInspector.skinCornerSize}」:画像のどこまでを角とみなすかです。画像の 1〜50 %(初期設定は 25 %)。それぞれの角に、飾りや丸い縁がまるごと入るように設定します。
- スイッチをオフにすると、画像全体がボタンや枠の大きさに合わせて伸びます。

中央が無地で、角に飾りのある画像がいちばん向いています。画像の透明な部分は透明のままです。

## 画面ごとに:専用の画像か色か

ボタンや枠のある画面には「{ui.gameUIInspector.skinChoiceButtons}」の選択があり、一部の画面には「{ui.gameUIInspector.skinChoiceFrame}」の選択もあります。どちらにも3つの選択肢があります。

- 「{ui.gameUIInspector.skinGeneral}」(初期設定):「{ui.gameUI.fontsColors}」で選んだ画像です。まだ画像がなければ、画面は色を使います。
- 「{ui.gameUIInspector.skinOwn}」:この画面だけの画像です。表示される欄で選びます。欄は「{ui.gameUI.fontsColors}」と同じように働きます。ボタン用のポインターが乗ったときの画像と、角の設定があります。

- 「{ui.gameUIInspector.skinNone}」:この画面では画像を使いません。下で設定した色を使います。

| 画面 | ボタン | 枠 |
|---|---|---|
| {ui.gameUI.titleScreen} | はい | |
| {ui.gameUI.choices} | はい | |
| {ui.gameUI.pauseMenu} | はい | はい |
| {ui.gameUI.saveLoad} | はい | はい(スロット) |
| {ui.gameUI.history} | はい | |
| {ui.gameUI.options} | はい | |
| {ui.quickMenu.title} | はい | |
| {ui.gameUI.inventory} | はい | はい |
| {ui.gameUI.mapButton} | はい | |
| {ui.gameUI.notices} | | はい |
| {ui.gameUI.contentWarning} | はい | |
| {ui.gameUI.credits} | はい | |
| {ui.gameUI.chapters} | はい | |

「{ui.gameUIInspector.skinOwn}」を選んでも、まだ画像を選んでいなければ、画面は変わりません。

![ポーズメニューの画面。ボタンと枠に共通スキンが使われ、右のパネルに3つの選択肢が表示されています。](/novelworks-docs/screenshots/picture-skin-pause-menu.png)

### ダイアログボックス

ダイアログボックスの背景が「{ui.gameUIInspector.color}」で、「{ui.gameUI.fontsColors}」に枠の画像があるとき、ボックスはその枠の画像を使います。このとき、背景のセクションでは「{ui.gameUIInspector.skinGeneral}」か「{ui.gameUIInspector.skinNone}」を選べます。ボックスが専用の「{ui.gameUIInspector.image}」を使っているときは、その画像が優先されます。[ダイアログボックス](/novelworks-docs/ja/game-ui/dialogue-box/)を参照してください。

## メニュー画面の背景画像

次の画面には「{ui.gameUIInspector.skinBackground}」を設定できます。{ui.gameUI.saveLoad}、{ui.gameUI.history}、{ui.gameUI.options}、{ui.gameUI.theEnd}、{ui.gameUI.contentWarning}、{ui.gameUI.credits}、{ui.gameUI.chapters} です。

背景か UI 画像を選びます。画像は画面全体をおおい、背景色の上、ボタンや文字の下に表示されます。画像の形が画面と違うときは、はみ出た端が切り取られます。画像がないときは、画面には背景色が表示されます。

タイトル画面には、専用の背景の設定があります。[タイトル画面](/novelworks-docs/ja/game-ui/title-screen/)を参照してください。

## 特別な場合と制限

- **古いプロジェクト**の見た目はまったく変わりません。画像スキンのないプロジェクトは、どこでも色のままです。
- **ハイコントラスト。** ゲームのオプションで「{rt.optionsScreen.highContrast}」をオンにしたプレイヤーには、スキンの画像も背景画像も表示されません。代わりにボタンと枠に白い輪郭が付くので、すべてが見やすいままです。[オプションとアクセシビリティ](/novelworks-docs/ja/player/options-and-accessibility/)を参照してください。
- **画像の削除。** スキンが使っている画像を削除すると、その画像は外されます。その画像を専用の画像にしていた画面は、また共通スキンに従います。
- **書き出し。** スキンの画像と背景画像は、書き出したゲームに含まれます。
- **テンプレート。** テンプレートには、画像スキンと背景画像を、画像そのものと一緒に含められます。[テンプレート](/novelworks-docs/ja/game-ui/templates/)を参照してください。

## 関連ページ

- [フォントとカラー](/novelworks-docs/ja/game-ui/fonts-and-colors/)
- [ゲームUIの概要](/novelworks-docs/ja/game-ui/game-ui-editor/)
- [テンプレート](/novelworks-docs/ja/game-ui/templates/)
