---
title: "El Universo: el mundo de tu juego"
description: "Guarda en un solo lugar todo lo que sabes sobre tu mundo: fichas de personajes, relaciones, lugares, lo que pasó antes y tus ideas. Los jugadores nunca lo ven."
---

El Universo es donde guardas lo que sabes sobre el mundo de tu juego: quiénes son tus personajes, qué sienten unos por otros, los lugares de tu historia, lo que pasó antes de que empiece y tus ideas sueltas. Es un cuaderno para ti. **Nada de lo que contiene va a tu juego.**

## Abrir el Universo

En la barra superior, haz clic en {ui.topBar.world}. Está entre los modos, entre {ui.topBar.storyMap} y {ui.topBar.gameUI}.

Arriba del Universo encuentras cinco pestañas: {ui.world.tabCharacters}, {ui.world.tabRelations}, {ui.world.tabPlaces}, {ui.world.tabTimeline} e {ui.world.tabIdeas}. A su lado, un candado te recuerda: «{tx.world.neverExported}». El botón para añadir algo está a la derecha de la misma barra, y cambia según la pestaña.

Todo lo que haces aquí se puede deshacer con **Cmd+Z** / **Ctrl+Z**, incluso con una ficha abierta, y se guarda con tu proyecto.

## Personajes

Cada uno de tus personajes tiene una tarjeta, con su expresión predeterminada como retrato. La tarjeta muestra la primera línea de su ficha, una barra que se llena a medida que escribes y, para un personaje de tu juego, cuántas líneas dice y en cuántas escenas.

![La pestaña Personajes del Universo: una tarjeta por personaje, con un retrato y una barra que muestra cuánto de la ficha está escrito.](/novelworks-docs/screenshots/universe-characters.png)

### La ficha del personaje

Haz clic en una tarjeta para abrir la ficha. Tiene ocho casillas, cada una con una pregunta para ayudarte:

![La ficha de un personaje: el retrato a la izquierda, las ocho casillas a la derecha y, debajo, las escenas en las que habla el personaje.](/novelworks-docs/screenshots/universe-character-sheet.png)

- {ui.world.fieldSummary}
- {ui.world.fieldGoal}
- {ui.world.fieldFear}
- {ui.world.fieldSecret}
- {ui.world.fieldSpeech}
- {ui.world.fieldAge}
- {ui.world.fieldLikes}
- {ui.world.fieldDislikes}

Escribe tanto o tan poco como quieras. Tu texto se guarda mientras escribes.

Debajo de las casillas:

- {ui.world.theirLinks} enumera las personas con las que este personaje está vinculado. Haz clic en una para ir a las [relaciones](#relaciones).
- {ui.world.inYourStory} enumera las escenas en las que el personaje habla o aparece en pantalla, con el número de líneas. NovelWorks lo calcula por ti. Haz clic en una escena para abrirla.

### Ver la ficha mientras escribes

En el modo {ui.topBar.story}, selecciona un personaje en la pestaña {ui.leftPanel.characters}. El inspector muestra un pequeño recuadro {ui.world.inTheUniverse} con su {ui.world.fieldSummary}, su {ui.world.fieldGoal} y su {ui.world.fieldSpeech}, cuando los has escrito. Su botón, {ui.world.openSheet} (o {ui.world.fillSheet} cuando esas casillas están vacías), te lleva a la ficha.

### Personajes que solo imaginas

Puedes describir un personaje antes de que exista en tu juego. Haz clic en {ui.world.addIdeaCharacter}, ponle un nombre y rellena la ficha. Su tarjeta dice {ui.world.notInGameYet}.

Al final de su ficha:

- {ui.world.makeReal} lo añade a los personajes de tu juego. Ponle un nombre antes: sin nombre, el botón se queda en gris. Su ficha y sus vínculos se mantienen. NovelWorks lo muestra entonces en la pestaña {ui.leftPanel.characters}, donde puedes añadir sus expresiones. En la demo, se aplica el número de personajes de la demo: mira [La demo gratuita](/novelworks-docs/es/getting-started/demo-edition/).
- {ui.world.removeIdea} borra la idea, con sus vínculos.

Si cierras la ficha de una idea nueva sin escribir nada, no se guarda.

## Relaciones

La pestaña {ui.world.tabRelations} dibuja una red con tus personajes, los personajes que imaginas y {ui.world.player}, en el centro.

![La pestaña Relaciones: los personajes alrededor del jugador, unidos por líneas de colores con unas palabras en cada una.](/novelworks-docs/screenshots/universe-relationships.png)

### Unir a dos personas

1. Haz clic en {ui.world.linkPeople}.
2. Haz clic en la primera persona y luego en la segunda. (Vuelve a hacer clic en la primera persona para cancelar, y luego haz clic en otra.) Un vínculo nuevo empieza como {ui.world.kindFriendship}.
3. El vínculo aparece, y su panel se abre a la derecha.

Si las dos personas ya estaban vinculadas, NovelWorks abre su vínculo en lugar de crear un segundo. Para dejar de unir, haz clic en {ui.world.cancel}.

### Un vínculo que cambia con la historia

Encima de la red, tres botones eligen un momento de tu historia: {ui.world.stageStart}, {ui.world.stageMiddle} y {ui.world.stageEnd}. Cada vínculo tiene unas palabras para cada uno de estos momentos, así puedes seguir cómo dos personas se acercan o se alejan. Cambia el momento, y las palabras de las líneas cambian con él. Un vínculo sin nada escrito para ese momento dice {ui.world.toWrite}.

En el panel de un vínculo:

- escribe cómo está el vínculo en el momento que elegiste;
- elige su {ui.world.linkType}: {ui.world.kindFriendship}, {ui.world.kindLove}, {ui.world.kindRivalry}, {ui.world.kindFamily} o {ui.world.kindSecret}. Cada uno tiene su propio color en la red;
- en {ui.world.whatChangesIt}, puedes elegir una de tus [variables](/novelworks-docs/es/branching/variables/). Es solo un recordatorio para ti: no cambia nada en el juego;
- {ui.world.removeLink} borra el vínculo.

### Moverse por la red

- **Arrastra** a una persona para colocarla donde quieras. NovelWorks lo recuerda.
- **Haz clic** en una persona para ver todos sus vínculos a la derecha, y {ui.world.openSheet}. Las líneas de las demás personas se atenúan.
- **Haz clic** en las palabras de una línea para abrir ese vínculo.

## Lugares

La pestaña {ui.world.tabPlaces} tiene una tarjeta para cada fondo que importaste: NovelWorks crea estas tarjetas automáticamente. También puedes añadir un lugar que aún no tiene imagen con {ui.world.addIdeaPlace}: su tarjeta dice {ui.world.noBackgroundYet}.

Haz clic en una tarjeta para abrir el lugar. Puedes escribir:

- {ui.world.fieldPlaceName}
- {ui.world.fieldFeeling}
- {ui.world.fieldMemory}
- {ui.world.fieldDetails}

A la izquierda, las imágenes del lugar:

- el botón con el signo más añade un fondo (una imagen o un vídeo) al lugar, o importa uno nuevo. Un lugar puede tener varios fondos, por ejemplo la misma calle de día y de noche. Un fondo pertenece a un solo lugar: añadirlo aquí lo quita de otro lugar;
- la cruz de una imagen pequeña la quita del lugar, cuando el lugar tiene más de una. Vuelve a tener una tarjeta propia.

{ui.world.inYourStory} enumera las escenas que usan uno de los fondos del lugar. Haz clic en una para abrirla.

{ui.world.clearPlace} borra lo que escribiste sobre un lugar. Un lugar creado a partir de fondos vuelve a ser una tarjeta simple para cada fondo. Una idea de lugar sin imagen desaparece. Una idea de lugar nueva que dejas vacía no se guarda al cerrarla.

## Cronología

La pestaña {ui.world.tabTimeline} tiene dos filas.

**{ui.world.beforeTheGame}**: lo que pasó antes de que empiece tu historia. Haz clic en {ui.world.addEvent} (o en {ui.world.add} al final de la fila) y rellena:

- {ui.world.whatHappened}, un nombre corto para el suceso;
- {ui.world.inAFewWords};
- {ui.world.whoWasThere}: haz clic en los retratos de tus personajes para añadirlos o quitarlos.

{ui.world.earlier} y {ui.world.later} mueven el suceso en la fila. {ui.world.removeEvent} lo borra.

**{ui.world.duringTheGame}**: tus escenas, en el orden de tu lista de escenas, con su primer fondo y su [estado de escritura](/novelworks-docs/es/writing/notes/). Haz clic en una para escribir su resumen en {ui.world.inAFewWords}. Es el mismo resumen que el de la propia escena, así que lo ves en todos los lugares donde aparece el resumen de la escena. El panel también muestra {ui.world.whoIsThere} y un botón, {ui.world.openScene}.

## Ideas

La pestaña {ui.world.tabIdeas} es un tablero de tarjetas que puedes colocar libremente. Cuatro botones añaden una tarjeta:

- {ui.world.noteIdea}: una idea para tu historia;
- {ui.world.noteRule}: algo que siempre es cierto en tu mundo;
- {ui.world.noteCheck}: algo que hay que comprobar más tarde;
- {ui.world.noteImage}: una imagen de tu proyecto (un fondo, un CG, una imagen de personaje o un objeto decorativo), o una nueva que importas.

Cada tarjeta tiene un título y, salvo las imágenes, un texto. Arrastra una tarjeta por su banda superior para moverla. La cruz la borra.

En una tarjeta {ui.world.noteIdea}, {ui.world.makeScene} crea una escena nueva con el título de la tarjeta como nombre y el texto de la tarjeta como resumen. La escena aparece en tu lista de escenas y en el [mapa de la historia](/novelworks-docs/es/branching/story-map/). La tarjeta se queda en el tablero.

## Cuando borras algo

- **Un personaje**: el aviso incluye «{tx.shared.references.universeSheet}» cuando su ficha tiene texto o tiene vínculos. Su ficha y sus vínculos se borran con él, y se le quita de los sucesos de la cronología.
- **Un fondo**: un lugar que solo mostraba esta imagen desaparece con ella. Un lugar al que pusiste nombre o que describiste se queda, sin la imagen. Una tarjeta de imagen del tablero se borra.

**{ui.topBar.undo}** (**Cmd+Z** / **Ctrl+Z**) lo recupera todo. El menú del clic derecho de un personaje o de una imagen tiene {ui.contextMenus.showUsages}, que también indica dónde lo usa el Universo.

## Qué ven los jugadores

Nada. Cuando [exportas tu juego para la web](/novelworks-docs/es/publish/web-export/) o lo publicas en el [Steam Workshop](/novelworks-docs/es/publish/steam-workshop/), el Universo se deja fuera. Tus secretos siguen siendo secretos.

Se queda en el archivo de tu proyecto, `project.json`, así que cualquier persona a la que des la carpeta de tu proyecto puede leerlo.

## Páginas relacionadas

- [Personajes y expresiones](/novelworks-docs/es/writing/characters/)
- [Notas](/novelworks-docs/es/writing/notes/)
- [El mapa de la historia](/novelworks-docs/es/branching/story-map/)
- [Variables](/novelworks-docs/es/branching/variables/)
