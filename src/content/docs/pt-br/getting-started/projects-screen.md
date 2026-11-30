---
title: A tela de projetos e os novos projetos
description: Abrir, encontrar e criar projetos, e o que uma pasta de projeto contém.
---

A **tela de projetos** é a primeira coisa que você vê quando o NovelWorks inicia, e o lugar para onde você volta com a seta de voltar da barra superior.

## A lista de projetos

A lista mostra seus **projetos recentes**, do mais novo para o mais antigo, até 30. Cada linha mostra:

- uma imagem: a última tela de jogo salva, ou o primeiro cenário, ou o logo do NovelWorks para um projeto que ainda não tem imagens;
- o nome do projeto e a pasta onde ele está;
- quando você o abriu pela última vez.

Clique em uma linha para abrir o projeto.

Acima da lista:

- **{ui.projectHub.open}** abre uma pasta de projeto do seu computador. O atalho é **Cmd+O** no Mac e **Ctrl+O** no Windows.
- **{ui.projectHub.newProject}** começa um novo projeto (**Cmd+N** / **Ctrl+N**).
- **{ui.uiTemplates.new}** guarda o visual de um dos seus projetos como modelo, para todos os seus projetos. Ele aparece assim que você tem pelo menos um projeto. Você escolhe o projeto; ele não é aberto nem alterado. Veja [Modelos](/novelworks-docs/pt-br/game-ui/templates/).
- A caixa de busca (**{ui.projectHub.searchProjects}**) filtra por nome ou pasta. **Esc** limpa a busca e a seta para baixo pula para o primeiro resultado.

O botão **…** de uma linha (ou um clique com o botão direito nela) abre um menu:

- **{ui.projectHub.open_ed077f}**;
- **{ui.projectHub.showInFinder}** no Mac, **{ui.projectHub.showInExplorer}** no Windows;
- nas versões Steam, **{ui.workshop.menu.publish}**: abre a janela de publicação para a versão salva do projeto, sem abrir o projeto. Nada é enviado antes de você preencher a janela e confirmar. Na demo do Steam, ela avisa que publicar é na versão completa. O item fica cinza quando a pasta do projeto não é encontrada. Veja [Publicar no Steam Workshop](/novelworks-docs/pt-br/publish/steam-workshop/);
- **{ui.projectHub.removeFromList}**: remove o projeto só desta lista.

Se você moveu ou apagou a pasta de um projeto, a linha dele fica cinza e diz **{ui.projectHub.folderNotFound}**. Clique em **{ui.projectHub.locate}** e escolha o novo lugar da pasta.

O lado esquerdo da tela também tem **{ui.projectHub.reportABug}**, o número da versão e, na versão completa do itch.io antes da ativação, **{ui.projectHub.activateNovelWorks}**.

## A Biblioteca (versão Steam)

Na versão Steam, a coluna da esquerda tem uma segunda seção abaixo de **{ui.projectHub.projects}**: a **{ui.library.title}**. Um número ao lado dela conta os novos itens do Workshop publicados desde a última vez que você olhou. A Biblioteca tem três abas:

- **{ui.discover.tab}**: as histórias e os modelos mais novos do Steam Workshop, para adicionar com um clique;
- **{ui.library.mineTab}**: as histórias que você adicionou, que você lê em uma janela própria, só para leitura, e os modelos que você adicionou;
- **{ui.myPublications.tab}**: tudo o que você publicou, com um botão **{ui.myPublications.edit}** para cada item.

Veja [Biblioteca, Descobrir e Minhas publicações](/novelworks-docs/pt-br/publish/workshop-library/). Na demo do Steam, a Biblioteca só avisa que está na versão completa. A versão do itch.io não tem Biblioteca.

## Criar um novo projeto

Clique em **{ui.projectHub.newProject}**.

![A janela Novo projeto: os visuais para escolher à esquerda, com os seus próprios modelos embaixo, os recursos, e o nome e o local do projeto à direita.](/novelworks-docs/screenshots/new-project-look.png)

1. Digite o **{ui.newProjectScreen.projectName}**. O NovelWorks remove os caracteres que um nome de pasta não pode ter (`/ \ : * ? " < > |`) e avisa se o nome está vazio ou já existe.
2. Confira o **{ui.newProjectScreen.location}**. Ele começa no último lugar que você usou, ou em Documentos → NovelWorks. Clique em **{ui.newProjectScreen.browse}** para escolher outro lugar. A linha **{ui.newProjectScreen.willBeCreatedIn}** mostra a pasta final.
3. Escolha um **{ui.newProjectScreen.look}**: o estilo dos menus e da caixa de diálogo. Escolha um dos visuais do NovelWorks ({ui.uiTemplates.look.classic}, {ui.uiTemplates.look.darkNight}, {ui.uiTemplates.look.soft} ou {ui.uiTemplates.look.minimal}) ou, em **{ui.uiTemplates.tabMineLoading}**, um dos modelos que você salvou. **{ui.uiTemplates.look.classic}** vem selecionado no início. Com um dos seus modelos, as imagens dele são copiadas para a pasta `assets` do novo projeto. Você pode mudar o visual depois na Interface do jogo. Veja [Modelos](/novelworks-docs/pt-br/game-ui/templates/). Se um modelo salvo não puder ser lido, o NovelWorks diz “{tx.native.ipc.lookNotUsable}” e não cria nada.
4. Se quiser, marque os **{ui.newProjectScreen.features}** de que o seu jogo precisa: **{ui.shared.features.inventory}** e **{ui.shared.features.map}**. Todos começam desligados, e você pode ligá-los ou desligá-los depois sem perder nada.
5. Clique em **{ui.newProjectScreen.createProject}** (ou aperte **Enter**). **Esc** cancela.

O NovelWorks cria a pasta, com um arquivo `project.json` e uma pasta `assets` (vazia, a menos que o visual escolhido traga imagens), e abre o projeto com uma cena, “{tx.shared.project.firstScene}”, que tem uma linha de diálogo vazia. Uma pasta `backups` aparece na primeira vez que um backup é feito.

## O que há em uma pasta de projeto

- `project.json`: toda a sua história, em um só arquivo.
- `assets`: as imagens, os vídeos e os sons que você importou.
- `backups`: versões anteriores do `project.json` (veja [Salvar, backups e desfazer](/novelworks-docs/pt-br/getting-started/saving-and-undo/)).

Para copiar um projeto para outro computador, copie a pasta inteira. Depois você pode abri-lo com **{ui.projectHub.open}**.

## Projetos mais antigos e mais novos

- Um projeto feito com uma versão **mais antiga** do NovelWorks abre normalmente. Antes de atualizá-lo, o NovelWorks salva uma cópia exata do original em `backups` e mostra uma barra com **{ui.store.showCopy}**. Nada muda no disco até você salvar.
- Um projeto salvo por uma versão **mais nova** do NovelWorks não pode ser aberto. Atualize o NovelWorks primeiro.
