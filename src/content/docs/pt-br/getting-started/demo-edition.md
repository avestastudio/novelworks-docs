---
title: A demo gratuita
description: O que a demo do NovelWorks pode e não pode fazer, e como ela se relaciona com a versão completa.
---

O **NovelWorks Demo** é a edição gratuita. Você recebe o editor inteiro e o modo Jogar, então pode criar um jogo e testá-lo do começo ao fim.

## O limite: jogos exportados têm no máximo 5 cenas

Na demo você pode exportar seu jogo **se ele tiver 5 cenas ou menos** e ficar dentro dos limites abaixo. As cenas contadas são as listadas na aba **{ui.leftPanel.scenes}**. (A cena oculta do próprio espaço de trabalho do Mapa não conta.)

Se o seu projeto passar disso, **{ui.native.menu.exportForWeb}** (no menu Arquivo), ou **{ui.topBar.exportZip}** (no menu **{ui.workshop.menu.button}** da barra superior), abre uma janela chamada **{ui.demoExportDialog.exportYourGame}**. Ela diz o que passou do limite: o número de cenas e qualquer outra coisa que vá além da demo. Ela oferece dois botões:

- **{ui.demoExportDialog.getTheFullVersion}** abre a página do NovelWorks onde você pode obter a versão completa. Na demo da Steam, este botão é **{ui.demoLimit.wishlist}**.
- **{ui.demoExportDialog.notNow}** fecha a janela.

Cenas, momentos e imagens são ilimitados enquanto você edita e joga. Apague cenas, ou obtenha a versão completa, para exportar um jogo mais longo.

## O que você pode adicionar na demo

A demo abre tudo, mas impede que você adicione mais do que isto:

| O quê | A demo permite |
|---|---|
| Personagens | 3 |
| Roupas por personagem | 2 |
| Efeitos | 10 dos 25: duas entradas, duas saídas, duas reações, dois efeitos de tela e duas transições |
| Partículas | 2 das 5: chuva e neve |
| Planos de câmera por momento | 2 |
| Arquivos de som | 5 |
| Variáveis | 5 |
| Itens | 3 |

Quando você atinge um limite, uma janela avisa, com **{ui.demoLimit.continue}** e um botão para a versão completa. Nada se perde. Um efeito com cadeado ainda pode ser experimentado na janela de efeitos, mas não pode ser adicionado a um momento.

Um projeto que já vai além desses limites (por exemplo, um feito com a versão completa) abre normalmente, e você pode continuar trabalhando nele. Ele não pode ser exportado pela demo até caber nos limites.

## O que um jogo exportado da demo mostra

Um jogo exportado da demo vem marcado:

- a tela de abertura diz **“Criado com NovelWorks Demo”** em vez do slogan de sempre;
- um pequeno logo **NovelWorks Demo** fica em um canto enquanto o jogo roda.

O arquivo do seu projeto nunca muda, e os jogos exportados da versão completa não têm nenhuma das duas marcas.

## O Steam Workshop na demo

O Steam guarda o Workshop de um jogo só para esse jogo, e a demo é um aplicativo separado no Steam. Por isso, o Workshop fica na versão Steam completa:

- Na demo do Steam, **{ui.workshop.menu.publish}** no menu **{ui.workshop.menu.button}** abre uma janela chamada **{ui.workshop.demo.title}**, com **{ui.demoLimit.continue}** e **{ui.demoLimit.wishlist}**.
- A **{ui.library.title}** da tela de projetos mostra **{ui.library.demo.title}**, com **{ui.demoLimit.wishlist}**.
- A demo do itch.io não tem nem o item do Workshop nem a Biblioteca.

Veja [Publicar no Steam Workshop](/novelworks-docs/pt-br/publish/steam-workshop/) e [Biblioteca, Descobrir e Minhas publicações](/novelworks-docs/pt-br/publish/workshop-library/).

## Demo e versão completa juntas

- As duas edições usam o **mesmo formato de projeto**. Um projeto feito na demo abre na versão completa sem nenhuma alteração, e vice-versa.
- A demo se instala ao lado da versão completa, então você pode ter as duas. Ela guarda as próprias configurações e a própria lista de projetos recentes, e nunca mexe na licença da versão completa. A janela dela e a janela Sobre se chamam **NovelWorks Demo**.
- Para remover os limites e as marcas, obtenha a versão completa e veja [Instalar e ativar](/novelworks-docs/pt-br/getting-started/install-and-activate/).
