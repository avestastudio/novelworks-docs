---
title: "ムービーと動画の中のキャラクター"
description: 物語の途中で全画面の動画を音声つきで再生します。キャラクターに動画の表情を付けることもできます。
---

ゲームの中で、動画には2つの役割があります。

- {ui.moments.cinematic}:オープニング、回想、劇的な場面などの、音声つきの全画面動画です。終わると、物語が自動で先へ進みます。
- **キャラクターの表情**:呼吸やまばたきをするキャラクターのような、ループする短い動画です。背景が透明な WebM 動画です。

動画は[アニメーション背景](/novelworks-docs/ja/writing/ambience-and-animated-backgrounds/)にもなります。

## ムービーを追加する

ムービーは、セリフや選択肢と同じく、カットの種類の1つです。

1. 動画を再生したい位置の、直前のカットを選びます。
2. タイムラインの上部（カードの上）で「{ui.timeline.addOther}」をクリックし、「{ui.moments.cinematic}」を選びます。新しいカットが、選んだカットのあとに追加されます。
3. ゲーム画面に「{tx.cinematic.noVideoYet}」と表示されます。「{ui.cinematic.choose}」をクリックします。
4. プロジェクトの動画を選ぶか、選択画面から新しい動画を読み込みます。ここで読み込んだ動画は「{ui.assetTypes.cG}」になります。選択画面には、タイプが「{ui.assetTypes.background}」と「{ui.assetTypes.cG}」の動画が表示されます。

設定は、右のパネルの「{ui.inspectorTabs.text}」タブにあります。エディターでは、ゲーム画面に動画の最初のコマが再生マーク付きで表示されます。タイムラインのカードには、動画の名前が表示されます。

![テキストタブのムービーの設定。動画、音量、音楽、スキップ、つなぎ方があります。](/novelworks-docs/screenshots/cinematic-settings.png)

## ムービーの設定

| 設定 | 働き | 新しいムービーでは |
|---|---|---|
| 動画と「{ui.cinematic.change}」 | 再生する動画です。{tx.cinematic.formats} | なし |
| {ui.cinematic.volume} | 動画の音の大きさです。0〜100 %。 | 100 % |
| {ui.cinematic.stopMusic} | 動画の再生中、ゲームの音楽が止まります。次のカットで戻ります。 | オン |
| {ui.cinematic.skippable} | プレイヤーは最後まで見る前に動画を飛ばせます。最後まで見てほしい動画ではオフにします。 | オン |
| {ui.cinematic.transition} | 「{ui.cinematic.fade}」:動画は黒をはさんで始まり、終わります。「{ui.cinematic.cut}」:フェードなし。 | {ui.cinematic.fade} |

## プレイヤーに見えるもの

- 動画は黒い背景の上に画面いっぱいに表示され、どこまで再生したかを示す細いバーが付きます。動画は全体が見えたままです。形がゲームと違うときは、まわりに黒い帯が付きます。
- 動画は必ず最初から再生されます。終わると、クリックしなくても次のカットに進みます。
- スキップできる場合は、「{rt.game.skipCinematic}」ボタンが表示されます。クリックしたり、**Esc**、**スペース**、**Enter** を押したりしても飛ばせます。

- 動画の音は、ゲームのオプションの「{rt.optionsScreen.musicVolume}」に、設定した音量をかけた大きさになります。
- ムービーの間は、クイックメニューと、インベントリとマップのボタンは隠れます。
- スキップできないムービーでは、**Esc** でポーズメニューが開き、動画は一時停止します。ポーズメニューの裏で動画が終わっていたら、プレイヤーが戻ったときに物語が進みます。
- 「{rt.game.auto}」モードでは、ゲームは動画の終わりを待ちます。「{rt.game.skip}」モードでは、スキップできるムービーは飛ばされます。スキップできないムービーでは「{rt.game.skip}」は止まります。
- Web ブラウザでは、プレイヤーが最初にクリックするかキーを押すまで、音は出せません。それより前にムービーが来た場合、再生されないのではなく、音なしで再生されます。

エディターの「{ui.topBar.play}」では、ムービーがプレイヤーと同じように再生されます。[プレイ、ここからプレイ、マップをテスト](/novelworks-docs/ja/testing/play/)を見てください。

![プレイモードで再生中のムービー。動画が画面いっぱいに表示され、右下にスキップボタンがあります。](/novelworks-docs/screenshots/cinematic-playing.png)

## 動画のないムービー

動画がない、または動画がプロジェクトから削除されたムービーは飛ばされます。ゲームはすぐに次のカットへ進みます。エディターは「{tx.shared.problems.pickCinematicVideo}」または「{tx.shared.problems.cinematicVideoDeleted}」と警告します。[問題](/novelworks-docs/ja/testing/problems/)を見てください。

動画を削除すると、その動画を使っていたムービーは動画なしになります。

## スクリプトモードでは

ムービーは、`cinematic : ` に動画の名前が続く1行で表示されます。テキストでは変更できません。動画と設定は右のパネルで変えてください。[スクリプトモードの基本](/novelworks-docs/ja/writing/script-mode/)を見てください。

## 書き出したゲームでは

各ムービーの動画は、圧縮されずにそのまま、書き出したゲームの `assets` フォルダーに入ります。大きな動画のある Web ゲームは、読み込みに時間がかかります。一度に 40 MB を超える動画を読み込むと、NovelWorks が知らせます。[Web書き出し](/novelworks-docs/ja/publish/web-export/)を見てください。

## 動画の中のキャラクター

キャラクターの表情は、画像の代わりに動画にもできます。Live2D のアニメーションや、ソフトが動画として書き出すアニメーションを使う方法です。

動画は**背景が透明な WebM**(「アルファチャンネル」付き)でなければなりません。キャラクターのまわりの透けた部分を保てるのは WebM だけです。

1. アニメーションソフトから、透明部分つきの WebM 動画としてアニメーションを書き出します。やり方はソフトごとに違うので、ヘルプを見てください。
2. 「{ui.leftPanel.characters}」タブでキャラクターを選び、「{ui.characterInspector.addExpression}」をクリックします。または、表情の画像をクリックして差し替えます(ツールチップには「{ui.characterInspector.changeImage}」と表示されます)。
3. 動画を選ぶか、選択画面から読み込みます。「{ui.assetsTab.import}」で読み込み、タイプを「{ui.assetTypes.characterSprite}」にしてもかまいません。

ゲームの中では、動画の表情は動く画像と同じように、音なしでループ再生されます。エディターでは、最初のコマが表示されます。

動画の表情には服を重ねられません。クローゼットには「{tx.wardrobe.videoNoClothes}」と表示されます。[衣装とクローゼット](/novelworks-docs/ja/writing/outfits/)を見てください。

### MP4 動画はキャラクターには使えません

MP4 動画は、キャラクターの表情にできません。選ぶと、NovelWorks は「{tx.video.mp4CharacterTitle}」というウインドウを表示し、次のように説明します。

- 「{tx.video.mp4CharacterWhy}」
- 「{tx.video.mp4CharacterHow}」
- 「{tx.video.mp4CharacterElsewhere}」

「{ui.video.understood}」をクリックしてから、動画を透明部分つきの WebM として書き出し直すか、GIF やアニメーション WebP を使ってください。アニメーションを動く画像に変えることもできます。[アニメーション：連番 PNG と Live2D](/novelworks-docs/ja/writing/animations/)を見てください。

## 動画の形式

| 用途 | 形式 |
|---|---|
| ムービー | MP4 または WebM |
| 背景または CG | MP4 または WebM(ループ再生、音なし) |
| キャラクターの表情 | 背景が透明な WebM のみ |

動画がサイズで拒否されることはありません。

## 関連ページ

- [アニメーション：連番 PNG と Live2D](/novelworks-docs/ja/writing/animations/)
- [キャラクターと表情](/novelworks-docs/ja/writing/characters/)
- [カットとセリフ](/novelworks-docs/ja/writing/moments-and-dialogue/)
- [素材](/novelworks-docs/ja/writing/assets/)
