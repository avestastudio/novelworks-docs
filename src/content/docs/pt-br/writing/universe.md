---
title: "O Universo: o mundo do seu jogo"
description: "Guarde tudo o que você sabe sobre o seu mundo em um só lugar: fichas de personagens, relações, lugares, o que aconteceu antes e as suas ideias. Os jogadores nunca o veem."
---

O Universo é onde você guarda o que sabe sobre o mundo do seu jogo: quem são os seus personagens, o que eles sentem uns pelos outros, os lugares da sua história, o que aconteceu antes de ela começar e as suas ideias soltas. É um caderno só para você. **Nada dele vai para o seu jogo.**

## Abrir o Universo

Na barra superior, clique em {ui.topBar.world}. Ele fica entre os modos, entre {ui.topBar.storyMap} e {ui.topBar.gameUI}.

No alto do Universo você encontra cinco abas: {ui.world.tabCharacters}, {ui.world.tabRelations}, {ui.world.tabPlaces}, {ui.world.tabTimeline} e {ui.world.tabIdeas}. Ao lado delas, um cadeado lembra: “{tx.world.neverExported}”. O botão para adicionar algo fica à direita da mesma barra, e muda conforme a aba.

Tudo o que você faz aqui pode ser desfeito com **Cmd+Z** / **Ctrl+Z**, mesmo com uma ficha aberta, e é salvo com o seu projeto.

## Personagens

Cada um dos seus personagens tem um cartão, com a expressão padrão dele como retrato. O cartão mostra a primeira linha da ficha, uma barra que se enche à medida que você escreve e, para um personagem do seu jogo, quantas falas ele diz e em quantas cenas.

![A aba Personagens do Universo: um cartão por personagem, com um retrato e uma barra que mostra quanto da ficha está escrito.](/novelworks-docs/screenshots/universe-characters.png)

### A ficha do personagem

Clique em um cartão para abrir a ficha. Ela tem oito caixas, cada uma com uma pergunta para ajudar você:

![A ficha de um personagem: o retrato à esquerda, as oito caixas à direita e, embaixo, as cenas em que o personagem fala.](/novelworks-docs/screenshots/universe-character-sheet.png)

- {ui.world.fieldSummary}
- {ui.world.fieldGoal}
- {ui.world.fieldFear}
- {ui.world.fieldSecret}
- {ui.world.fieldSpeech}
- {ui.world.fieldAge}
- {ui.world.fieldLikes}
- {ui.world.fieldDislikes}

Escreva o quanto quiser, muito ou pouco. O seu texto é guardado enquanto você digita.

Embaixo das caixas:

- {ui.world.theirLinks} lista as pessoas a quem este personagem está ligado. Clique em uma para ir às [relações](#relações).
- {ui.world.inYourStory} lista as cenas em que o personagem fala ou está na tela, com o número de falas. O NovelWorks calcula isso para você. Clique em uma cena para abri-la.

### Ver a ficha enquanto escreve

No modo {ui.topBar.story}, selecione um personagem na aba {ui.leftPanel.characters}. O inspetor mostra uma pequena caixa {ui.world.inTheUniverse} com {ui.world.fieldSummary}, {ui.world.fieldGoal} e {ui.world.fieldSpeech} dele, quando você os escreveu. O botão dela, {ui.world.openSheet} (ou {ui.world.fillSheet} quando essas caixas estão vazias), leva você à ficha.

### Personagens que você só imagina

Você pode descrever um personagem antes de ele existir no seu jogo. Clique em {ui.world.addIdeaCharacter}, depois dê um nome a ele e preencha a ficha. O cartão dele diz {ui.world.notInGameYet}.

No pé da ficha dele:

- {ui.world.makeReal} adiciona o personagem aos personagens do seu jogo. Dê um nome a ele antes: sem nome, o botão fica cinza. A ficha e os vínculos dele continuam. O NovelWorks passa a mostrá-lo na aba {ui.leftPanel.characters}, onde você pode adicionar as expressões dele. Na demo, vale o número de personagens da demo: veja [A demo gratuita](/novelworks-docs/pt-br/getting-started/demo-edition/).
- {ui.world.removeIdea} exclui a ideia, com os vínculos dela.

Se você fechar a ficha de uma ideia nova sem escrever nada, ela não é guardada.

## Relações

A aba {ui.world.tabRelations} desenha uma rede dos seus personagens, dos personagens que você imagina e de {ui.world.player}, no meio.

![A aba Relações: os personagens em volta do jogador, ligados por linhas coloridas com algumas palavras em cada uma.](/novelworks-docs/screenshots/universe-relationships.png)

### Ligar duas pessoas

1. Clique em {ui.world.linkPeople}.
2. Clique na primeira pessoa, depois na segunda. (Clique de novo na primeira pessoa para cancelar e depois clique em outra.) Um vínculo novo começa como {ui.world.kindFriendship}.
3. O vínculo aparece, e o painel dele abre à direita.

Se as duas pessoas já estavam ligadas, o NovelWorks abre o vínculo delas em vez de criar um segundo. Para parar de ligar, clique em {ui.world.cancel}.

### Um vínculo que muda ao longo da história

Acima da rede, três botões escolhem um momento da sua história: {ui.world.stageStart}, {ui.world.stageMiddle} e {ui.world.stageEnd}. Cada vínculo tem algumas palavras para cada um desses momentos, para você acompanhar como duas pessoas se aproximam ou se afastam. Mude o momento, e as palavras nas linhas mudam junto. Um vínculo sem nada escrito para aquele momento diz {ui.world.toWrite}.

No painel de um vínculo:

- escreva como o vínculo está no momento que você escolheu;
- escolha o {ui.world.linkType}: {ui.world.kindFriendship}, {ui.world.kindLove}, {ui.world.kindRivalry}, {ui.world.kindFamily} ou {ui.world.kindSecret}. Cada um tem a sua própria cor na rede;
- em {ui.world.whatChangesIt}, você pode escolher uma das suas [variáveis](/novelworks-docs/pt-br/branching/variables/). É só um lembrete para você: não muda nada no jogo;
- {ui.world.removeLink} exclui o vínculo.

### Andar pela rede

- **Arraste** uma pessoa para colocá-la onde quiser. O NovelWorks se lembra disso.
- **Clique** em uma pessoa para ver todos os vínculos dela à direita, e {ui.world.openSheet}. As linhas das outras pessoas ficam apagadas.
- **Clique** nas palavras de uma linha para abrir aquele vínculo.

## Lugares

A aba {ui.world.tabPlaces} tem um cartão para cada fundo que você importou, criado para você. Você também pode adicionar um lugar que ainda não tem imagem com {ui.world.addIdeaPlace}: o cartão dele diz {ui.world.noBackgroundYet}.

Clique em um cartão para abrir o lugar. Você pode escrever:

- {ui.world.fieldPlaceName}
- {ui.world.fieldFeeling}
- {ui.world.fieldMemory}
- {ui.world.fieldDetails}

À esquerda, as imagens do lugar:

- o botão de mais adiciona um fundo (uma imagem ou um vídeo) ao lugar, ou importa um novo. Um lugar pode ter vários fundos, por exemplo a mesma rua de dia e à noite. Um fundo pertence a um só lugar: adicioná-lo aqui o tira de outro lugar;
- o X em uma imagem pequena a tira do lugar, quando o lugar tem mais de uma. Ela volta a ter um cartão próprio.

{ui.world.inYourStory} lista as cenas que usam um dos fundos do lugar. Clique em uma para abri-la.

{ui.world.clearPlace} apaga o que você escreveu sobre um lugar. Um lugar feito a partir de fundos volta a ser um cartão simples para cada fundo. Uma ideia de lugar sem imagem desaparece. Uma ideia de lugar nova deixada vazia não é guardada quando você a fecha.

## Cronologia

A aba {ui.world.tabTimeline} tem duas fileiras.

**{ui.world.beforeTheGame}**: o que aconteceu antes de a sua história começar. Clique em {ui.world.addEvent} (ou em {ui.world.add} no fim da fileira) e preencha:

- {ui.world.whatHappened}, um nome curto para o acontecimento;
- {ui.world.inAFewWords};
- {ui.world.whoWasThere}: clique nos retratos dos seus personagens para adicioná-los ou tirá-los.

{ui.world.earlier} e {ui.world.later} movem o acontecimento na fileira. {ui.world.removeEvent} o exclui.

**{ui.world.duringTheGame}**: as suas cenas, na ordem da sua lista de cenas, com o primeiro fundo e o [estado de escrita](/novelworks-docs/pt-br/writing/notes/) de cada uma. Clique em uma para escrever o resumo dela em {ui.world.inAFewWords}. É o mesmo resumo da própria cena, então você o vê em todo lugar onde o resumo da cena aparece. O painel também mostra {ui.world.whoIsThere} e um botão, {ui.world.openScene}.

## Ideias

A aba {ui.world.tabIdeas} é um quadro de cartões que você posiciona livremente. Quatro botões adicionam um cartão:

- {ui.world.noteIdea}: uma ideia para a sua história;
- {ui.world.noteRule}: algo que é sempre verdade no seu mundo;
- {ui.world.noteCheck}: algo para conferir depois;
- {ui.world.noteImage}: uma imagem do seu projeto (um cenário, um CG, uma imagem de personagem ou um objeto de cena), ou uma nova que você importa.

Cada cartão tem um título e, exceto as imagens, um texto. Arraste um cartão pela faixa de cima para movê-lo. O X o exclui.

Em um cartão {ui.world.noteIdea}, {ui.world.makeScene} cria uma nova cena com o título do cartão como nome e o texto do cartão como resumo. A cena aparece na sua lista de cenas e no [mapa da história](/novelworks-docs/pt-br/branching/story-map/). O cartão continua no quadro.

## Quando você exclui algo

- **Um personagem**: o aviso lista “{tx.shared.references.universeSheet}” quando a ficha dele tem texto ou ele tem vínculos. A ficha e os vínculos são excluídos com ele, e ele é tirado dos acontecimentos da cronologia.
- **Um fundo**: um lugar que só mostrava esta imagem desaparece com ela. Um lugar que você nomeou ou descreveu continua, sem a imagem. Um cartão de imagem no quadro é excluído.

**{ui.topBar.undo}** (**Cmd+Z** / **Ctrl+Z**) traz tudo de volta. O menu do botão direito de um personagem ou de uma imagem tem {ui.contextMenus.showUsages}, que também lista onde o Universo os usa.

## O que os jogadores veem

Nada. Quando você [exporta o seu jogo para a web](/novelworks-docs/pt-br/publish/web-export/) ou o publica no [Steam Workshop](/novelworks-docs/pt-br/publish/steam-workshop/), o Universo fica de fora. Os seus segredos continuam secretos.

Ele fica no arquivo do seu projeto, `project.json`, então qualquer pessoa a quem você der a pasta do projeto pode lê-lo.

## Páginas relacionadas

- [Personagens e expressões](/novelworks-docs/pt-br/writing/characters/)
- [Notas](/novelworks-docs/pt-br/writing/notes/)
- [O mapa da história](/novelworks-docs/pt-br/branching/story-map/)
- [Variáveis](/novelworks-docs/pt-br/branching/variables/)
