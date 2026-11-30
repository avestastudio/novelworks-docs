---
title: "Steam ワークショップで公開する"
description: "公開メニューからストーリーを Steam ワークショップで共有し、あとで更新します。体験版と itch.io 版での違いも説明します。"
---

NovelWorks の **Steam 版**では、ストーリーを Steam ワークショップで公開できます。Steam を使っているほかの NovelWorks ユーザーは、それをライブラリに追加して、NovelWorks の中で読めます。公開するには Steam を起動しておく必要があります。

プレイヤーが受け取るのは、読むためだけのバージョンです。公開ウインドウには次のように書かれています。「{tx.workshop.publish.receiveText}」

## 公開メニュー

上部バーの「{ui.topBar.play}」の隣にある「{ui.workshop.menu.button}」をクリックします。小さなメニューが開きます。

- 「{ui.workshop.menu.publish}」は公開ウインドウを開きます。ストーリーがワークショップに公開されると、この項目は「{ui.workshop.menu.update}」になります。
- 「{ui.topBar.exportZip}」は、ゲームの Web 版を作ります。[Web書き出し](/novelworks-docs/ja/publish/web-export/)を見てください。

![上部バーの公開ボタンの下に開いた公開メニュー。このストーリーはすでに公開されているので、最初の項目は更新になっています。](/novelworks-docs/screenshots/publish-menu.png)

ワークショップの項目は Steam 版だけにあります。体験版と itch.io 版で代わりに表示されるものは、このページの最後で説明します。

## ストーリーを公開する

「{ui.workshop.menu.publish}」を選びます。「{ui.workshop.publish.title}」ウインドウが開きます。

![公開ウインドウ。左にカバー、右にタイトル、説明、ジャンル、センシティブな内容の質問、公開範囲があります。](/novelworks-docs/screenshots/workshop-publish-window.png)

1. **カバーを選びます。** 「{ui.workshop.publish.cover}」で、2つから1つを選びます。
   - 「{ui.workshop.publish.coverPicture}」:カバーをクリックして、背景か CG を1つ選ぶか、「{ui.workshop.publish.noCover}」を選びます。最初は、最初の背景か CG が選ばれています。
   - 「{ui.workshop.publish.coverTitleScreen}」:NovelWorks が裏でゲームを音なしで開き、タイトル画面を撮影します。「Made with NovelWorks」の画面、イントロの画像、コンテンツに関する警告は自動で飛ばします。プロジェクトに背景も CG もないときは、最初からこちらが選ばれています。

   カバーの幅は最大 1280 ピクセルになります。
2. 「{ui.workshop.publish.titleLabel}」を確認します。最初はゲームのタイトルが入っています。128文字まで入力できます。
3. 「{ui.workshop.publish.description}」を8000文字まで書きます。Steam に表示されます。
4. ストーリーに合う「{ui.workshop.publish.genre}」のチップを、いくつでもクリックします。{ui.workshop.genre.Romance}、{ui.workshop.genre.Mystery}、{ui.workshop.genre.Comedy}、{ui.workshop.genre.Drama}、{ui.workshop.genre.Fantasy}、{ui.workshop.genre.Horror}、{ui.workshop.genre.SliceOfLife}、{ui.workshop.genre.SciFi} です。もう一度クリックすると外れます。
5. **センシティブな内容の質問に答えます。** この回答は**必須**です。「{ui.workshop.publish.sensitiveNo}」を選ぶか、「{ui.workshop.publish.sensitiveYes}」を選んでトピックを1つ以上チェックします。{ui.contentWarning.topic.violence}、{ui.contentWarning.topic.blood}、{ui.contentWarning.topic.death}、{ui.contentWarning.topic.suicide}、{ui.contentWarning.topic.selfHarm}、{ui.contentWarning.topic.abuse}、{ui.contentWarning.topic.horror}、{ui.contentWarning.topic.sexualContent}、{ui.contentWarning.topic.drugs}、{ui.contentWarning.topic.strongLanguage}、{ui.contentWarning.topic.flashingLights} です。「はい」と答えると、読者はライブラリでストーリーを開く前に、これらのトピックを警告として見ます。
6. 「{ui.workshop.visibility}」で、「{ui.workshop.visibility.public}」、「{ui.workshop.visibility.friends}」、「{ui.workshop.visibility.private}」から選びます。新しいストーリーは最初「{ui.workshop.visibility.public}」になっています。
7. 「{ui.workshop.publish.publish}」をクリックします。

入力が終わるまで、ボタンはグレーのままです。入力欄の下の行に、足りないものが表示されます。たとえば「{tx.workshop.publish.needSensitive}」です。

ウインドウの下で、NovelWorks は次のように念を押します。「{tx.workshop.publish.agreement}」

### 送信中

NovelWorks はゲームを準備し(「{tx.workshop.progress.preparing}」)、進行状況のバーを表示しながら Steam に送り、最後に「{tx.workshop.progress.committing}」と表示します。終わるまで NovelWorks を開いたままにしてください。一度に送れるのは1つだけです。

送られるのは、[Web書き出し](/novelworks-docs/ja/publish/web-export/)と同じように準備されたゲームです。ゲームが使う画像、動画、サウンドだけが含まれ、執筆用の非公開のデータは含まれません。

### 終わったら

ウインドウに「{tx.workshop.result.storyPublished}」と表示されます。ストーリーがすでに「{ui.myPublications.tab}」にあること、そして Steam がほかの人の「{ui.discover.tab}」に表示するまで数分かかることもあることも表示されます。

- 「{ui.workshop.result.viewOnSteam}」は、Steam でストーリーのページを開きます。
- 「{ui.workshop.result.done}」はウインドウを閉じます。

カバーを作れなかった場合も、ストーリーはカバーなしで公開され、ウインドウにそう表示されます。あとで別のカバーを選んで更新できます。

### Steam ワークショップの規約

Steam は、すべての制作者に Steam ワークショップの規約への同意を求めます。まだ同意していないときは、ウインドウに「{tx.workshop.result.agreement}」と表示されます。同意するまで、Steam はストーリーを非表示にしておきます。

## ストーリーを更新する

ストーリーを変えたら、公開メニューで「{ui.workshop.menu.update}」を選びます。ウインドウの名前は「{ui.workshop.publish.updateTitle}」になり、前回公開した内容が最初から入っています。タイトル、説明、ジャンル、センシティブな内容の回答、公開範囲です。何も消えません。ただしカバーは記憶されません。「{ui.workshop.publish.update}」をクリックする前に確認してください。確認しないと、前に選んだカバーが最初の背景に置き換わります。

- 必要なら「{ui.workshop.publish.changeNote}」を書きます(たとえば「{tx.workshop.publish.changeNotePlaceholder}」)。
- 「{ui.workshop.publish.update}」をクリックします。サブスクライブしている人には、新しいバージョンが自動で届きます。

知っておくと便利なこと:

- プロジェクトをどのワークショップのアイテムとして公開したかは、**このコンピューター**に記憶されます。別のコンピューターでは、メニューはまた「{ui.workshop.menu.publish}」になり、公開すると新しいストーリーができます。別のコンピューターから同じストーリーを更新するには、「{ui.myPublications.tab}」→「{ui.myPublications.edit}」を使い、「{ui.myPublications.edit.sendGame}」にチェックを入れてください。
- ストーリーを更新できるのは、それを公開した Steam アカウントだけです。別のアカウントでサインインしていると、NovelWorks は代わりに新しいストーリーを公開します。
- 前回の公開範囲を NovelWorks が知らない場合は、もう一度選ぶ必要があります。「{tx.workshop.publish.needVisibility}」勝手に公開になることはありません。
- Steam のサイトで**限定公開**(unlisted)にしたストーリーは、NovelWorks では「{ui.workshop.visibility.private}」と表示されます。「{ui.workshop.visibility.private}」のままにしておけば、新しいバージョンを送ったり詳細を変えたりしても、限定公開のままです。

### 新しいストーリーとして公開する

更新ウインドウには「{ui.workshop.publish.asNew}」というチェックボックスがあります。ストーリーが Steam から削除された場合や、このプロジェクトが別のプロジェクトのコピーである場合にチェックします。新しいストーリーが作られ、ワークショップにあるストーリーは変わりません。

Steam が受け取れなかったために更新に失敗したときも、ウインドウに同じボタンが表示されます。

ゲームを送り直さずに、ストーリーの詳細(タイトル、説明、カバー、ジャンル、公開範囲)を「{ui.myPublications.tab}」から変えることもできます。[ライブラリ、見つける、自分の公開作品](/novelworks-docs/ja/publish/workshop-library/)を見てください。

## プロジェクト画面から公開する

プロジェクトを開かなくても公開できます。

- プロジェクト画面で、プロジェクトの行の **…** をクリック(または行を右クリック)し、「{ui.workshop.menu.publish}」を選びます。
- または「{ui.library.title}」で、「{ui.myPublications.tab}」の「{ui.myPublications.publish}」をクリック(まだ何も公開していないときは「{ui.discover.tab}」の「{ui.discover.publish}」)し、プロジェクトを選びます。

同じ公開ウインドウが開きます。NovelWorks は、フォルダーから読み込んだ、プロジェクトの保存済みのバージョンを公開します。プロジェクトは開かれず、変更もされません。この場合、カバー用の新しい画像は読み込めません。プロジェクトにすでにある画像か、タイトル画面のキャプチャを選んでください。

プロジェクトが未保存の変更のあるウインドウで開いているときは、NovelWorks は公開を断ります。「{tx.workshop.error.unsaved}」

## 送れなかったとき

| メッセージ | 対処 |
|---|---|
| ストーリーで使う画像または動画がプロジェクトの assets フォルダーにありません: … | メッセージに足りないファイルの名前が表示されます。もう一度読み込んでから公開してください。Steam には何も送られていません。 |
| {tx.workshop.error.steamClosed} | Steam を起動して、もう一度試してください。Steam が閉じているときにウインドウを開くと、「{ui.workshop.retry}」ボタンが表示されます。 |
| {tx.workshop.error.steam} | 接続を確認してください。更新の場合は、「{ui.workshop.publish.asNew}」を試すこともできます。 |
| {tx.workshop.error.export} | プロジェクトを保存して、もう一度試してください。 |
| {tx.workshop.error.notOwner} | 公開したアカウントで Steam にサインインしてください。 |
| {tx.workshop.error.busy} | 今の送信が終わるまで待ってください。 |
| {tx.workshop.error.unsaved} | プロジェクトを保存するか、プロジェクトの中から公開してください。 |

ファイルが足りないままストーリーが送られることはありません。送られると、プレイヤーには空の背景や動画が表示されてしまいます。

## 体験版と itch.io 版では

- **Steam の体験版**:公開メニューには「{ui.workshop.menu.publish}」がありますが、開くのは「{ui.workshop.demo.title}」というウインドウで、「{ui.demoLimit.continue}」と「{ui.demoLimit.wishlist}」のボタンがあります。プロジェクトは、製品版でもそのまま開けます。
- **itch.io 版と itch.io の体験版**:公開メニューには「{ui.topBar.exportZip}」しかありません。ゲームを共有するには、[Web書き出し](/novelworks-docs/ja/publish/web-export/)と[itch.io で公開する](/novelworks-docs/ja/publish/itch-io/)を見てください。

## ワークショップのテンプレート

ゲームUIのテンプレートもワークショップで共有できます。[テンプレート](/novelworks-docs/ja/game-ui/templates/)を見てください。

## 関連ページ

- [ライブラリ、見つける、自分の公開作品](/novelworks-docs/ja/publish/workshop-library/)
- [コンテンツに関する警告](/novelworks-docs/ja/game-ui/content-warning/)
- [Web書き出し](/novelworks-docs/ja/publish/web-export/)
- [無料体験版](/novelworks-docs/ja/getting-started/demo-edition/)
