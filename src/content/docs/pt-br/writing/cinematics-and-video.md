---
title: "Cinemáticas e personagens em vídeo"
description: Toque um vídeo em tela cheia com som no meio da sua história, e dê a um personagem uma expressão feita de vídeo.
---

Um vídeo pode ter dois papéis no seu jogo:

- uma {ui.moments.cinematic}: um vídeo em tela cheia com som, como uma abertura, um flashback ou uma cena dramática. Quando ele termina, a história continua sozinha;
- uma **expressão de personagem**: um vídeo curto que fica em loop, como um personagem que respira e pisca. É um vídeo WebM com fundo transparente.

Os vídeos também podem ser [cenários animados](/novelworks-docs/pt-br/writing/ambience-and-animated-backgrounds/).

## Adicionar uma cinemática

Uma cinemática é um tipo de momento, como uma fala ou uma escolha.

1. Selecione o momento depois do qual o vídeo deve tocar.
2. No cabeçalho da linha do tempo, acima dos cartões, clique em **{ui.timeline.addOther}** e depois em **{ui.moments.cinematic}**. O novo momento é adicionado depois do selecionado.
3. A tela do jogo diz “{tx.cinematic.noVideoYet}”. Clique em **{ui.cinematic.choose}**.
4. Escolha um vídeo do seu projeto, ou importe um novo pelo seletor. Um vídeo importado aqui vira um **{ui.assetTypes.cG}**. O seletor mostra os vídeos do tipo **{ui.assetTypes.background}** e **{ui.assetTypes.cG}**.

As configurações ficam na aba **{ui.inspectorTabs.text}** do painel da direita. No editor, a tela do jogo mostra a primeira imagem do vídeo com um sinal de play. O cartão da linha do tempo mostra o nome do vídeo.

![As configurações de uma cinemática na aba Texto: o vídeo, o volume, a música, a opção de pular e a transição.](/novelworks-docs/screenshots/cinematic-settings.png)

## As configurações de uma cinemática

| Configuração | O que faz | Em uma nova cinemática |
|---|---|---|
| O vídeo, com **{ui.cinematic.change}** | O vídeo que toca. {tx.cinematic.formats} | nenhum |
| {ui.cinematic.volume} | A altura do som do vídeo, de 0 a 100 %. | 100 % |
| {ui.cinematic.stopMusic} | A música do jogo fica em silêncio enquanto o vídeo toca. Ela volta no momento seguinte. | ligado |
| {ui.cinematic.skippable} | Os jogadores podem passar o vídeo antes do fim. Desligue para um vídeo que eles precisam ver até o fim. | ligado |
| {ui.cinematic.transition} | **{ui.cinematic.fade}**: o vídeo entra e sai passando pelo preto. **{ui.cinematic.cut}**: sem esmaecimento. | {ui.cinematic.fade} |

## O que os jogadores veem

- O vídeo preenche a tela sobre um fundo preto, com uma barra fina que mostra até onde ele já tocou. O vídeo inteiro fica visível: se o formato dele for diferente do formato do seu jogo, aparecem faixas pretas em volta.
- O vídeo sempre começa do início. Quando ele termina, a história continua com o momento seguinte, sem clique.
- Se os jogadores puderem pulá-lo, aparece um botão **{rt.game.skipCinematic}**. Eles também podem clicar, ou apertar **Esc**, **Espaço** ou **Enter**.

- O som do vídeo segue o volume **{rt.optionsScreen.musicVolume}** das opções do jogo, multiplicado pelo volume que você escolheu.
- O menu rápido e os botões de Inventário e Mapa ficam escondidos durante uma cinemática.
- Em uma cinemática que os jogadores não podem pular, **Esc** abre o menu de pausa, que pausa o vídeo. Se o vídeo terminou por trás do menu de pausa, a história continua quando os jogadores voltam.
- No modo **{rt.game.auto}**, o jogo espera o fim do vídeo. No modo **{rt.game.skip}**, uma cinemática que os jogadores podem pular é passada; **{rt.game.skip}** para em uma que eles não podem pular.
- Em um navegador web, o som não é permitido antes do primeiro clique ou do primeiro toque de tecla do jogador. Se uma cinemática vier antes disso, ela toca sem som em vez de não tocar.

**{ui.topBar.play}** no editor toca as cinemáticas como os seus jogadores vão vê-las. Veja [Jogar, Jogar daqui, Testar mapa](/novelworks-docs/pt-br/testing/play/).

![Uma cinemática tocando no modo Jogar: o vídeo preenche a tela, com o botão Pular embaixo, à direita.](/novelworks-docs/screenshots/cinematic-playing.png)

## Uma cinemática sem vídeo

Uma cinemática sem vídeo, ou cujo vídeo foi excluído do seu projeto, é passada: o jogo vai direto para o momento seguinte. O editor avisa com “{tx.shared.problems.pickCinematicVideo}” ou “{tx.shared.problems.cinematicVideoDeleted}”. Veja [Problemas: todos os avisos](/novelworks-docs/pt-br/testing/problems/).

Se você excluir um vídeo, as cinemáticas que o usavam ficam sem vídeo.

## No modo Roteiro

Uma cinemática aparece como uma linha `cinematic : ` seguida do nome do vídeo dela. Você não pode mudá-la no texto: mude o vídeo e as configurações no painel da direita. Veja [Modo Roteiro: o básico](/novelworks-docs/pt-br/writing/script-mode/).

## No jogo exportado

O vídeo de cada cinemática vai para a pasta `assets` do jogo exportado, como está, sem compressão. Um jogo web com vídeos grandes demora mais para carregar: o NovelWorks avisa quando você importa mais de 40 MB de vídeo de uma vez. Veja [Exportação para web](/novelworks-docs/pt-br/publish/web-export/).

## Personagens em vídeo

A expressão de um personagem pode ser um vídeo em vez de uma imagem. É assim que se usa uma animação do Live2D, ou qualquer animação que o seu programa exporte como vídeo.

O vídeo precisa ser um **WebM com fundo transparente** (um “canal alfa”). Só um WebM consegue manter o espaço transparente em volta do personagem.

1. Exporte a sua animação do seu programa de animação como um vídeo WebM com transparência. Cada programa faz isso do seu jeito: veja a ajuda dele.
2. Na aba **{ui.leftPanel.characters}**, selecione o personagem e clique em **{ui.characterInspector.addExpression}**, ou clique na imagem de uma expressão para substituí-la (a dica dela diz **{ui.characterInspector.changeImage}**).
3. Escolha o vídeo, ou importe-o pelo seletor. Você também pode importá-lo com **{ui.assetsTab.import}** e definir o tipo como **{ui.assetTypes.characterSprite}**.

No jogo, uma expressão em vídeo fica em loop sem som, como uma imagem animada. No editor, ela mostra a primeira imagem.

Não dá para colocar roupas em uma expressão em vídeo. O guarda-roupa diz: “{tx.wardrobe.videoNoClothes}” Veja [Roupas e o guarda-roupa](/novelworks-docs/pt-br/writing/outfits/).

### Vídeos MP4 são recusados para personagens

Um vídeo MP4 não pode ser a expressão de um personagem. Se você escolher um, o NovelWorks mostra uma janela chamada “{tx.video.mp4CharacterTitle}”, que explica:

- “{tx.video.mp4CharacterWhy}”
- “{tx.video.mp4CharacterHow}”
- “{tx.video.mp4CharacterElsewhere}”

Clique em **{ui.video.understood}** e depois exporte o vídeo de novo como WebM com transparência, ou use um GIF ou um WebP animado. Você também pode transformar a sua animação em uma imagem animada: veja [Animações: sequências PNG e Live2D](/novelworks-docs/pt-br/writing/animations/).

## Formatos de vídeo

| Uso | Formatos |
|---|---|
| Cinemática | MP4 ou WebM |
| Cenário ou CG | MP4 ou WebM (em loop, sem som) |
| Expressão de personagem | Só WebM com fundo transparente |

Os vídeos nunca são recusados por causa do tamanho.

## Veja também

- [Animações: sequências PNG e Live2D](/novelworks-docs/pt-br/writing/animations/)
- [Personagens e expressões](/novelworks-docs/pt-br/writing/characters/)
- [Momentos e diálogo](/novelworks-docs/pt-br/writing/moments-and-dialogue/)
- [Recursos](/novelworks-docs/pt-br/writing/assets/)
