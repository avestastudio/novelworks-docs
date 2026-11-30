---
title: "Cinemáticas y personajes en vídeo"
description: Reproduce un vídeo a pantalla completa con su sonido en mitad de tu historia, y dale a un personaje una expresión hecha de vídeo.
---

Un vídeo puede tener dos papeles en tu juego:

- una {ui.moments.cinematic}: un vídeo a pantalla completa con su sonido, como una introducción, un flashback o una escena dramática. Cuando termina, la historia sigue sola;
- una **expresión de personaje**: un vídeo corto que se repite en bucle, como un personaje que respira y parpadea. Es un vídeo WebM con fondo transparente.

Los vídeos también pueden ser [fondos animados](/novelworks-docs/es/writing/ambience-and-animated-backgrounds/).

## Añadir una cinemática

Una cinemática es un tipo de momento, como una línea de diálogo o una elección.

1. Selecciona el momento después del cual debe reproducirse el vídeo.
2. En la cabecera de la línea de tiempo, encima de las tarjetas, haz clic en **{ui.timeline.addOther}** y luego en **{ui.moments.cinematic}**. El nuevo momento se añade después del seleccionado.
3. La pantalla del juego dice «{tx.cinematic.noVideoYet}». Haz clic en **{ui.cinematic.choose}**.
4. Elige un vídeo de tu proyecto, o importa uno nuevo desde el selector. Un vídeo importado aquí pasa a ser un **{ui.assetTypes.cG}**. El selector muestra los vídeos de tipo **{ui.assetTypes.background}** y **{ui.assetTypes.cG}**.

Los ajustes están en la pestaña **{ui.inspectorTabs.text}** del panel de la derecha. En el editor, la pantalla del juego muestra la primera imagen del vídeo con un símbolo de reproducción. La tarjeta de la línea de tiempo muestra el nombre del vídeo.

![Los ajustes de una cinemática en la pestaña Texto: el vídeo, su volumen, la música, la opción de saltarla y la transición.](/novelworks-docs/screenshots/cinematic-settings.png)

## Los ajustes de una cinemática

| Ajuste | Qué hace | En una cinemática nueva |
|---|---|---|
| El vídeo, con **{ui.cinematic.change}** | El vídeo que se reproduce. {tx.cinematic.formats} | ninguno |
| {ui.cinematic.volume} | El volumen del sonido del vídeo, de 0 a 100 %. | 100 % |
| {ui.cinematic.stopMusic} | La música del juego se calla mientras se reproduce el vídeo. Vuelve en el momento siguiente. | activado |
| {ui.cinematic.skippable} | Los jugadores pueden pasar el vídeo antes de que termine. Desactívalo para un vídeo que deben ver hasta el final. | activado |
| {ui.cinematic.transition} | **{ui.cinematic.fade}**: el vídeo entra y sale a través del negro. **{ui.cinematic.cut}**: sin fundido. | {ui.cinematic.fade} |

## Qué ven los jugadores

- El vídeo llena la pantalla sobre un fondo negro, con una barra fina que muestra cuánto se ha reproducido. Todo el vídeo queda visible: si su forma es distinta de la de tu juego, aparecen bandas negras a su alrededor.
- El vídeo siempre empieza desde el principio. Cuando termina, la historia sigue con el momento siguiente, sin clic.
- Si los jugadores pueden saltarlo, aparece un botón **{rt.game.skipCinematic}**. También pueden hacer clic o pulsar **Esc**, **Espacio** o **Intro**.

- El sonido del vídeo sigue el volumen **{rt.optionsScreen.musicVolume}** de las opciones del juego, multiplicado por el volumen que elegiste.
- El menú rápido y los botones de Inventario y Mapa se ocultan durante una cinemática.
- En una cinemática que los jugadores no pueden saltar, **Esc** abre el menú de pausa, que pausa el vídeo. Si el vídeo terminó detrás del menú de pausa, la historia sigue cuando los jugadores vuelven.
- En modo **{rt.game.auto}**, el juego espera al final del vídeo. En modo **{rt.game.skip}**, una cinemática que se puede saltar se pasa; **{rt.game.skip}** se detiene en una que no se puede saltar.
- En un navegador web, el sonido no está permitido antes del primer clic o la primera tecla del jugador. Si una cinemática llega antes, se reproduce sin sonido en lugar de no reproducirse.

**{ui.topBar.play}** en el editor reproduce las cinemáticas tal como las verán tus jugadores. Mira [Jugar, Jugar desde aquí, Probar el mapa](/novelworks-docs/es/testing/play/).

![Una cinemática en el modo Jugar: el vídeo llena la pantalla, con el botón Saltar abajo a la derecha.](/novelworks-docs/screenshots/cinematic-playing.png)

## Una cinemática sin vídeo

Una cinemática sin vídeo, o cuyo vídeo se borró de tu proyecto, se pasa: el juego va directamente al momento siguiente. El editor te avisa con «{tx.shared.problems.pickCinematicVideo}» o «{tx.shared.problems.cinematicVideoDeleted}». Mira [Problemas: todos los avisos](/novelworks-docs/es/testing/problems/).

Si borras un vídeo, las cinemáticas que lo usaban se quedan sin vídeo.

## En el modo Guion

Una cinemática se muestra como una línea `cinematic : ` seguida del nombre de su vídeo. No puedes cambiarla en el texto: cambia su vídeo y sus ajustes en el panel de la derecha. Mira [Modo Guion: lo básico](/novelworks-docs/es/writing/script-mode/).

## En el juego exportado

El vídeo de cada cinemática va en la carpeta `assets` de tu juego exportado, tal cual, sin compresión. Un juego web con vídeos grandes tarda más en cargar: NovelWorks te avisa cuando importas más de 40 MB de vídeo a la vez. Mira [Exportación web](/novelworks-docs/es/publish/web-export/).

## Personajes en vídeo

La expresión de un personaje puede ser un vídeo en lugar de una imagen. Así es como se usa una animación de Live2D, o cualquier animación que tu programa exporte como vídeo.

El vídeo debe ser un **WebM con fondo transparente** (un «canal alfa»). Solo un WebM puede conservar el espacio transparente alrededor del personaje.

1. Exporta tu animación desde tu programa de animación como vídeo WebM con transparencia. Cada programa lo hace a su manera: mira su ayuda.
2. En la pestaña **{ui.leftPanel.characters}**, selecciona el personaje y haz clic en **{ui.characterInspector.addExpression}**, o haz clic en la imagen de una expresión para reemplazarla (su descripción emergente dice **{ui.characterInspector.changeImage}**).
3. Elige el vídeo, o impórtalo desde el selector. También puedes importarlo con **{ui.assetsTab.import}** y poner su tipo en **{ui.assetTypes.characterSprite}**.

En el juego, una expresión en vídeo se repite en bucle sin sonido, como una imagen animada. En el editor, muestra su primera imagen.

No se puede poner ropa sobre una expresión en vídeo. El vestuario dice: «{tx.wardrobe.videoNoClothes}» Mira [Atuendos y vestuario](/novelworks-docs/es/writing/outfits/).

### Los vídeos MP4 se rechazan para los personajes

Un vídeo MP4 no puede ser la expresión de un personaje. Si eliges uno, NovelWorks muestra una ventana titulada «{tx.video.mp4CharacterTitle}», que explica:

- «{tx.video.mp4CharacterWhy}»
- «{tx.video.mp4CharacterHow}»
- «{tx.video.mp4CharacterElsewhere}»

Haz clic en **{ui.video.understood}** y luego vuelve a exportar el vídeo como WebM con transparencia, o usa un GIF o un WebP animado. También puedes convertir tu animación en una imagen animada: mira [Animaciones: secuencias PNG y Live2D](/novelworks-docs/es/writing/animations/).

## Formatos de vídeo

| Uso | Formatos |
|---|---|
| Cinemática | MP4 o WebM |
| Fondo o CG | MP4 o WebM (se repite en bucle, sin sonido) |
| Expresión de personaje | Solo WebM con fondo transparente |

Los vídeos nunca se rechazan por su tamaño.

## Ver también

- [Animaciones: secuencias PNG y Live2D](/novelworks-docs/es/writing/animations/)
- [Personajes y expresiones](/novelworks-docs/es/writing/characters/)
- [Momentos y diálogo](/novelworks-docs/es/writing/moments-and-dialogue/)
- [Recursos](/novelworks-docs/es/writing/assets/)
