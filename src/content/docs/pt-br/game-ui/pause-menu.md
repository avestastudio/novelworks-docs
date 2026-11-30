---
title: Menu de pausa
description: O menu que os jogadores abrem durante o jogo, com o botão direito do mouse ou com Esc.
---

O **{ui.gameUI.pauseMenu}** “abre com o botão direito do mouse ou com Esc”. Em uma tela de toque, o ambiente em que o jogo roda oferece um jeito de abri-lo.

## O que você pode mudar

- **{ui.gameUIInspector.buttonStyle}**: “{tx.gameUIInspector.sameAsFontsColors}” por padrão.
- **{ui.gameUIInspector.panelColor}**: “{tx.gameUIInspector.sameAsTheDialogueBox}” por padrão.
- **{ui.gameUIInspector.textColor}**: “{tx.gameUIInspector.sameAsTheTextColor}” por padrão.
- **{ui.gameUIInspector.skinChoiceButtons}**: por padrão, a imagem de botão escolhida em {ui.gameUI.fontsColors}, se houver. Você pode dar a esta tela uma imagem própria, ou manter as cores dela. Veja [Visual com imagens](/novelworks-docs/pt-br/game-ui/picture-skin/).
- **{ui.gameUIInspector.skinChoiceFrame}**: a mesma escolha para o painel. Veja [Visual com imagens](/novelworks-docs/pt-br/game-ui/picture-skin/).

## Os botões

Eles não podem ser editados aqui, e acompanham o idioma do jogo:

- **{rt.game.resume}**;
- **{rt.game.save}**, **{rt.game.load}**, **{rt.game.quickSave}** (F5) e **{rt.game.quickLoad}** (F9): só quando é possível salvar. **{rt.game.quickLoad}** também espera até existir um salvamento rápido;
- o botão de Inventário (com o nome “{rt.theme.inventory}”, a menos que você o tenha mudado na [tela de Inventário](/novelworks-docs/pt-br/game-ui/inventory-ui/)), quando o recurso Inventário está ativado;
- **{rt.game.history}** (H);
- **{rt.game.options}**;
- o botão de Mapa (com o nome “{rt.theme.map}”, a menos que você o tenha mudado na [tela do Botão do mapa](/novelworks-docs/pt-br/game-ui/map-button/)), quando o mapa pode ser aberto naquele momento (sempre, ou depois que a história o mostrou pela primeira vez);
- **{rt.game.backToTitle}**.

O título do painel é “{tx.game.paused}”.
