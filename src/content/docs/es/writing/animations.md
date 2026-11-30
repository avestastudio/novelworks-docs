---
title: "Animaciones: secuencias PNG y Live2D"
description: Convierte una carpeta de imágenes PNG numeradas de Live2D o de cualquier programa de animación en una sola imagen animada, o importa un GIF o un WebP animado tal cual.
---

Un personaje animado, un fuego que parpadea, un letrero que se enciende y se apaga: si tu programa de animación puede guardar tu animación como imágenes, NovelWorks puede reproducirla. El botón de animación de la pestaña **{ui.leftPanel.assets}** convierte una carpeta de imágenes PNG numeradas (una «secuencia PNG») en **una sola imagen animada**. En tu juego se reproduce en bucle, como un GIF, y la usas como cualquier otra imagen.

- La calidad no cambia: las imágenes no se vuelven a comprimir.
- La transparencia se conserva, así que un personaje mantiene un fondo transparente a su alrededor.
- Puedes usarla como expresión de un personaje, fondo, CG u objeto decorativo.

NovelWorks no abre los archivos de proyecto de los programas de animación (un modelo de Live2D, por ejemplo). Primero exportas tu animación desde ese programa como imágenes, y luego traes las imágenes a NovelWorks.

## Exportar una secuencia PNG desde tu programa de animación

Live2D Cubism Editor, Spine y la mayoría de los programas de animación pueden exportar una animación como una serie de imágenes PNG, una por fotograma. Cada programa lo hace a su manera: busca «exportar» y «secuencia PNG» (o «secuencia de imágenes») en su ayuda. Lo que NovelWorks necesita:

- **Imágenes PNG**, una por fotograma, todas en **una sola carpeta**. No pongas nada más en esa carpeta: cada archivo PNG que contiene se convierte en un fotograma.
- **Nombres numerados**, como `frame_001.png`, `frame_002.png`… NovelWorks los reproduce en el orden de sus números, así que `frame_2` va antes que `frame_10`.
- **El mismo tamaño y formato para todas las imágenes.** Expórtalas todas de una vez, con los mismos ajustes.
- **Un fondo transparente** si la animación va sobre otra cosa, como un personaje sobre un fondo.
- Apunta la velocidad de tu animación (el número de imágenes por segundo). NovelWorks te la pide.

Tu programa quizá también exporte un vídeo. Un vídeo también puede ser la expresión de un personaje, como WebM con fondo transparente: mira [Cinemáticas y personajes en vídeo](/novelworks-docs/es/writing/cinematics-and-video/).

## Importar la animación

1. Abre la pestaña **{ui.leftPanel.assets}**, a la izquierda.
2. Haz clic en el pequeño botón de claqueta junto a **{ui.assetsTab.import}**. Su descripción emergente dice «{tx.assetsTab.importAnimationHelp}».
3. Elige qué importar:
   - **En Mac**, elige la carpeta de imágenes.
   - **En Windows**, elige **una de las imágenes** de la carpeta. NovelWorks toma toda la carpeta cuando el nombre de la imagen termina en un número y otro PNG de la carpeta tiene el mismo nombre con otro número (`Breathing_001.png`, `Breathing_002.png`).
4. Una ventana muestra el nombre de la carpeta, el número de imágenes y su tamaño, y pregunta a qué velocidad debe reproducirse la animación. Haz clic en la velocidad configurada en tu programa de animación: **24**, **30** o **60** imágenes por segundo. 30 es lo habitual. **{ui.animationImport.cancel}** se detiene aquí.
5. El editor dice «{tx.animationImport.preparing}» mientras crea la imagen animada. Puede tardar un poco con una animación larga. Se crea una animación cada vez.
6. Se abre la ventana de importación habitual, con el tipo **{ui.assetTypes.characterSprite}**. Revisa el nombre y el tipo (cámbialo a **{ui.assetTypes.background}** o **{ui.assetTypes.prop}** si quieres) y luego confirma. Mira [Recursos](/novelworks-docs/es/writing/assets/).

![La ventana que pregunta a qué velocidad debe reproducirse la animación, con las tres velocidades.](/novelworks-docs/screenshots/animation-import-speed.png)

La nueva imagen toma el nombre de la carpeta. Es un archivo PNG animado que se repite sin fin.

## Usar la animación

La animación es ahora una imagen de tu proyecto, como las demás:

- **Como expresión**: añádela a un personaje con **{ui.characterInspector.addExpression}**. Mira [Personajes y expresiones](/novelworks-docs/es/writing/characters/).
- **Como fondo**: elígela en el selector de fondo de un momento. Mira [Poner en escena una escena](/novelworks-docs/es/writing/staging/).
- **Como objeto decorativo** de un momento de exploración. Mira [Exploración](/novelworks-docs/es/features/exploration/).

## Archivos GIF, WebP y PNG animados

No necesitas el botón de animación para los archivos que ya están animados. **Los archivos GIF, WebP y PNG animados** se importan tal cual, con **{ui.assetsTab.import}** o soltándolos en la ventana. Se mueven en el juego.

Si eliges uno de estos archivos con el botón de animación, NovelWorks también lo importa tal cual. Un PNG que no forma parte de una secuencia numerada se importa como una sola imagen.

## Límites

- Al menos **2 imágenes**, y como máximo **1000**.
- Como máximo **50 MB** para todas las imágenes juntas, y para la imagen animada.
- Solo las imágenes PNG pueden formar una secuencia. Los archivos cuyo nombre empieza por un punto se ignoran.
- La animación siempre se repite en bucle. No tiene sonido.

## Mensajes

| Mensaje | Qué hacer |
|---|---|
| «{tx.animationImport.tooFewFrames}» | Elige una carpeta que contenga al menos 2 imágenes PNG con nombres numerados. |
| «{tx.animationImport.differentFrames}» | Vuelve a exportar todas las imágenes de una vez, con el mismo tamaño y los mismos ajustes. |
| Un mensaje que dice que una imagen «no se puede leer como imagen PNG», con su nombre. | Ese archivo está dañado, o no es un PNG de verdad, o ya es un PNG animado. Vuelve a exportarlo, o quítalo de la carpeta. |
| «{tx.animationImport.unreadableAny}» | Lo mismo que arriba, para una imagen que NovelWorks no pudo nombrar. |
| «{tx.animationImport.tooBig}» | Exporta la animación más pequeña (menos píxeles) o más corta (menos imágenes). |

## Ver también

- [Recursos](/novelworks-docs/es/writing/assets/)
- [Cinemáticas y personajes en vídeo](/novelworks-docs/es/writing/cinematics-and-video/)
- [Ambiente y fondos animados](/novelworks-docs/es/writing/ambience-and-animated-backgrounds/)
