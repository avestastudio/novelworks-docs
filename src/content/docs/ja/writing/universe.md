---
title: "世界観：ゲームの世界"
description: "世界について知っていることを1か所にまとめます。キャラクターの設定、関係、場所、過去のできごと、アイデア。プレイヤーには決して見えません。"
---

世界観は、ゲームの世界について知っていることを置いておく場所です。キャラクターがどんな人か、おたがいをどう思っているか、物語の場所、物語が始まる前に起きたこと、まとまっていないアイデア。あなたのためのノートです。**ここに書いたものは、ゲームには何も入りません。**

## 世界観を開く

上部バーで {ui.topBar.world} をクリックします。モードの中の、{ui.topBar.storyMap} と {ui.topBar.gameUI} の間にあります。

世界観の上には5つのタブがあります。{ui.world.tabCharacters}、{ui.world.tabRelations}、{ui.world.tabPlaces}、{ui.world.tabTimeline}、{ui.world.tabIdeas} です。その横には鍵のマークがあり、「{tx.world.neverExported}」と念を押します。何かを追加するボタンは同じバーの右にあり、タブによって変わります。

ここでの操作はすべて **Cmd+Z** / **Ctrl+Z** で取り消せます。シートを開いているときも同じです。内容はプロジェクトと一緒に保存されます。

## キャラクター

キャラクターごとにカードがあり、デフォルトの表情が肖像として表示されます。カードには、シートの最初の行、書くほど伸びるバー、そしてゲームのキャラクターなら、セリフの数と登場するシーンの数が表示されます。

![世界観のキャラクタータブ。キャラクターごとにカードがあり、肖像と、シートがどれだけ書けたかを示すバーがあります。](/novelworks-docs/screenshots/universe-characters.png)

### キャラクターのシート

カードをクリックすると、シートが開きます。8つの欄があり、それぞれに書くのを助ける質問が付いています。

![キャラクターのシート。左に肖像、右に8つの欄、その下にキャラクターが話すシーンがあります。](/novelworks-docs/screenshots/universe-character-sheet.png)

- {ui.world.fieldSummary}
- {ui.world.fieldGoal}
- {ui.world.fieldFear}
- {ui.world.fieldSecret}
- {ui.world.fieldSpeech}
- {ui.world.fieldAge}
- {ui.world.fieldLikes}
- {ui.world.fieldDislikes}

好きなだけ、多くても少なくても書いてかまいません。入力した文は、そのまま保存されます。

欄の下には:

- {ui.world.theirLinks} には、このキャラクターとつながっている人が並びます。クリックすると[関係](#関係)に移ります。
- {ui.world.inYourStory} には、キャラクターが話したり画面に出たりするシーンが、セリフの数とともに並びます。NovelWorks が自動で調べます。シーンをクリックすると開きます。

### 書きながらシートを見る

「{ui.topBar.story}」モードで、「{ui.leftPanel.characters}」タブのキャラクターを選びます。インスペクターに小さな {ui.world.inTheUniverse} の欄が表示され、書いてあれば {ui.world.fieldSummary}、{ui.world.fieldGoal}、{ui.world.fieldSpeech} が出ます。そのボタン {ui.world.openSheet}(これらの欄が空のときは {ui.world.fillSheet})でシートに移ります。

### 想像の中だけのキャラクター

ゲームに登場させる前に、キャラクターを書いておけます。{ui.world.addIdeaCharacter} をクリックし、名前を付けてシートを埋めます。カードには {ui.world.notInGameYet} と表示されます。

シートのいちばん下には:

- {ui.world.makeReal} は、そのキャラクターをゲームのキャラクターに加えます。先に名前を付けてください。名前がないとボタンはグレーのままです。シートとつながりはそのまま残ります。キャラクターは「{ui.leftPanel.characters}」タブに表示され、表情を追加できます。体験版では、体験版のキャラクター数の制限がかかります。[無料体験版](/novelworks-docs/ja/getting-started/demo-edition/)を見てください。
- {ui.world.removeIdea} は、そのアイデアをつながりごと削除します。

新しいアイデアのシートを何も書かずに閉じると、残りません。

## 関係

{ui.world.tabRelations} タブには、キャラクター、想像のキャラクター、そして中央の {ui.world.player} がつながった図が描かれます。

![関係のタブ。プレイヤーのまわりにキャラクターが並び、色のついた線でつながり、それぞれの線に短い言葉が付いています。](/novelworks-docs/screenshots/universe-relationships.png)

### 2人をつなぐ

1. {ui.world.linkPeople} をクリックします。
2. 1人目をクリックし、次に2人目をクリックします。(1人目をもう一度クリックすると取り消せるので、別の人をクリックします。)新しいつながりは最初 {ui.world.kindFriendship} になります。
3. つながりが現れ、右にそのパネルが開きます。

2人がすでにつながっているときは、2本目を作らずに、そのつながりを開きます。つなぐのをやめるには {ui.world.cancel} をクリックします。

### 物語の中で変わるつながり

図の上にある3つのボタンで、物語の時点を選びます。{ui.world.stageStart}、{ui.world.stageMiddle}、{ui.world.stageEnd} です。つながりごとに、それぞれの時点の短い言葉を書けるので、2人が近づいたり離れたりする様子を追えます。時点を変えると、線の上の言葉も変わります。その時点に何も書いていないつながりには {ui.world.toWrite} と表示されます。

つながりのパネルでは:

- 選んだ時点でのつながりの状態を書きます。
- {ui.world.linkType} を選びます。{ui.world.kindFriendship}、{ui.world.kindLove}、{ui.world.kindRivalry}、{ui.world.kindFamily}、{ui.world.kindSecret} です。それぞれ、図の上で別の色になります。
- {ui.world.whatChangesIt} で、[変数](/novelworks-docs/ja/branching/variables/)を1つ選べます。これは自分のためのメモで、ゲームには何も影響しません。
- {ui.world.removeLink} は、そのつながりを削除します。

### 図の中を動く

- 人を**ドラッグ**すると、好きな場所に置けます。NovelWorks がその位置を覚えます。
- 人を**クリック**すると、右にその人のつながりがすべてと {ui.world.openSheet} が表示されます。ほかの人の線は薄くなります。
- 線の上の言葉を**クリック**すると、そのつながりが開きます。

## 場所

{ui.world.tabPlaces} タブには、読み込んだ背景ごとにカードが自動で作られます。まだ画像のない場所も {ui.world.addIdeaPlace} で追加できます。そのカードには {ui.world.noBackgroundYet} と表示されます。

カードをクリックすると、場所が開きます。次のことを書けます。

- {ui.world.fieldPlaceName}
- {ui.world.fieldFeeling}
- {ui.world.fieldMemory}
- {ui.world.fieldDetails}

左には、場所の画像があります。

- プラスのボタンで、場所に背景(画像または動画)を追加するか、新しく読み込みます。1つの場所に複数の背景を持たせられます。たとえば、同じ通りの昼と夜です。背景は1つの場所にしか属しません。ここで追加すると、ほかの場所からは外れます。
- 小さな画像の×は、場所に画像が2つ以上あるとき、その画像を場所から外します。外した画像は、また自分のカードを持ちます。

{ui.world.inYourStory} には、場所の背景のどれかを使っているシーンが並びます。クリックすると開きます。

{ui.world.clearPlace} は、場所について書いたことを消します。背景から作られた場所は、背景ごとのふつうのカードに戻ります。画像のない場所のアイデアは消えます。何も書かずに閉じた新しい場所のアイデアは残りません。

## 年表

{ui.world.tabTimeline} タブには2つの列があります。

**{ui.world.beforeTheGame}**:物語が始まる前に起きたことです。{ui.world.addEvent}(または列の最後の {ui.world.add})をクリックして、次の欄を埋めます。

- {ui.world.whatHappened}:できごとの短い名前。
- {ui.world.inAFewWords}。
- {ui.world.whoWasThere}:キャラクターの肖像をクリックして、追加したり外したりします。

{ui.world.earlier} と {ui.world.later} で、列の中のできごとを動かします。{ui.world.removeEvent} で削除します。

**{ui.world.duringTheGame}**:シーンが、シーン一覧の順に、最初の背景と[執筆状況](/novelworks-docs/ja/writing/notes/)とともに並びます。クリックすると、{ui.world.inAFewWords} にシーンの概要を書けます。これはシーン自身の概要と同じものなので、シーンの概要が表示されるところならどこでも見えます。パネルには {ui.world.whoIsThere} と、{ui.world.openScene} ボタンもあります。

## アイデア

{ui.world.tabIdeas} タブは、カードを自由に置けるボードです。4つのボタンでカードを追加します。

- {ui.world.noteIdea}:物語のアイデア。
- {ui.world.noteRule}:世界の中でいつも正しいこと。
- {ui.world.noteCheck}:あとで確かめること。
- {ui.world.noteImage}:プロジェクトの画像(背景、CG、キャラクターの画像、小道具)、または新しく読み込む画像。

カードにはタイトルがあり、画像以外には本文もあります。カードの上の帯をドラッグすると動かせます。×で削除します。

{ui.world.noteIdea} のカードでは、{ui.world.makeScene} で新しいシーンを作れます。カードのタイトルがシーンの名前に、カードの本文がシーンの概要になります。シーンはシーン一覧と[ストーリーマップ](/novelworks-docs/ja/branching/story-map/)に表示されます。カードはボードに残ります。

## 何かを削除するとき

- **キャラクターの場合**:シートに文があるか、つながりがあるときは、警告に「{tx.shared.references.universeSheet}」と表示されます。シートとつながりはキャラクターと一緒に削除され、年表のできごとからも外されます。
- **背景の場合**:その画像だけを表示していた場所は、画像と一緒に消えます。名前を付けたり説明を書いたりした場所は、画像なしで残ります。ボードの画像カードは削除されます。

「{ui.topBar.undo}」(**Cmd+Z** / **Ctrl+Z**)ですべて元に戻ります。キャラクターや画像の右クリックメニューにある {ui.contextMenus.showUsages} では、世界観のどこで使われているかも表示されます。

## プレイヤーに見えるもの

何も見えません。[Web 用にゲームを書き出す](/novelworks-docs/ja/publish/web-export/)ときも、[Steam ワークショップ](/novelworks-docs/ja/publish/steam-workshop/)で公開するときも、世界観は含まれません。秘密は秘密のままです。

ただし、世界観はプロジェクトのファイル `project.json` に残るので、プロジェクトのフォルダーを渡した相手は読めます。

## 関連ページ

- [キャラクター](/novelworks-docs/ja/writing/characters/)
- [メモ、概要、執筆状況](/novelworks-docs/ja/writing/notes/)
- [ストーリーマップ](/novelworks-docs/ja/branching/story-map/)
- [変数](/novelworks-docs/ja/branching/variables/)
