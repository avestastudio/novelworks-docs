---
title: 終了画面
description: ストーリーが終わったときに表示される画面と、エンディングのカットとの違いです。
---

「{ui.gameUI.theEnd}」は「物語が終わったときに表示されます」。つまり、ゲームがシーンの最後まで進み、その後に何も続かないときです。エンディング名を表示する[エンディングのカット](/novelworks-docs/ja/branching/endings/)の画面とは**別物**です。

## 変更できること

- 「{ui.gameUIInspector.text}」:大きな文字で表示されるタイトルです。初期設定は「終わり」です。空にすると、タイトルは表示されません。
- 「{ui.gameUIInspector.backgroundColor}」:単色で、初期設定は黒です。
- 「{ui.gameUIInspector.skinBackground}」:任意です。背景色の上から、画面全体をおおいます。[画像スキン](/novelworks-docs/ja/game-ui/picture-skin/)を参照してください。
- 「{ui.gameUIInspector.textColor}」:初期設定は「{tx.gameUIInspector.sameAsTheTextColor}」です。

タイトルの下には「{tx.game.returnToTitle}」と表示されます。この文は変更できません。クリックすると、プレイヤーはタイトル画面に戻ります。

## エンディングの後のクレジット

[クレジット](/novelworks-docs/ja/game-ui/credits/)と「{ui.credits.afterEnding}」をオンにしている場合、プレイヤーがクリックしてエンディングを離れるときにクレジットが流れます。これはこの画面でも、[エンディングのカット](/novelworks-docs/ja/branching/endings/)でも同じです。クレジットが閉じると、ゲームはタイトル画面に戻ります。
