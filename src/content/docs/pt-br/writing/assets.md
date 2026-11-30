---
title: Recursos
description: Importe imagens, vídeos e sons, escolha o tipo delas e gerencie-as na aba Recursos.
---

Toda imagem do seu jogo é um **recurso** do seu projeto: cenários, imagens de personagens, ilustrações, objetos e imagens para as telas do próprio jogo. Elas ficam na aba **{ui.leftPanel.assets}** e são copiadas para a pasta `assets` do seu projeto. Os vídeos para [cenários animados](/novelworks-docs/pt-br/writing/ambience-and-animated-backgrounds/) e os [sons](/novelworks-docs/pt-br/writing/sound/) também ficam lá.

## Formatos e limites

- Imagens: **PNG, JPG, WebP e GIF** (também `.jpeg`). Arquivos GIF, WebP e PNG animados se movem no jogo.
- Vídeos: **MP4 e WebM**, aceitos na aba Recursos, quando você solta arquivos na janela, onde você escolhe o cenário de um momento, para uma [cinemática](/novelworks-docs/pt-br/writing/cinematics-and-video/) e (só WebM) para a expressão de um personagem.
- Sons: **MP3, OGG e WAV**.
- Até **50 MB** por imagem. Outros arquivos são ignorados, e o NovelWorks lista quais. Vídeos e sons nunca são recusados pelo tamanho, mas acima de 40 MB de vídeo uma mensagem avisa que um jogo web com vídeo demora mais para carregar.
- Nada é redimensionado nem convertido. Um cenário menor que a tela do jogo é esticado e pode ficar borrado, e a janela de importação avisa você.

## Importar imagens

De três maneiras:

- Clique em **{ui.assetsTab.import}** na aba Recursos (você pode escolher vários arquivos: imagens, vídeos ou sons).
- **Arraste arquivos para a janela do editor.** Uma camada mostra “{tx.dropOverlay.dropYourImagesHere}”. Depois de soltar, a aba Recursos abre.
- Use o atalho de importação de um seletor, por exemplo quando você escolhe um cenário ou uma expressão, ou o botão de importação da [aba Som](/novelworks-docs/pt-br/writing/sound/).

Uma janela pede então que você confira **{ui.importDialog.name}** e **{ui.importDialog.type}** de cada imagem. O NovelWorks adivinha o tipo para poupar o seu tempo: uma imagem com transparência é considerada um sprite, uma imagem paisagem ou quadrada, um cenário, e uma imagem retrato, um sprite. Um vídeo começa como cenário, e pode ser Fundo, CG ou, só para um WebM, Sprite de personagem (um MP4 é recusado para um personagem: veja [Cinemáticas e personagens em vídeo](/novelworks-docs/pt-br/writing/cinematics-and-video/)). Um som com menos de 1 MB é considerado um efeito sonoro, e um maior, uma música. Você pode mudar cada palpite. **{ui.dialogs.cancel}** não copia nada.

Para um **sprite de personagem**, você também pode escolher **{ui.importDialog.addToCharacter}**: um personagem existente ou **{ui.importDialog.newCharacter}**, e o **{ui.importDialog.expressionName}**. Se um arquivo se chamar `mia_happy` e um personagem se chamar Mia, o NovelWorks propõe Mia e “happy” sozinho. Com várias imagens, você pode definir o tipo ou o personagem de todas de uma vez.

## Importar uma animação

O pequeno botão com uma claquete ao lado de **{ui.assetsTab.import}** importa uma animação. Ele transforma uma pasta de imagens PNG numeradas, exportadas pelo Live2D ou por qualquer outro programa de animação, em uma só imagem animada, a 24, 30 ou 60 imagens por segundo. Ele também aceita um GIF ou um WebP animado como estão. Veja [Animações: sequências PNG e Live2D](/novelworks-docs/pt-br/writing/animations/).

## Tipos de imagem

| Tipo | Para que serve |
|---|---|
| {ui.assetTypes.background} | Preenche a tela atrás dos personagens. |
| {ui.assetTypes.characterSprite} | Uma imagem de um personagem, usada para as expressões. |
| {ui.assetTypes.cG} | Uma ilustração em tela cheia para um evento especial. |
| {ui.assetTypes.prop} | Uma imagem de um objeto (uma chave, uma carta…), colocada no palco dos momentos de exploração. |
| {ui.assetTypes.uI} | Uma imagem para as telas do próprio jogo: caixa de diálogo, logo, botões. |
| {ui.assetTypes.avatar} | Um pequeno retrato exibido ao lado do nome do falante. |
| {ui.assetTypes.clothing} | {tx.assetTypes.clothingHelp} Veja [Roupas](/novelworks-docs/pt-br/writing/outfits/). |
| {ui.assetTypes.music} | {tx.assetTypes.musicHelp} |
| {ui.assetTypes.sound} | {tx.assetTypes.soundHelp} |
| {ui.assetTypes.voice} | {tx.assetTypes.voiceHelp} |

O seletor de cenário oferece cenários e CGs. O seletor de expressão oferece só sprites de personagem, nunca peças de roupa.

## A aba Recursos

Etiquetas filtram a lista por tipo, com o número de arquivos em cada um. Todos os sons ficam em **{ui.assetsTab.sounds}**. Selecione um arquivo para vê-lo no inspetor (um som tem um pequeno player):

- **{ui.assetInspector.name}**: o nome exibido no NovelWorks. Mudá-lo não renomeia o arquivo;
- **{ui.assetInspector.type}**: você pode mudá-lo a qualquer momento;
- **{ui.assetInspector.usedIn}**: onde a imagem é usada, ou “{tx.assetInspector.notUsedYet}”;
- **{ui.assetInspector.file}**: o arquivo dela na pasta `assets`.

Clique com o botão direito em uma imagem para **{ui.contextMenus.rename}**, **{ui.contextMenus.showUsages}** e **{ui.contextMenus.delete}**.

Os nomes de arquivo são limpos (os caracteres que um nome de arquivo não pode conter são removidos) e, se um nome já estiver em uso, o novo arquivo vira `name-2.png`, `name-3.png`… Um nome também conta como em uso quando uma imagem que você excluiu ainda o usa nos backups do projeto. Um arquivo existente nunca é sobrescrito, então restaurar um backup sempre traz de volta a imagem certa.

## Substituir uma imagem

Uma imagem em si não pode ser substituída no lugar. Para um personagem, clique na imagem de uma expressão e escolha **{ui.characterInspector.changeImage}**: isso importa ou escolhe outra imagem e faz a expressão apontar para ela. A imagem antiga continua na aba Recursos.

## Excluir uma imagem

Clique em **{ui.assetInspector.deleteImage}** (**{ui.assetInspector.deleteSound}** para um som). O NovelWorks pergunta antes. Se a imagem for usada, ele lista onde e avisa que esses lugares ficarão sem imagem. O arquivo não é apagado na hora: quando você salva, ele é movido para `backups/deleted-assets`, e volta se você desfizer ou restaurar um backup. Veja [Salvar, backups e desfazer](/novelworks-docs/pt-br/getting-started/saving-and-undo/).
