---
title: "テンプレート：見た目をまるごと1クリックで"
description: ゲームの見た目を1クリックでまるごと変えます。自分の見た目をテンプレートとして保存し、すべてのプロジェクトで使えます。
---

テンプレートは、ゲームの見た目のセットです。フォント、色、ダイアログボックス、タイトル画面、メニューとその画像が入っています。1クリックで適用でき、自分の見た目をテンプレートとして保存して、ほかのプロジェクトでもう一度使えます。

テンプレートが変えるのは見た目だけです。ストーリー、キャラクター、背景はそのままです。

## テンプレートのウインドウを開く

「{ui.topBar.gameUI}」モードで、左の画面の一覧の上にある「{ui.uiTemplates.open}」をクリックします。

![テンプレートのウインドウ。左にテンプレートのカード、右に選んだテンプレートを使ったゲームのプレビューがあります。](/novelworks-docs/screenshots/templates-window.png)

ウインドウには3つのタブがあります。

- 「{ui.uiTemplates.tabBuiltin}」:NovelWorks に付いている見た目です。「{ui.uiTemplates.look.classic}」、「{ui.uiTemplates.look.darkNight}」、「{ui.uiTemplates.look.soft}」、「{ui.uiTemplates.look.minimal}」があります。
- 「{ui.uiTemplates.tabMineLoading}」:自分で保存したテンプレートです。名前の横にテンプレートの数が表示されます。
- 「{ui.uiTemplates.tabWorkshopSteam}」:Steam ワークショップのテンプレートです。Steam 版だけにあります(下を参照)。

それぞれのカードには、見た目の小さな絵が表示されます。背景色、ボタン、ダイアログボックスです。テンプレートに専用のボタンや枠の画像があるときは、カードにその画像そのものが表示されます。

## テンプレートを試して適用する

1. カードをクリックします。右のプレビュー「{ui.uiTemplates.previewLabel}」に、その見た目のゲームが表示されます。セリフの上にポーズメニューが開いた画面です。この時点では、プロジェクトはまだ何も変わりません。
2. ほかのカードもクリックして比べます。どれかを選ぶまで、ウインドウの下には「{tx.uiTemplates.pickOne}」と表示されます。
3. 「{ui.uiTemplates.apply}」をクリックします。ウインドウが閉じ、ゲームが新しい見た目になります。

「{ui.uiTemplates.cancel}」を押すと、何も変えずにウインドウを閉じます。

元に戻すには、「{ui.topBar.undo}」をクリックするか、**Cmd+Z** / **Ctrl+Z** を押します。テンプレート全体で1ステップなので、1回取り消すだけで以前の見た目に戻ります。

## テンプレートが変えるもの

- **NovelWorks の見た目**は、フォント、色、ボタンスタイル、ダイアログボックスの位置・大きさ・色、タイトル画面の背景色を変えます。画像は含まれず、自分の画像を外すこともありません。画像スキンと各画面の画像はそのままです。
- **自分のテンプレート**は、テンプレートに含めたすべての部分を変えます(下を参照)。テンプレートの画像は、プロジェクトの素材にコピーされます。プロジェクトにすでにある画像(同じファイル)は、2回コピーされません。

テンプレートを適用したあとも、画面ごとに、どの設定でも手で変えられます。

## 今の見た目をテンプレートとして保存する

ゲームの見た目が気に入ったら、ほかのゲームのために保存しましょう。

1. 「{ui.topBar.gameUI}」モードで、「{ui.uiTemplates.open}」ボタンの下にある「{ui.uiTemplates.new}」をクリックします。テンプレートのウインドウの「{ui.uiTemplates.tabMineLoading}」タブの最後にある「{ui.uiTemplates.saveCurrent}」をクリックしてもかまいません。
2. 「{ui.uiTemplates.saveTitle}」ウインドウが開きます。「{ui.uiTemplates.name}」に名前を入力します(60文字まで)。NovelWorks がゲームのタイトルから名前を提案します。
3. 「{ui.uiTemplates.keeps}」で、含めたくないもののチェックを外します。
   - 「{ui.uiTemplates.part.fontsColors}」:フォント、文字色、メインカラー、ボタンスタイル。
   - 「{ui.uiTemplates.part.skin}」:[画像スキン](/novelworks-docs/ja/game-ui/picture-skin/)を参照してください。
   - 「{ui.uiTemplates.part.dialogue}」:位置、大きさ、背景、名前とアバターの設定。
   - 「{ui.uiTemplates.part.title}」:背景とボタンスタイル。
   - 「{ui.uiTemplates.part.menus}」:ほかの画面、クイックメニュー、通知の色とボタンスタイル。
4. 「{ui.uiTemplates.save}」をクリックします。

![見た目をテンプレートとして保存するウインドウ。名前と、テンプレートに含められる5つの部分があります。](/novelworks-docs/screenshots/templates-save-my-look.png)

テンプレートが使っている画像は、テンプレートの中にコピーされます。保存したテンプレートは、すべてのプロジェクトの「{ui.uiTemplates.tabMineLoading}」に入ります。

テンプレートにストーリーが含まれることはありません。ロゴ、タイトルの音楽、クレジットの行、ボタンの名前も含まれません。

プロジェクトを開かずに、プロジェクト画面からテンプレートを作ることもできます。プロジェクト画面で「{ui.uiTemplates.new}」をクリックし、見た目を保存したいプロジェクトを選びます。[プロジェクト画面](/novelworks-docs/ja/getting-started/projects-screen/)を参照してください。

## テンプレートを削除する

「{ui.uiTemplates.tabMineLoading}」で、カードの小さな×(「{ui.uiTemplates.delete}」)をクリックします。NovelWorks は先に確認します。「{tx.uiTemplates.deleteMessage}」

テンプレートの名前は変えられません。名前を変えたいときは、新しい名前で見た目をもう一度保存し、古いほうを削除してください。

## 見た目を選んで新しいプロジェクトを始める

プロジェクトを作るとき、NovelWorks の見た目か自分のテンプレートを選んで、その見た目でプロジェクトを始められます。[プロジェクト画面](/novelworks-docs/ja/getting-started/projects-screen/)を参照してください。

## ワークショップのテンプレート

ワークショップは、NovelWorks の Steam 版だけの機能です。itch.io 版と体験版では、「{ui.uiTemplates.tabWorkshopSteam}」タブはグレー表示です。

Steam 版の「{ui.uiTemplates.tabWorkshopSteam}」タブには、次のものがあります。

- 「{ui.uiTemplates.newOnWorkshop}」:ワークショップの新しいテンプレートのうち、まだ追加していないものを3つまで表示します。どれかの「{ui.discover.add}」をクリックします。Steam がダウンロードすると、下の一覧に表示されます。画像をクリックすると、Steam でそのページが開きます。
- 「{ui.uiTemplates.addedOnWorkshop}」:追加した(サブスクライブした)テンプレートです。自分のテンプレートと同じように、試して適用できます。
- 「{ui.uiTemplates.findTemplates}」は、Steam でワークショップを開き、もっと探せます。

Steam が起動していないときは、タブにそう表示されます。Steam を起動してから「{ui.workshop.retry}」をクリックしてください。

### テンプレートを共有する

Steam 版では、「{ui.uiTemplates.tabMineLoading}」の各カードに共有ボタン(「{ui.uiTemplates.share}」)があります。共有されるのはゲームの見た目だけで、ストーリーやキャラクターは決して共有されません。

1. カードの共有ボタンをクリックします。
2. 「{ui.uiTemplates.shareName}」を確認し、必要なら「{ui.workshop.publish.description}」を書きます。
3. 「{ui.uiTemplates.shareVisibility}」で、「{ui.workshop.visibility.public}」、「{ui.workshop.visibility.friends}」、「{ui.workshop.visibility.private}」から選びます。
4. 「{ui.uiTemplates.shareButton}」をクリックします。共有すると、Steam ワークショップの規約に同意したことになります。

ワークショップのしくみは、[Steam ワークショップで公開する](/novelworks-docs/ja/publish/steam-workshop/)を参照してください。

## 特別な場合と制限

- 新しいバージョンの NovelWorks で作られたテンプレートには「{tx.uiTemplates.tooNew}」と表示され、適用できません。
- テンプレートに足りない画像は省かれます。テンプレートはその画像なしで適用されます。
- プレビューに表示されるのは、テンプレートの画像50枚まで、合計 20 MB までで、8 MB より大きい画像は表示されません。プレビューに出ない画像も、適用はされます。

## メッセージ

- 「{tx.uiTemplates.couldNotApply}」:テンプレートのファイルが壊れています。プロジェクトは変わりません。
- 「{tx.uiTemplates.listError}」:NovelWorks がテンプレートのフォルダーを読み込めませんでした。
- 「{tx.uiTemplates.workshopNeedsSteam}」:itch.io 版(製品版と体験版)で、グレー表示のワークショップタブにポインターを合わせると表示されます。
- 「{tx.uiTemplates.workshopNeedsFull}」:Steam の体験版で、グレー表示のワークショップタブにポインターを合わせると表示されます。

## 関連ページ

- [画像スキン](/novelworks-docs/ja/game-ui/picture-skin/)
- [ゲームUIの概要](/novelworks-docs/ja/game-ui/game-ui-editor/)
- [ライブラリ、見つける、自分の公開作品](/novelworks-docs/ja/publish/workshop-library/)
