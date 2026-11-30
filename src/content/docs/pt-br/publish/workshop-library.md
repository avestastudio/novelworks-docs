---
title: "Biblioteca, Descobrir e Minhas publicações"
description: "Encontre e leia histórias do Steam Workshop, adicione modelos e gerencie o que você publicou, pela Biblioteca da tela de projetos."
---

A **{ui.library.title}** é uma seção da tela de projetos, na **versão Steam** do NovelWorks. Ela tem três abas:

- **{ui.discover.tab}**: as histórias e os modelos mais novos publicados no Steam Workshop, para adicionar com um clique;
- **{ui.library.mineTab}**: as histórias e os modelos que você adicionou, para ler ou usar;
- **{ui.myPublications.tab}**: tudo o que você publicou, até os itens privados.

Clique em **{ui.library.title}** na coluna da esquerda da tela de projetos. Um número ao lado conta os novos itens do Workshop publicados desde a última vez que você olhou **{ui.discover.tab}**.

A Biblioteca precisa do Steam aberto. Se ele estiver fechado, a Biblioteca diz “{tx.workshop.status.steamClosed}” com **{ui.workshop.retry}**.

## Descobrir

**{ui.discover.tab}** abre primeiro. Ela mostra, do Workshop:

- **{ui.discover.newStories}**: as últimas histórias publicadas;
- **{ui.discover.newTemplates}**: visuais prontos para o seu jogo;
- **{ui.discover.topRated}**: as histórias com mais votos no Steam, a partir de 8 histórias.

![A aba Descobrir: etiquetas de gênero no alto, depois fileiras de cartões de histórias e de modelos. Aqui, as histórias já estão na biblioteca (Ler) e o modelo já foi adicionado.](/novelworks-docs/screenshots/library-discover.png)

As etiquetas de gênero no alto (**{ui.discover.allGenres}**, depois uma etiqueta por gênero) mostram só as histórias daquele gênero.

Cada cartão mostra a capa, o título, o autor, o gênero e quando foi publicado. Etiquetas na capa:

- **{ui.discover.new}**: publicado há menos de 14 dias;
- **{ui.library.sensitivePill}**: o criador disse que a história tem conteúdo sensível;
- nos seus próprios itens que não são públicos, **{ui.discover.ownPrivate}** ou **{ui.discover.ownFriends}**.

Os seus próprios itens novos (dos últimos 14 dias, seja quem for que possa vê-los) vêm primeiro, porque o Steam pode levar alguns minutos para listar um item novo para todo mundo.

**{ui.library.refresh}** olha o Workshop de novo.

### Ver tudo

**{ui.discover.seeAll}** mostra todas as histórias (ou todos os modelos), página por página. Ordene por **{ui.discover.sort.newest}**, **{ui.discover.sort.topRated}** ou **{ui.discover.sort.mostPlayed}**. **{ui.discover.previous}** e **{ui.discover.next}** passam de uma página para outra. O botão **{ui.discover.tab}** no alto volta.

### A página de uma história

Clique em um cartão para abrir a página dele. Ela mostra a descrição, os gêneros, quem criou, quando foi publicado, quantas pessoas adicionaram e se tem conteúdo sensível.

- **{ui.discover.steamPage}** abre o item no Steam.
- **{ui.discover.theirCreations}** lista as outras histórias e os outros modelos do mesmo criador.

### Adicionar

Clique em **{ui.discover.add}** em um cartão ou na página de uma história. O NovelWorks se inscreve no item no Steam, e o Steam o baixa. O botão passa a dizer **{ui.discover.added}**. Depois que uma história é baixada, o botão vira **{ui.library.read}**.

Um modelo adicionado vai para a janela Modelos da Interface do jogo, na aba Workshop. Veja [Modelos](/novelworks-docs/pt-br/game-ui/templates/).

Se nada foi publicado ainda, **{ui.discover.tab}** avisa e oferece **{ui.discover.publish}**.

## Minha biblioteca

**{ui.library.mineTab}** lista as histórias e os modelos que você adicionou, com duas abas: histórias e modelos, cada uma com a sua contagem. A caixa de busca encontra um item pelo título, pelo autor ou pelo gênero.

![A aba Minha biblioteca: as histórias que você adicionou, cada uma com a capa, os gêneros, um botão Ler e um menu ….](/novelworks-docs/screenshots/library-my-library.png)

Cada cartão mostra:

- a capa, o título e os gêneros;
- **{ui.library.sensitivePill}** quando a história tem conteúdo sensível;
- enquanto o Steam a baixa, uma barra de progresso. “{tx.library.notInstalled}” quando o download ainda não começou. A lista olha de novo sozinha a cada poucos segundos enquanto algo está sendo baixado.

**{ui.library.findStories}** (ou **{ui.library.findTemplates}**) abre o Workshop no Steam. Quando a sua biblioteca ainda está vazia, **{ui.library.findStories}** leva você para **{ui.discover.tab}**. **{ui.library.refresh}** olha a lista de novo.

### Ler uma história

Clique em **{ui.library.read}**. A história abre em uma janela própria, como um jogo. Ela é **só para leitura**: não há ferramentas de edição, e nada dos seus projetos pode ser alcançado a partir dela.

- Se o criador disse que a história tem conteúdo sensível, um aviso lista os temas antes. Clique em **{ui.library.sensitive.read}** para abri-la, ou em **{ui.library.cancel}**.
- Cada história guarda os próprios salvamentos e as próprias falas lidas neste computador, separados das outras histórias e dos seus projetos.
- Enquanto uma janela de história está na frente, os comandos de menu vão para a janela do editor.

### O menu … de um cartão

- **{ui.library.menu.steamPage}**.
- **{ui.library.menu.reset}** (só histórias): apaga os seus salvamentos e as falas que você leu nesta história, neste computador.
- **{ui.library.menu.report}**: o Steam cuida das denúncias. O NovelWorks abre a página do item no Steam, onde você usa o botão de denúncia de lá.
- **{ui.library.menu.unsubscribe}**: o item sai da sua Biblioteca. Você pode se inscrever de novo no Steam.

### Modelos

Na aba de modelos, **{ui.library.useTemplate}** diz onde encontrar o modelo: na Interface do jogo, em qualquer projeto aberto, na janela Modelos, aba Workshop. **{ui.uiTemplates.new}** guarda o visual de um dos seus projetos como modelo. Veja [Modelos](/novelworks-docs/pt-br/game-ui/templates/).

## Minhas publicações

**{ui.myPublications.tab}** lista todas as histórias e todos os modelos que você publicou com a conta Steam conectada agora, seja quem for que possa vê-los, dos mais novos para os mais antigos. As etiquetas **{ui.myPublications.filter.all}**, **{ui.myPublications.filter.stories}** e **{ui.myPublications.filter.templates}** filtram a lista.

![A aba Minhas publicações: uma linha por item publicado, com a visibilidade, os números e um botão Editar.](/novelworks-docs/screenshots/library-my-publications.png)

Cada linha mostra a capa, o título, se é uma história ou um modelo, quem pode ver (**{ui.myPublications.pill.public}**, **{ui.myPublications.pill.friends}** ou **{ui.myPublications.pill.private}**), quantas pessoas adicionaram, os votos positivos e quando foi atualizado pela última vez.

**{ui.myPublications.publish}** no alto publica uma nova história: o NovelWorks pergunta antes qual projeto. Veja [Publicar no Steam Workshop](/novelworks-docs/pt-br/publish/steam-workshop/).

### O menu … de uma linha

- **{ui.myPublications.menu.steamPage}**.
- **{ui.myPublications.menu.copyLink}**: copia o endereço do item no Steam.
- **{ui.myPublications.menu.openProject}**: abre o projeto de onde ele foi publicado, quando esse projeto está nos seus projetos recentes neste computador.
- **{ui.myPublications.menu.delete}**: o Steam não deixa o NovelWorks excluir um item. A página dele no Steam abre, com o botão de excluir embaixo, à direita.

### Editar

Clique em **{ui.myPublications.edit}** em uma linha. A página dele abre, e você pode mudar:

- o **{ui.workshop.publish.titleLabel}** e a **{ui.workshop.publish.description}**;
- a capa: **{ui.myPublications.edit.changeCover}** escolhe um dos cenários ou CGs do projeto, e **{ui.myPublications.edit.titleScreenCover}** tira uma foto da tela de título. Para isso, o projeto precisa estar neste computador: “{tx.myPublications.edit.coverNeedsProject}”
- as etiquetas de **{ui.workshop.publish.genre}**;
- a resposta sobre conteúdo sensível;
- **{ui.workshop.visibility}**.

Para um modelo, os gêneros e a pergunta sobre conteúdo sensível não aparecem, e a capa continua sendo a imagem do próprio modelo.

Clique em **{ui.myPublications.edit.save}**. Sem a caixa abaixo, só o texto, a imagem e as configurações mudam, na hora: “{tx.myPublications.edit.saved}”

### Enviar também a nova versão do jogo

Marque **{ui.myPublications.edit.sendGame}** para enviar o jogo de novo ao mesmo tempo, como uma atualização.

- O NovelWorks usa o projeto de onde a história foi publicada. Se ele não souber qual é, escolha um em **{ui.myPublications.edit.pickProject}** entre os seus projetos recentes.
- Você pode escrever o que mudou.
- Uma nova resposta sobre conteúdo sensível precisa desta caixa, porque os jogadores veem o aviso de dentro do jogo: “{tx.myPublications.edit.sensitiveNeedsGame}”

Para um modelo, a caixa diz **{ui.myPublications.edit.sendTemplate}**. Para isso, o modelo precisa ainda estar em Meus modelos neste computador.

Quando termina: “{tx.myPublications.edit.savedWithGame}”

Só a conta Steam que publicou um item pode mudá-lo. Uma história definida como não listada no site do Steam aparece como **{ui.myPublications.pill.private}**, e continua não listada se você mantiver essa configuração.

## Na demo e na versão do itch.io

- **Demo do Steam**: a **{ui.library.title}** está na tela de projetos, mas mostra **{ui.library.demo.title}**, com **{ui.demoLimit.wishlist}**. O Steam guarda o Workshop do jogo completo só para o jogo completo, então a demo não consegue lê-lo.
- **Versão do itch.io e demo do itch.io**: não há Biblioteca na tela de projetos.

## Mensagens

| Mensagem | O que fazer |
|---|---|
| {tx.library.openError.notInstalled} | Espere o download terminar. |
| {tx.library.openError.damaged} | Cancele a inscrição e depois se inscreva de novo no Steam. |
| {tx.discover.error.steam} | Verifique a sua conexão com a internet e depois clique em **{ui.workshop.retry}**. |
| Não foi possível cancelar a inscrição em “…”. | Verifique se o Steam está aberto e tente de novo. |
| Não foi possível adicionar “…”. | Verifique se o Steam está aberto e tente de novo. |

## Páginas relacionadas

- [Publicar no Steam Workshop](/novelworks-docs/pt-br/publish/steam-workshop/)
- [A tela de projetos e os novos projetos](/novelworks-docs/pt-br/getting-started/projects-screen/)
- [Modelos](/novelworks-docs/pt-br/game-ui/templates/)
