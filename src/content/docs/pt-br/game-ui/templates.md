---
title: "Modelos: um visual completo com um clique"
description: Dê ao seu jogo um visual completo com um clique, e guarde o seu próprio visual como modelo para todos os seus projetos.
---

Um modelo é um visual completo para o seu jogo: fontes, cores, a caixa de diálogo, a tela de título, os menus e as imagens deles. Você o aplica com um clique, e pode guardar o seu próprio visual como modelo para usá-lo de novo nos seus outros projetos.

Um modelo só muda a aparência. A sua história, os seus personagens e os seus cenários continuam como estão.

## Abrir a janela Modelos

No modo **{ui.topBar.gameUI}**, clique em **{ui.uiTemplates.open}** no alto da lista de telas, à esquerda.

![A janela Modelos: os cartões dos modelos à esquerda e, à direita, a prévia do seu jogo com o modelo escolhido.](/novelworks-docs/screenshots/templates-window.png)

A janela tem três abas:

- **{ui.uiTemplates.tabBuiltin}**: os visuais que vêm com o NovelWorks: **{ui.uiTemplates.look.classic}**, **{ui.uiTemplates.look.darkNight}**, **{ui.uiTemplates.look.soft}** e **{ui.uiTemplates.look.minimal}**.
- **{ui.uiTemplates.tabMineLoading}**: os modelos que você salvou. O número de modelos aparece ao lado do nome.
- **{ui.uiTemplates.tabWorkshopSteam}**: modelos do Steam Workshop, só na versão Steam (veja abaixo).

Cada cartão mostra uma pequena imagem do visual: a cor de fundo, os botões e a caixa de diálogo. Quando um modelo tem as suas próprias imagens de botão e de moldura, o cartão mostra essas imagens de verdade.

## Experimentar e aplicar um modelo

1. Clique em um cartão. A prévia à direita, **{ui.uiTemplates.previewLabel}**, mostra o seu jogo com esse visual: o menu de pausa sobre uma fala. Nada muda no seu projeto ainda.
2. Clique em outros cartões para comparar. Até você escolher um, o pé da janela diz “{tx.uiTemplates.pickOne}”
3. Clique em **{ui.uiTemplates.apply}**. A janela fecha e o seu jogo ganha o novo visual.

**{ui.uiTemplates.cancel}** fecha a janela sem mudar nada.

Para voltar atrás, clique em **{ui.topBar.undo}** ou aperte **Cmd+Z** / **Ctrl+Z**: o modelo inteiro é um só passo, então um único desfazer traz de volta o visual anterior.

## O que um modelo muda

- **Um visual do NovelWorks** muda a fonte, as cores, o estilo dos botões, a posição, o tamanho e a cor da caixa de diálogo, e a cor de fundo da tela de título. Ele não tem imagens, e nunca tira as suas: o seu visual com imagens e as imagens das suas telas continuam.
- **Um dos seus próprios modelos** muda cada parte que ele guarda (veja abaixo). As imagens dele são copiadas para os recursos do seu projeto. Uma imagem que o seu projeto já tem (o mesmo arquivo) não é copiada uma segunda vez.

Depois de aplicar um modelo, você ainda pode mudar qualquer configuração à mão, tela por tela.

## Salvar meu visual como modelo

Quando você gostar do visual do seu jogo, guarde-o para os seus outros jogos:

1. No modo **{ui.topBar.gameUI}**, clique em **{ui.uiTemplates.new}** embaixo do botão **{ui.uiTemplates.open}**. Você também pode clicar em **{ui.uiTemplates.saveCurrent}** no fim da aba **{ui.uiTemplates.tabMineLoading}** da janela Modelos.
2. A janela **{ui.uiTemplates.saveTitle}** abre. Em **{ui.uiTemplates.name}**, digite um nome (no máximo 60 caracteres). O NovelWorks sugere um a partir do título do seu jogo.
3. Em **{ui.uiTemplates.keeps}**, desmarque o que você não quer guardar:
   - **{ui.uiTemplates.part.fontsColors}**: a fonte, a cor do texto, a cor principal e o estilo dos botões;
   - **{ui.uiTemplates.part.skin}**: veja [Visual com imagens](/novelworks-docs/pt-br/game-ui/picture-skin/);
   - **{ui.uiTemplates.part.dialogue}**: a posição, o tamanho, o fundo e as configurações do nome e do avatar;
   - **{ui.uiTemplates.part.title}**: o fundo e o estilo dos botões;
   - **{ui.uiTemplates.part.menus}**: as cores e os estilos de botão das outras telas, do menu rápido e dos avisos.
4. Clique em **{ui.uiTemplates.save}**.

![A janela Salvar meu visual como modelo: o nome e as cinco partes que o modelo pode guardar.](/novelworks-docs/screenshots/templates-save-my-look.png)

As imagens que o modelo usa são copiadas para ele. O seu modelo fica então em **{ui.uiTemplates.tabMineLoading}**, em todos os seus projetos.

Um modelo nunca guarda a sua história: nem logo, nem música de título, nem linhas de créditos, nem nomes de botões.

Você também pode criar um modelo pela tela de projetos, sem abrir o projeto: clique em **{ui.uiTemplates.new}** lá e escolha o projeto cujo visual você quer guardar. Veja [A tela de projetos e os novos projetos](/novelworks-docs/pt-br/getting-started/projects-screen/).

## Excluir um modelo

Em **{ui.uiTemplates.tabMineLoading}**, clique no pequeno X de um cartão (**{ui.uiTemplates.delete}**). O NovelWorks pergunta antes: “{tx.uiTemplates.deleteMessage}”

Não é possível renomear um modelo. Para mudar o nome, salve o seu visual de novo com outro nome e depois exclua o antigo.

## Começar um novo projeto com um visual

Quando você cria um projeto, pode escolher um visual do NovelWorks ou um dos seus modelos, para o projeto já começar com ele. Veja [A tela de projetos e os novos projetos](/novelworks-docs/pt-br/getting-started/projects-screen/).

## Modelos do Workshop

O Workshop só existe na versão Steam do NovelWorks. Na versão do itch.io e na demo, a aba **{ui.uiTemplates.tabWorkshopSteam}** fica em cinza.

Na versão Steam, a aba **{ui.uiTemplates.tabWorkshopSteam}** mostra:

- **{ui.uiTemplates.newOnWorkshop}**: até três dos modelos mais novos do Workshop que você ainda não adicionou. Clique em **{ui.discover.add}** em um deles. O Steam o baixa, e ele aparece na lista abaixo. Clique na imagem dele para abrir a página dele no Steam.
- **{ui.uiTemplates.addedOnWorkshop}**: os modelos que você adicionou (em que se inscreveu). Você os experimenta e aplica como os seus próprios modelos.
- **{ui.uiTemplates.findTemplates}** abre o Workshop no Steam, para procurar mais.

Se o Steam não estiver aberto, a aba avisa. Abra o Steam e clique em **{ui.workshop.retry}**.

### Compartilhar o seu modelo

Na versão Steam, cada cartão de **{ui.uiTemplates.tabMineLoading}** tem um botão de compartilhar (**{ui.uiTemplates.share}**). Ele compartilha só o visual do seu jogo, nunca a sua história nem os seus personagens.

1. Clique no botão de compartilhar do cartão.
2. Confira o **{ui.uiTemplates.shareName}** e escreva uma **{ui.workshop.publish.description}**, se quiser.
3. Escolha **{ui.uiTemplates.shareVisibility}**: **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** ou **{ui.workshop.visibility.private}**.
4. Clique em **{ui.uiTemplates.shareButton}**. Ao compartilhar, você aceita o contrato do Steam Workshop.

Veja [Publicar no Steam Workshop](/novelworks-docs/pt-br/publish/steam-workshop/) para saber como o Workshop funciona.

## Casos especiais e limites

- Um modelo feito com uma versão mais nova do NovelWorks mostra “{tx.uiTemplates.tooNew}” e não pode ser aplicado.
- Uma imagem que falta em um modelo fica de fora: o modelo é aplicado sem ela.
- A prévia mostra até 50 imagens de um modelo, 20 MB no total, e nenhuma imagem maior que 8 MB. Uma imagem que falta na prévia ainda assim é aplicada.

## Mensagens

- “{tx.uiTemplates.couldNotApply}”: o arquivo do modelo está danificado. O seu projeto não muda.
- “{tx.uiTemplates.listError}”: o NovelWorks não conseguiu ler a pasta dos seus modelos.
- “{tx.uiTemplates.workshopNeedsSteam}”: aparece quando você aponta para a aba Workshop em cinza nas versões do itch.io (versão completa e demo).
- “{tx.uiTemplates.workshopNeedsFull}”: aparece quando você aponta para a aba Workshop em cinza na demo do Steam.

## Páginas relacionadas

- [Visual com imagens](/novelworks-docs/pt-br/game-ui/picture-skin/)
- [Visão geral da interface do jogo](/novelworks-docs/pt-br/game-ui/game-ui-editor/)
- [Biblioteca, Descobrir e Minhas publicações](/novelworks-docs/pt-br/publish/workshop-library/)
