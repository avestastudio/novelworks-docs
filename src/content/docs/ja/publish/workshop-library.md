---
title: "ライブラリ、見つける、自分の公開作品"
description: "プロジェクト画面のライブラリから、Steam ワークショップのストーリーを見つけて読み、テンプレートを追加し、自分が公開したものを管理します。"
---

「{ui.library.title}」は、NovelWorks の **Steam 版**のプロジェクト画面にあるセクションです。3つのタブがあります。

- 「{ui.discover.tab}」:Steam ワークショップで公開された新しいストーリーとテンプレートです。1クリックで追加できます。
- 「{ui.library.mineTab}」:追加したストーリーとテンプレートです。読んだり使ったりできます。
- 「{ui.myPublications.tab}」:自分が公開したすべてのアイテムです。非公開のアイテムも含まれます。

プロジェクト画面の左の列で「{ui.library.title}」をクリックします。横の数字は、前回「{ui.discover.tab}」を見たあとにワークショップで公開された新しいアイテムの数です。

ライブラリを使うには Steam を起動しておく必要があります。Steam が閉じているときは、ライブラリに「{tx.workshop.status.steamClosed}」と表示され、「{ui.workshop.retry}」ボタンがあります。

## 見つける

最初に開くのは「{ui.discover.tab}」です。ワークショップから、次のものが表示されます。

- 「{ui.discover.newStories}」:最近公開されたストーリーです。
- 「{ui.discover.newTemplates}」:ゲームに使える、用意された見た目です。
- 「{ui.discover.topRated}」:Steam の投票がいちばん多いストーリーです。ストーリーが8つ以上になると表示されます。

![見つけるタブ。上にジャンルのチップ、その下にストーリーとテンプレートのカードの列があります。ここでは、ストーリーはすでにライブラリにあり(読む)、テンプレートは追加済みです。](/novelworks-docs/screenshots/library-discover.png)

上のジャンルのチップ(「{ui.discover.allGenres}」と、ジャンルごとのチップ)を押すと、そのジャンルのストーリーだけが表示されます。

それぞれのカードには、カバー、タイトル、作者、ジャンル、公開した時期が表示されます。カバーの上のラベル:

- 「{ui.discover.new}」:公開から14日未満です。
- 「{ui.library.sensitivePill}」:制作者が、センシティブな内容があると答えたストーリーです。
- 公開になっていない自分のアイテムには、「{ui.discover.ownPrivate}」または「{ui.discover.ownFriends}」。

自分の新しいアイテム(公開範囲にかかわらず、最近14日以内のもの)は最初に表示されます。Steam が新しいアイテムを全員に表示するまで、数分かかることがあるからです。

「{ui.library.refresh}」で、もう一度ワークショップを確認します。

### すべて見る

「{ui.discover.seeAll}」は、すべてのストーリー(またはすべてのテンプレート)をページごとに表示します。「{ui.discover.sort.newest}」、「{ui.discover.sort.topRated}」、「{ui.discover.sort.mostPlayed}」で並べ替えられます。「{ui.discover.previous}」と「{ui.discover.next}」でページを移動します。上の「{ui.discover.tab}」ボタンで戻ります。

### ストーリーのページ

カードをクリックすると、そのページが開きます。説明、ジャンル、作った人、公開した時期、追加した人の数、センシティブな内容があるかどうかが表示されます。

- 「{ui.discover.steamPage}」は、Steam でアイテムを開きます。
- 「{ui.discover.theirCreations}」は、同じ制作者のほかのストーリーとテンプレートを一覧にします。

### 追加する

カードかストーリーのページで「{ui.discover.add}」をクリックします。NovelWorks が Steam でアイテムをサブスクライブし、Steam がダウンロードします。ボタンは「{ui.discover.added}」になります。ストーリーのダウンロードが終わると、ボタンは「{ui.library.read}」になります。

追加したテンプレートは、ゲームUIのテンプレートのウインドウの、ワークショップのタブに入ります。[テンプレート](/novelworks-docs/ja/game-ui/templates/)を見てください。

まだ何も公開されていないときは、「{ui.discover.tab}」にそう表示され、「{ui.discover.publish}」ボタンがあります。

## マイライブラリ

「{ui.library.mineTab}」には、追加したストーリーとテンプレートが並びます。ストーリーとテンプレートの2つのタブがあり、それぞれに数が表示されます。検索ボックスでは、タイトル、作者、ジャンルでアイテムを探せます。

![マイライブラリのタブ。追加したストーリーが、カバー、ジャンル、読むボタン、… メニューとともに並んでいます。](/novelworks-docs/screenshots/library-my-library.png)

それぞれのカードには、次のものが表示されます。

- カバー、タイトル、ジャンル。
- センシティブな内容があるストーリーには「{ui.library.sensitivePill}」。
- Steam がダウンロードしている間は、進行状況のバー。まだ始まっていないときは「{tx.library.notInstalled}」。ダウンロード中は、一覧が数秒ごとに自動で確認し直されます。

「{ui.library.findStories}」(または「{ui.library.findTemplates}」)は、Steam でワークショップを開きます。ライブラリがまだ空のときは、「{ui.library.findStories}」を押すと代わりに「{ui.discover.tab}」に移ります。「{ui.library.refresh}」で一覧を確認し直します。

### ストーリーを読む

「{ui.library.read}」をクリックします。ストーリーは、ゲームのように専用のウインドウで開きます。**読むだけ**で、編集の道具はなく、そこから自分のプロジェクトにはアクセスできません。

- 制作者がセンシティブな内容があると答えたストーリーでは、先に警告にトピックが並びます。「{ui.library.sensitive.read}」をクリックすると開き、「{ui.library.cancel}」でやめられます。
- それぞれのストーリーは、セーブと読んだ行をこのコンピューターに別々に保存します。ほかのストーリーや自分のプロジェクトとは混ざりません。
- ストーリーのウインドウが前にあるとき、メニューのコマンドはエディターのウインドウに対して働きます。

### カードの … メニュー

- 「{ui.library.menu.steamPage}」。
- 「{ui.library.menu.reset}」(ストーリーのみ):このコンピューターで、このストーリーのセーブと読んだ行を消します。
- 「{ui.library.menu.report}」:報告は Steam が扱います。NovelWorks は Steam でアイテムのページを開くので、そこにある報告ボタンを使ってください。
- 「{ui.library.menu.unsubscribe}」:アイテムがライブラリから外れます。Steam でもう一度サブスクライブできます。

### テンプレート

テンプレートのタブでは、「{ui.library.useTemplate}」でテンプレートの場所がわかります。開いている任意のプロジェクトのゲームUIで、テンプレートのウインドウのワークショップのタブです。「{ui.uiTemplates.new}」は、プロジェクトの1つの見た目をテンプレートとして保存します。[テンプレート](/novelworks-docs/ja/game-ui/templates/)を見てください。

## 自分の公開作品

「{ui.myPublications.tab}」には、今サインインしている Steam アカウントで公開したすべてのストーリーとテンプレートが、公開範囲にかかわらず、新しい順に並びます。「{ui.myPublications.filter.all}」、「{ui.myPublications.filter.stories}」、「{ui.myPublications.filter.templates}」のチップで一覧を絞り込めます。

![自分の公開作品のタブ。公開したアイテムが1行ずつ、公開範囲、数字、編集ボタンとともに並んでいます。](/novelworks-docs/screenshots/library-my-publications.png)

それぞれの行には、カバー、タイトル、ストーリーかテンプレートか、公開範囲(「{ui.myPublications.pill.public}」、「{ui.myPublications.pill.friends}」、「{ui.myPublications.pill.private}」)、追加した人の数、高評価の数、最後に更新した時期が表示されます。

上の「{ui.myPublications.publish}」は、新しいストーリーを公開します。NovelWorks が先にどのプロジェクトかをたずねます。[Steam ワークショップで公開する](/novelworks-docs/ja/publish/steam-workshop/)を見てください。

### 行の … メニュー

- 「{ui.myPublications.menu.steamPage}」。
- 「{ui.myPublications.menu.copyLink}」:アイテムの Steam のアドレスをコピーします。
- 「{ui.myPublications.menu.openProject}」:公開元のプロジェクトを開きます。そのプロジェクトがこのコンピューターの最近のプロジェクトにあるときに使えます。
- 「{ui.myPublications.menu.delete}」:Steam は NovelWorks にアイテムの削除を許していません。Steam のページが開くので、右下の削除を使ってください。

### 編集する

行の「{ui.myPublications.edit}」をクリックします。そのページが開き、次のものを変えられます。

- 「{ui.workshop.publish.titleLabel}」と「{ui.workshop.publish.description}」。
- カバー:「{ui.myPublications.edit.changeCover}」でプロジェクトの背景か CG を選び、「{ui.myPublications.edit.titleScreenCover}」でタイトル画面を撮影します。このコンピューターにプロジェクトが必要です。「{tx.myPublications.edit.coverNeedsProject}」
- 「{ui.workshop.publish.genre}」のチップ。
- センシティブな内容についての回答。
- 「{ui.workshop.visibility}」。

テンプレートでは、ジャンルとセンシティブな内容の質問は表示されず、カバーはテンプレート自身の画像のままです。

「{ui.myPublications.edit.save}」をクリックします。下のチェックボックスがオフなら、テキスト、画像、設定だけがすぐに変わります。「{tx.myPublications.edit.saved}」

### ゲームの新しいバージョンも送る

「{ui.myPublications.edit.sendGame}」にチェックを入れると、更新と同じように、ゲームも同時に送り直します。

- NovelWorks は、ストーリーの公開元のプロジェクトを使います。わからないときは、「{ui.myPublications.edit.pickProject}」で最近のプロジェクトから選んでください。
- 変更点を書けます。
- センシティブな内容の回答を変えるには、このチェックボックスが必要です。プレイヤーはゲームの中から警告を見るからです。「{tx.myPublications.edit.sensitiveNeedsGame}」

テンプレートでは、チェックボックスは「{ui.myPublications.edit.sendTemplate}」になります。このコンピューターの「マイテンプレート」にテンプレートがまだ残っている必要があります。

終わると:「{tx.myPublications.edit.savedWithGame}」

アイテムを変更できるのは、それを公開した Steam アカウントだけです。Steam のサイトで限定公開(unlisted)にしたストーリーは「{ui.myPublications.pill.private}」と表示され、その設定のままなら限定公開のままです。

## 体験版と itch.io 版では

- **Steam の体験版**:プロジェクト画面に「{ui.library.title}」はありますが、「{ui.library.demo.title}」と表示され、「{ui.demoLimit.wishlist}」ボタンがあります。Steam は製品版のワークショップを製品版専用にしているので、体験版からは読めません。
- **itch.io 版と itch.io の体験版**:プロジェクト画面にライブラリはありません。

## メッセージ

| メッセージ | 対処 |
|---|---|
| {tx.library.openError.notInstalled} | ダウンロードが終わるまで待ってください。 |
| {tx.library.openError.damaged} | サブスクライブを解除してから、Steam でもう一度サブスクライブしてください。 |
| {tx.discover.error.steam} | インターネットの接続を確認してから、「{ui.workshop.retry}」をクリックしてください。 |
| 「…」の購読を解除できませんでした。 | Steam が開いているか確認して、もう一度試してください。 |
| 「…」を追加できませんでした。 | Steam が開いているか確認して、もう一度試してください。 |

## 関連ページ

- [Steam ワークショップで公開する](/novelworks-docs/ja/publish/steam-workshop/)
- [プロジェクト画面と新規プロジェクト](/novelworks-docs/ja/getting-started/projects-screen/)
- [テンプレート](/novelworks-docs/ja/game-ui/templates/)
