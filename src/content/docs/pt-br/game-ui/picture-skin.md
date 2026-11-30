---
title: "Visual com imagens"
description: Use suas próprias imagens para os botões e as molduras do seu jogo, e dê às telas de menu uma imagem de fundo.
---

O visual com imagens permite desenhar os botões e as molduras do seu jogo com as suas próprias imagens, em vez de cores lisas. Você o define uma vez, e todas as telas o usam. Depois, cada tela pode mantê-lo, usar imagens próprias ou voltar às cores dela.

## Definir o visual com imagens

1. No modo **{ui.topBar.gameUI}**, clique em **{ui.gameUI.fontsColors}** na lista de telas.
2. Encontre a seção **{ui.gameUIInspector.skinTitle}**.
3. Em **{ui.gameUIInspector.skinButton}**, clique em **{ui.gameUIInspector.choose_c7f937}** e escolha uma imagem do tipo {ui.assetTypes.uI}, ou importe uma nova (ela recebe esse tipo).
4. Em **{ui.gameUIInspector.skinPanel}**, faça o mesmo para as molduras.

![A seção Visual com imagens de Fontes e cores, com uma imagem de botão e uma imagem de moldura, e a prévia usando as duas.](/novelworks-docs/screenshots/picture-skin-fonts-colors.png)

- **A imagem dos botões** é usada pelos botões dos menus, das escolhas, do menu rápido, da tela de título e das outras telas.
- **A imagem das molduras** é usada pelos menus, pelos espaços de salvamento, pelos avisos e pela caixa de diálogo quando ela usa uma cor.

Sem imagem, os botões usam o estilo e as cores de botão, e as molduras usam as cores delas, como antes.

### O botão sob o ponteiro

Depois que uma imagem de botão é escolhida, aparece um segundo campo: **{ui.gameUIInspector.skinButtonHover}**. Ele é opcional. Escolha aqui uma segunda imagem, por exemplo uma versão mais clara do botão. O jogo a mostra quando o ponteiro está sobre um botão, e quando o jogador chega ao botão pelo teclado. Sem ela, o botão mantém a mesma imagem.

### Cantos que mantêm o tamanho

Botões e molduras têm muitos tamanhos. Para a sua imagem não ficar deformada, deixe **{ui.gameUIInspector.skinKeepCorners}** ligado (ele vem ligado por padrão): os cantos mantêm o tamanho, e só as bordas e o meio esticam.

- **{ui.gameUIInspector.skinCornerSize}**: quanto da sua imagem conta como canto, de 1 a 50 % da imagem (25 % por padrão). Ajuste para que cada canto contenha o seu enfeite ou a sua borda arredondada inteira.
- Desligue a opção, e a imagem inteira estica até o tamanho de cada botão ou moldura.

Uma imagem com o meio liso e os cantos decorados funciona melhor. As partes transparentes da imagem continuam transparentes.

## Cada tela: imagens próprias ou cores

As telas com botões ou molduras têm uma escolha **{ui.gameUIInspector.skinChoiceButtons}**, e algumas uma escolha **{ui.gameUIInspector.skinChoiceFrame}**. Cada uma tem três opções:

- **{ui.gameUIInspector.skinGeneral}** (o padrão): a imagem escolhida em **{ui.gameUI.fontsColors}**. Se ainda não houver nenhuma, a tela usa as cores dela.
- **{ui.gameUIInspector.skinOwn}**: uma imagem só para esta tela. Escolha-a nos campos que aparecem. Eles funcionam como os de **{ui.gameUI.fontsColors}**: uma imagem sob o ponteiro para os botões, e as configurações dos cantos.

- **{ui.gameUIInspector.skinNone}**: nenhuma imagem nesta tela. Ela usa as cores definidas abaixo.

| Tela | Botões | Moldura |
|---|---|---|
| {ui.gameUI.titleScreen} | sim | |
| {ui.gameUI.choices} | sim | |
| {ui.gameUI.pauseMenu} | sim | sim |
| {ui.gameUI.saveLoad} | sim | sim (os espaços) |
| {ui.gameUI.history} | sim | |
| {ui.gameUI.options} | sim | |
| {ui.quickMenu.title} | sim | |
| {ui.gameUI.inventory} | sim | sim |
| {ui.gameUI.mapButton} | sim | |
| {ui.gameUI.notices} | | sim |
| {ui.gameUI.contentWarning} | sim | |
| {ui.gameUI.credits} | sim | |
| {ui.gameUI.chapters} | sim | |

Se você escolher **{ui.gameUIInspector.skinOwn}** mas ainda não escolher uma imagem, a tela não muda.

![A tela Menu de pausa: os botões e a moldura usam o visual geral, e o painel da direita mostra as três escolhas.](/novelworks-docs/screenshots/picture-skin-pause-menu.png)

### A caixa de diálogo

Quando a caixa de diálogo usa um fundo do tipo **{ui.gameUIInspector.color}** e **{ui.gameUI.fontsColors}** tem uma imagem de moldura, a caixa usa essa imagem de moldura. A seção de fundo dela passa a oferecer **{ui.gameUIInspector.skinGeneral}** ou **{ui.gameUIInspector.skinNone}**. Quando a caixa usa a sua própria **{ui.gameUIInspector.image}**, essa imagem tem prioridade. Veja [Caixa de diálogo](/novelworks-docs/pt-br/game-ui/dialogue-box/).

## Uma imagem de fundo para as telas de menu

Estas telas podem ter uma **{ui.gameUIInspector.skinBackground}**: {ui.gameUI.saveLoad}, {ui.gameUI.history}, {ui.gameUI.options}, {ui.gameUI.theEnd}, {ui.gameUI.contentWarning}, {ui.gameUI.credits} e {ui.gameUI.chapters}.

Escolha um cenário ou uma imagem de interface. Ela cobre a tela inteira, por cima da cor de fundo e por baixo dos botões e do texto. Se a imagem não tiver o formato da tela, as bordas dela são cortadas. Sem imagem, a tela mostra a cor de fundo.

A tela de título tem a sua própria configuração de fundo. Veja [Tela de título](/novelworks-docs/pt-br/game-ui/title-screen/).

## Casos especiais e limites

- **Projetos antigos** ficam exatamente iguais: um projeto sem visual com imagens mantém as cores em todo lugar.
- **Alto contraste.** Um jogador que liga {rt.optionsScreen.highContrast} nas opções do jogo não vê as imagens do visual nem as imagens de fundo: botões e molduras ganham um contorno branco, para tudo continuar fácil de ver. Veja [Opções e acessibilidade](/novelworks-docs/pt-br/player/options-and-accessibility/).
- **Excluir uma imagem.** Se você excluir uma imagem que o visual usa, ela é retirada. Uma tela que a tinha como imagem própria volta a seguir o visual geral.
- **Exportação.** As imagens do visual e as imagens de fundo vão para o jogo exportado.
- **Modelos.** Um modelo pode guardar o seu visual com imagens e as suas imagens de fundo, com as próprias imagens. Veja [Modelos](/novelworks-docs/pt-br/game-ui/templates/).

## Páginas relacionadas

- [Fontes e cores](/novelworks-docs/pt-br/game-ui/fonts-and-colors/)
- [Visão geral da interface do jogo](/novelworks-docs/pt-br/game-ui/game-ui-editor/)
- [Modelos](/novelworks-docs/pt-br/game-ui/templates/)
