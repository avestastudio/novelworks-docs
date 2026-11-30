---
title: Tela final
description: A tela mostrada quando a história acaba, e como ela difere de um momento Final.
---

**{ui.gameUI.theEnd}** é “mostrada quando a história termina”: quando o jogo chega ao fim de uma cena e nada vem depois. Ela **não** é a tela de um [momento Final](/novelworks-docs/pt-br/branching/endings/), que mostra o nome do final.

## O que você pode mudar

- **{ui.gameUIInspector.text}**: o título mostrado em letras grandes. O padrão é “Fim”. Se você o esvaziar, nenhum título aparece.
- **{ui.gameUIInspector.backgroundColor}**: uma cor lisa, preta por padrão.
- **{ui.gameUIInspector.skinBackground}**: opcional. Ela cobre a tela inteira, por cima da cor de fundo. Veja [Visual com imagens](/novelworks-docs/pt-br/game-ui/picture-skin/).
- **{ui.gameUIInspector.textColor}**: “{tx.gameUIInspector.sameAsTheTextColor}” por padrão.

Embaixo do título, o jogo mostra “{tx.game.returnToTitle}”. Esse texto não pode ser mudado, e um clique leva o jogador de volta à tela de título.

## Créditos depois do final

Se você ativou os [créditos](/novelworks-docs/pt-br/game-ui/credits/) e **{ui.credits.afterEnding}**, os créditos rolam quando o jogador clica para sair de um final. Isso vale para esta tela e para um [momento Final](/novelworks-docs/pt-br/branching/endings/). Quando os créditos se fecham, o jogo volta à tela de título.
