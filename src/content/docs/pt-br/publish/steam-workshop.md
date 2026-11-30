---
title: "Publicar no Steam Workshop"
description: "Compartilhe sua história no Steam Workshop pelo menu Publicar, atualize-a depois, e veja o que acontece na demo e na versão do itch.io."
---

Na **versão Steam** do NovelWorks, você pode publicar a sua história no Steam Workshop. Outras pessoas que usam o NovelWorks no Steam a adicionam então à Biblioteca delas e a leem no NovelWorks. Para publicar, o Steam precisa estar aberto.

Os jogadores recebem uma versão só para ler. A janela de publicação diz assim: “{tx.workshop.publish.receiveText}”

## O menu Publicar

Na barra superior, ao lado de **{ui.topBar.play}**, clique em **{ui.workshop.menu.button}**. Um pequeno menu abre:

- **{ui.workshop.menu.publish}** abre a janela de publicação. Depois que a sua história está no Workshop, este item passa a dizer **{ui.workshop.menu.update}**.
- **{ui.topBar.exportZip}** cria a versão web do seu jogo. Veja [Exportação para web](/novelworks-docs/pt-br/publish/web-export/).

![O menu Publicar aberto embaixo do botão Publicar da barra superior. Esta história já foi publicada, então o primeiro item oferece atualizá-la.](/novelworks-docs/screenshots/publish-menu.png)

O item do Workshop só existe na versão Steam. O que a demo e a versão do itch.io mostram no lugar dele está explicado no fim desta página.

## Publicar a sua história

Escolha **{ui.workshop.menu.publish}**. A janela **{ui.workshop.publish.title}** abre.

![A janela de publicação: a capa à esquerda; o título, a descrição, os gêneros, a pergunta sobre conteúdo sensível e quem pode ver à direita.](/novelworks-docs/screenshots/workshop-publish-window.png)

1. **Escolha a capa.** Em **{ui.workshop.publish.cover}**, escolha uma de duas opções:
   - **{ui.workshop.publish.coverPicture}**: clique na capa para escolher um dos seus cenários ou CGs, ou **{ui.workshop.publish.noCover}**. O NovelWorks começa com o seu primeiro cenário ou CG.
   - **{ui.workshop.publish.coverTitleScreen}**: o NovelWorks abre o seu jogo em segundo plano, sem som, e tira uma foto da tela de título. Ele pula sozinho a tela “Made with NovelWorks”, as suas imagens de introdução e o aviso de conteúdo. Se o seu projeto não tem nenhum cenário nem CG, esta opção vem selecionada no início.

   A capa é feita com no máximo 1280 pixels de largura.
2. Confira o **{ui.workshop.publish.titleLabel}**. Ele começa com o título do seu jogo. Pode ter até 128 caracteres.
3. Escreva a **{ui.workshop.publish.description}**, com até 8000 caracteres. Ela aparece no Steam.
4. Clique nas etiquetas de **{ui.workshop.publish.genre}** que combinam com a sua história, quantas quiser: {ui.workshop.genre.Romance}, {ui.workshop.genre.Mystery}, {ui.workshop.genre.Comedy}, {ui.workshop.genre.Drama}, {ui.workshop.genre.Fantasy}, {ui.workshop.genre.Horror}, {ui.workshop.genre.SliceOfLife} ou {ui.workshop.genre.SciFi}. Clique de novo em uma etiqueta para tirá-la.
5. **Responda à pergunta sobre conteúdo sensível.** Esta resposta é **obrigatória**. Escolha **{ui.workshop.publish.sensitiveNo}**, ou **{ui.workshop.publish.sensitiveYes}** e marque pelo menos um tema: {ui.contentWarning.topic.violence}, {ui.contentWarning.topic.blood}, {ui.contentWarning.topic.death}, {ui.contentWarning.topic.suicide}, {ui.contentWarning.topic.selfHarm}, {ui.contentWarning.topic.abuse}, {ui.contentWarning.topic.horror}, {ui.contentWarning.topic.sexualContent}, {ui.contentWarning.topic.drugs}, {ui.contentWarning.topic.strongLanguage}, {ui.contentWarning.topic.flashingLights}. Com um sim, os leitores veem esses temas em um aviso antes de a história abrir na Biblioteca deles.
6. Escolha **{ui.workshop.visibility}**: **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** ou **{ui.workshop.visibility.private}**. Uma história nova começa em **{ui.workshop.visibility.public}**.
7. Clique em **{ui.workshop.publish.publish}**.

O botão fica cinza até o formulário estar completo. Uma linha embaixo do formulário diz o que falta, por exemplo “{tx.workshop.publish.needSensitive}”

No pé da janela, o NovelWorks lembra: “{tx.workshop.publish.agreement}”

### Durante o envio

O NovelWorks prepara o seu jogo (“{tx.workshop.progress.preparing}”), envia para o Steam com uma barra de progresso e depois diz “{tx.workshop.progress.committing}” Mantenha o NovelWorks aberto até terminar. Só uma coisa é enviada por vez.

O que é enviado é o seu jogo preparado do mesmo jeito que em uma [exportação para web](/novelworks-docs/pt-br/publish/web-export/): só as imagens, os vídeos e os sons que o jogo usa, e nenhum dos seus dados privados de escrita.

### Quando termina

A janela diz “{tx.workshop.result.storyPublished}” Ela também avisa que a história já está em **{ui.myPublications.tab}**, e que o Steam pode levar alguns minutos para mostrá-la aos outros em **{ui.discover.tab}**.

- **{ui.workshop.result.viewOnSteam}** abre a página da história no Steam.
- **{ui.workshop.result.done}** fecha a janela.

Se não foi possível fazer a capa, a história é publicada mesmo assim, sem capa, e a janela avisa. Você pode escolher outra capa depois e atualizar.

### O contrato do Steam Workshop

O Steam pede a todo criador que aceite o contrato do Steam Workshop. Se você ainda não o aceitou, a janela diz: “{tx.workshop.result.agreement}” Até lá, o Steam mantém a sua história oculta.

## Atualizar a sua história

Quando você mudar a sua história, escolha **{ui.workshop.menu.update}** no menu Publicar. A janela agora se chama **{ui.workshop.publish.updateTitle}** e começa com o que você publicou da última vez: título, descrição, gêneros, resposta sobre conteúdo sensível e quem pode ver. Nada é apagado. A capa não é lembrada: confira-a antes de clicar em **{ui.workshop.publish.update}**, senão o seu primeiro cenário substitui a capa que você tinha escolhido.

- Escreva **{ui.workshop.publish.changeNote}**, se quiser (por exemplo “{tx.workshop.publish.changeNotePlaceholder}”).
- Clique em **{ui.workshop.publish.update}**. Os inscritos recebem a nova versão automaticamente.

É bom saber:

- O NovelWorks lembra, **neste computador**, como qual item do Workshop um projeto foi publicado. Em outro computador, o menu volta a mostrar **{ui.workshop.menu.publish}**, e publicar cria uma nova história. Para atualizar a mesma história de outro computador, use **{ui.myPublications.tab}** → **{ui.myPublications.edit}** e marque **{ui.myPublications.edit.sendGame}**.
- Só a conta Steam que publicou a história pode atualizá-la. Conectado com outra conta, o NovelWorks publica uma nova história no lugar.
- Se o NovelWorks não sabe quem podia ver a história da última vez, você precisa escolher de novo: “{tx.workshop.publish.needVisibility}” Ela nunca fica pública sozinha.
- Uma história definida como **não listada** no próprio site do Steam aparece como **{ui.workshop.visibility.private}** no NovelWorks. Se você mantiver **{ui.workshop.visibility.private}**, ela continua não listada quando você envia uma nova versão ou muda os detalhes dela.

### Publicar como uma nova história

A janela de atualização tem uma caixa **{ui.workshop.publish.asNew}**. Marque-a se a história foi excluída do Steam, ou se este projeto é uma cópia de outro. Uma nova história é criada, e a história que já está no Workshop não muda.

Se uma atualização falhar porque o Steam não conseguiu recebê-la, a janela oferece o mesmo botão.

Você também pode mudar os detalhes de uma história (título, descrição, capa, gêneros, quem pode ver) sem enviar o jogo de novo, em **{ui.myPublications.tab}**. Veja [Biblioteca, Descobrir e Minhas publicações](/novelworks-docs/pt-br/publish/workshop-library/).

## Publicar pela tela de projetos

Você não precisa abrir um projeto para publicá-lo.

- Na tela de projetos, clique em **…** na linha de um projeto (ou clique nela com o botão direito) e escolha **{ui.workshop.menu.publish}**.
- Ou, na **{ui.library.title}**, clique em **{ui.myPublications.publish}** em **{ui.myPublications.tab}** (ou em **{ui.discover.publish}** em **{ui.discover.tab}** enquanto nenhuma história foi publicada ainda) e escolha o projeto.

A mesma janela de publicação abre. O NovelWorks publica a versão **salva** do projeto, lida da pasta dele. O projeto não é aberto nem alterado. Nesse caso, você não pode importar uma imagem nova para a capa: escolha uma que já está no projeto, ou a captura da tela de título.

Se o projeto estiver aberto em uma janela com alterações não salvas, o NovelWorks recusa: “{tx.workshop.error.unsaved}”

## Se não for enviado

| Mensagem | O que fazer |
|---|---|
| Faltam imagens ou vídeos da sua história na pasta assets do projeto: … | A mensagem cita os arquivos que faltam. Importe-os de novo e publique. Nada foi enviado para o Steam. |
| {tx.workshop.error.steamClosed} | Abra o Steam e tente de novo. Quando a janela abre com o Steam fechado, ela tem um botão **{ui.workshop.retry}**. |
| {tx.workshop.error.steam} | Verifique a sua conexão. Para uma atualização, você também pode tentar **{ui.workshop.publish.asNew}**. |
| {tx.workshop.error.export} | Salve o projeto e tente de novo. |
| {tx.workshop.error.notOwner} | Entre no Steam com a conta que a publicou. |
| {tx.workshop.error.busy} | Espere o envio atual terminar. |
| {tx.workshop.error.unsaved} | Salve o projeto, ou publique de dentro dele. |

Uma história nunca é enviada com arquivos faltando: os jogadores receberiam cenários ou vídeos vazios.

## Na demo e na versão do itch.io

- **Demo do Steam**: o menu Publicar mostra **{ui.workshop.menu.publish}**, mas ele abre uma janela chamada **{ui.workshop.demo.title}**, com **{ui.demoLimit.continue}** e **{ui.demoLimit.wishlist}**. Os seus projetos abrem sem mudanças na versão completa.
- **Versão do itch.io e demo do itch.io**: o menu Publicar só tem **{ui.topBar.exportZip}**. Para compartilhar o seu jogo, veja [Exportação para web](/novelworks-docs/pt-br/publish/web-export/) e [Publicar no itch.io](/novelworks-docs/pt-br/publish/itch-io/).

## Modelos no Workshop

Você também pode compartilhar os seus modelos de Interface do jogo no Workshop. Veja [Modelos](/novelworks-docs/pt-br/game-ui/templates/).

## Páginas relacionadas

- [Biblioteca, Descobrir e Minhas publicações](/novelworks-docs/pt-br/publish/workshop-library/)
- [Aviso de conteúdo](/novelworks-docs/pt-br/game-ui/content-warning/)
- [Exportação para web](/novelworks-docs/pt-br/publish/web-export/)
- [A demo gratuita](/novelworks-docs/pt-br/getting-started/demo-edition/)
