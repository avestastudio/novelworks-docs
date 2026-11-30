---
title: "Animações: sequências PNG e Live2D"
description: Transforme uma pasta de imagens PNG numeradas do Live2D ou de qualquer programa de animação em uma só imagem animada, ou importe um GIF ou um WebP animado como está.
---

Um personagem animado, um fogo que tremula, uma placa que pisca: se o seu programa de animação consegue salvar a animação como imagens, o NovelWorks consegue tocá-la. O botão de animação da aba **{ui.leftPanel.assets}** transforma uma pasta de imagens PNG numeradas (uma “sequência PNG”) em **uma só imagem animada**. No seu jogo, ela toca em loop, como um GIF, e você a usa como qualquer outra imagem.

- A qualidade continua a mesma: as imagens não são comprimidas de novo.
- A transparência é mantida, então um personagem mantém um fundo transparente em volta dele.
- Você pode usá-la como expressão de um personagem, cenário, CG ou objeto de cena.

O NovelWorks não abre os arquivos de projeto dos programas de animação (um modelo do Live2D, por exemplo). Primeiro você exporta a sua animação desse programa como imagens, e depois traz as imagens para o NovelWorks.

## Exportar uma sequência PNG do seu programa de animação

O Live2D Cubism Editor, o Spine e a maioria dos programas de animação conseguem exportar uma animação como uma série de imagens PNG, uma por quadro. Cada programa faz isso do seu jeito: procure “exportar” e “sequência PNG” (ou “sequência de imagens”) na ajuda dele. O que o NovelWorks precisa:

- **Imagens PNG**, uma por quadro, todas em **uma só pasta**. Não coloque mais nada nessa pasta: todo arquivo PNG dentro dela vira um quadro.
- **Nomes numerados**, como `frame_001.png`, `frame_002.png`… O NovelWorks as toca na ordem dos números, então `frame_2` vem antes de `frame_10`.
- **O mesmo tamanho e o mesmo formato para todas as imagens.** Exporte todas de uma vez, com as mesmas configurações.
- **Um fundo transparente** se a animação fica por cima de outra coisa, como um personagem sobre um cenário.
- Anote a velocidade da sua animação (o número de imagens por segundo). O NovelWorks vai perguntar.

O seu programa também pode exportar um vídeo. Um vídeo também pode ser a expressão de um personagem, como um WebM com fundo transparente: veja [Cinemáticas e personagens em vídeo](/novelworks-docs/pt-br/writing/cinematics-and-video/).

## Importar a animação

1. Abra a aba **{ui.leftPanel.assets}**, à esquerda.
2. Clique no pequeno botão com uma claquete ao lado de **{ui.assetsTab.import}**. A dica dele diz “{tx.assetsTab.importAnimationHelp}”.
3. Escolha o que importar:
   - **No Mac**, escolha a pasta de imagens.
   - **No Windows**, escolha **uma das imagens** da pasta. O NovelWorks pega a pasta inteira quando o nome da imagem termina com um número e outro PNG da pasta tem o mesmo nome com outro número (`Breathing_001.png`, `Breathing_002.png`).
4. Uma janela mostra o nome da pasta, o número de imagens e o tamanho delas, e pergunta em que velocidade a animação deve tocar. Clique na velocidade definida no seu programa de animação: **24**, **30** ou **60** imagens por segundo. 30 é a escolha mais comum. **{ui.animationImport.cancel}** para por aqui.
5. O editor diz “{tx.animationImport.preparing}” enquanto cria a imagem animada. Isso pode levar um tempinho para uma animação longa. Uma animação é criada por vez.
6. A janela de importação de sempre abre, com o tipo definido como **{ui.assetTypes.characterSprite}**. Confira o nome e o tipo (mude para **{ui.assetTypes.background}** ou **{ui.assetTypes.prop}**, se quiser) e confirme. Veja [Recursos](/novelworks-docs/pt-br/writing/assets/).

![A janela que pergunta em que velocidade a animação deve tocar, com as três velocidades.](/novelworks-docs/screenshots/animation-import-speed.png)

A nova imagem recebe o nome da pasta. Ela é um arquivo PNG animado que fica em loop para sempre.

## Usar a animação

A animação agora é uma imagem do seu projeto, como as outras:

- **Como expressão**: adicione-a a um personagem com **{ui.characterInspector.addExpression}**. Veja [Personagens e expressões](/novelworks-docs/pt-br/writing/characters/).
- **Como cenário**: escolha-a no seletor de cenário de um momento. Veja [Encenar uma cena](/novelworks-docs/pt-br/writing/staging/).
- **Como objeto de cena** de um momento de exploração. Veja [Exploração](/novelworks-docs/pt-br/features/exploration/).

## Arquivos GIF, WebP e PNG animados

Você não precisa do botão de animação para arquivos que já são animados. **Arquivos GIF, WebP e PNG animados** são importados como estão, com **{ui.assetsTab.import}** ou soltando-os na janela. Eles se movem no jogo.

Se você escolher um desses arquivos com o botão de animação, o NovelWorks também o importa como está. Um PNG que não faz parte de uma sequência numerada é importado como uma imagem só.

## Limites

- Pelo menos **2 imagens**, e no máximo **1.000**.
- No máximo **50 MB** para todas as imagens juntas, e para a imagem animada.
- Só imagens PNG podem formar uma sequência. Arquivos cujo nome começa com um ponto são ignorados.
- A animação sempre fica em loop. Ela não tem som.

## Mensagens

| Mensagem | O que fazer |
|---|---|
| “{tx.animationImport.tooFewFrames}” | Escolha uma pasta que tenha pelo menos 2 imagens PNG com nomes numerados. |
| “{tx.animationImport.differentFrames}” | Exporte todas as imagens de novo de uma só vez, com o mesmo tamanho e as mesmas configurações. |
| Uma mensagem dizendo que uma imagem “não pode ser lida como imagem PNG”, com o nome dela. | Esse arquivo está danificado, ou não é um PNG de verdade, ou já é um PNG animado. Exporte-o de novo, ou tire-o da pasta. |
| “{tx.animationImport.unreadableAny}” | O mesmo que acima, para uma imagem que o NovelWorks não conseguiu nomear. |
| “{tx.animationImport.tooBig}” | Exporte a animação menor (menos pixels) ou mais curta (menos imagens). |

## Veja também

- [Recursos](/novelworks-docs/pt-br/writing/assets/)
- [Cinemáticas e personagens em vídeo](/novelworks-docs/pt-br/writing/cinematics-and-video/)
- [Ambiente e cenários animados](/novelworks-docs/pt-br/writing/ambience-and-animated-backgrounds/)
