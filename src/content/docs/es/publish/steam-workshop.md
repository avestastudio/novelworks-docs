---
title: "Publicar en el Steam Workshop"
description: "Comparte tu historia en el Steam Workshop desde el menú Publicar, actualízala más tarde, y qué pasa en la demo y en la versión de itch.io."
---

En la **versión de Steam** de NovelWorks, puedes publicar tu historia en el Steam Workshop. Otros usuarios de NovelWorks en Steam la añaden entonces a su Biblioteca y la leen en NovelWorks. Para publicar, Steam tiene que estar abierto.

Los jugadores reciben una versión solo para leer. La ventana de publicación lo dice así: «{tx.workshop.publish.receiveText}»

## El menú Publicar

En la barra superior, junto a **{ui.topBar.play}**, haz clic en **{ui.workshop.menu.button}**. Se abre un pequeño menú:

- **{ui.workshop.menu.publish}** abre la ventana de publicación. Cuando tu historia ya está en el Workshop, este elemento dice **{ui.workshop.menu.update}**.
- **{ui.topBar.exportZip}** crea la versión web de tu juego. Mira [Exportación web](/novelworks-docs/es/publish/web-export/).

![El menú Publicar abierto bajo el botón Publicar de la barra superior. Esta historia ya está publicada, así que el primer elemento propone actualizarla.](/novelworks-docs/screenshots/publish-menu.png)

El elemento del Workshop solo está en la versión de Steam. Lo que muestran en su lugar la demo y la versión de itch.io se explica al final de esta página.

## Publicar tu historia

Elige **{ui.workshop.menu.publish}**. Se abre la ventana **{ui.workshop.publish.title}**.

![La ventana de publicación: la portada a la izquierda; el título, la descripción, los géneros, la pregunta del contenido sensible y quién puede verla a la derecha.](/novelworks-docs/screenshots/workshop-publish-window.png)

1. **Elige la portada.** En **{ui.workshop.publish.cover}**, elige una de dos opciones:
   - **{ui.workshop.publish.coverPicture}**: haz clic en la portada para elegir uno de tus fondos o CG, o **{ui.workshop.publish.noCover}**. NovelWorks empieza con tu primer fondo o CG.
   - **{ui.workshop.publish.coverTitleScreen}**: NovelWorks abre tu juego en segundo plano, sin sonido, y hace una imagen de su pantalla de título. Se salta por sí solo la pantalla «Made with NovelWorks», tus imágenes de introducción y la advertencia de contenido. Si tu proyecto no tiene ningún fondo ni ningún CG, esta opción está seleccionada al principio.

   La portada se crea con 1280 píxeles de ancho como máximo.
2. Revisa el **{ui.workshop.publish.titleLabel}**. Empieza con el título de tu juego. Puede tener hasta 128 caracteres.
3. Escribe la **{ui.workshop.publish.description}**, de hasta 8000 caracteres. Se muestra en Steam.
4. Haz clic en las etiquetas de **{ui.workshop.publish.genre}** que encajan con tu historia, tantas como quieras: {ui.workshop.genre.Romance}, {ui.workshop.genre.Mystery}, {ui.workshop.genre.Comedy}, {ui.workshop.genre.Drama}, {ui.workshop.genre.Fantasy}, {ui.workshop.genre.Horror}, {ui.workshop.genre.SliceOfLife} o {ui.workshop.genre.SciFi}. Vuelve a hacer clic en una etiqueta para quitarla.
5. **Responde a la pregunta del contenido sensible.** Esta respuesta es **obligatoria**. Elige **{ui.workshop.publish.sensitiveNo}**, o **{ui.workshop.publish.sensitiveYes}** y marca al menos un tema: {ui.contentWarning.topic.violence}, {ui.contentWarning.topic.blood}, {ui.contentWarning.topic.death}, {ui.contentWarning.topic.suicide}, {ui.contentWarning.topic.selfHarm}, {ui.contentWarning.topic.abuse}, {ui.contentWarning.topic.horror}, {ui.contentWarning.topic.sexualContent}, {ui.contentWarning.topic.drugs}, {ui.contentWarning.topic.strongLanguage}, {ui.contentWarning.topic.flashingLights}. Si respondes que sí, los lectores ven estos temas en un aviso antes de que la historia se abra en su Biblioteca.
6. Elige **{ui.workshop.visibility}**: **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** o **{ui.workshop.visibility.private}**. Una historia nueva empieza en **{ui.workshop.visibility.public}**.
7. Haz clic en **{ui.workshop.publish.publish}**.

El botón se queda en gris hasta que el formulario está completo. Una línea bajo el formulario dice qué falta, por ejemplo «{tx.workshop.publish.needSensitive}»

Al final de la ventana, NovelWorks te recuerda: «{tx.workshop.publish.agreement}»

### Mientras se envía

NovelWorks prepara tu juego («{tx.workshop.progress.preparing}»), lo envía a Steam con una barra de progreso y luego dice «{tx.workshop.progress.committing}» Deja NovelWorks abierto hasta que termine. Solo se envía una cosa a la vez.

Lo que se envía es tu juego preparado de la misma forma que en una [exportación web](/novelworks-docs/es/publish/web-export/): solo las imágenes, los vídeos y los sonidos que usa el juego, y nada de tus datos privados de escritura.

### Cuando termina

La ventana dice «{tx.workshop.result.storyPublished}» También te indica que la historia ya está en **{ui.myPublications.tab}**, y que Steam puede tardar unos minutos en mostrarla a los demás en **{ui.discover.tab}**.

- **{ui.workshop.result.viewOnSteam}** abre la página de la historia en Steam.
- **{ui.workshop.result.done}** cierra la ventana.

Si no se pudo crear la portada, la historia se publica igualmente, sin portada, y la ventana lo indica. Puedes elegir otra portada más tarde y actualizar.

### El acuerdo del Steam Workshop

Steam pide a cada creador que acepte el acuerdo del Steam Workshop. Si aún no lo has aceptado, la ventana dice: «{tx.workshop.result.agreement}» Hasta entonces, Steam mantiene tu historia oculta.

## Actualizar tu historia

Cuando cambias tu historia, elige **{ui.workshop.menu.update}** en el menú Publicar. La ventana se llama ahora **{ui.workshop.publish.updateTitle}** y empieza con lo que publicaste la última vez: título, descripción, géneros, respuesta sobre el contenido sensible y quién puede verla. No se borra nada. La portada no se recuerda: revísala antes de hacer clic en **{ui.workshop.publish.update}**, o tu primer fondo reemplazará la portada que elegiste antes.

- Escribe **{ui.workshop.publish.changeNote}** si quieres (por ejemplo «{tx.workshop.publish.changeNotePlaceholder}»).
- Haz clic en **{ui.workshop.publish.update}**. Los suscriptores reciben la nueva versión automáticamente.

Conviene saber:

- NovelWorks recuerda en **este ordenador** con qué elemento del Workshop se publicó un proyecto. En otro ordenador, el menú vuelve a mostrar **{ui.workshop.menu.publish}**, y publicar crea una historia nueva. Para actualizar la misma historia desde otro ordenador, usa **{ui.myPublications.tab}** → **{ui.myPublications.edit}** y marca **{ui.myPublications.edit.sendGame}**.
- Solo la cuenta de Steam que publicó la historia puede actualizarla. Con otra cuenta, NovelWorks publica una historia nueva.
- Si NovelWorks no sabe quién podía ver la historia la última vez, tienes que volver a elegir: «{tx.workshop.publish.needVisibility}» Nunca se vuelve pública por sí sola.
- Una historia puesta como **oculta** (unlisted) en el propio sitio de Steam aparece como **{ui.workshop.visibility.private}** en NovelWorks. Si mantienes **{ui.workshop.visibility.private}**, sigue oculta cuando envías una nueva versión o cambias sus datos.

### Publicar como historia nueva

La ventana de actualización tiene una casilla **{ui.workshop.publish.asNew}**. Márcala si la historia se borró de Steam, o si este proyecto es una copia de otro. Se crea una historia nueva, y la historia que ya está en el Workshop no cambia.

Si una actualización falla porque Steam no pudo recibirla, la ventana ofrece el mismo botón.

También puedes cambiar los datos de una historia (título, descripción, portada, géneros, quién puede verla) sin volver a enviar el juego, desde **{ui.myPublications.tab}**. Mira [Biblioteca, Descubrir y Mis publicaciones](/novelworks-docs/es/publish/workshop-library/).

## Publicar desde la pantalla de proyectos

No necesitas abrir un proyecto para publicarlo.

- En la pantalla de proyectos, haz clic en **…** en la fila de un proyecto (o haz clic derecho sobre ella) y elige **{ui.workshop.menu.publish}**.
- O, en la **{ui.library.title}**, haz clic en **{ui.myPublications.publish}** en **{ui.myPublications.tab}** (o en **{ui.discover.publish}** en **{ui.discover.tab}** mientras aún no hay ninguna historia publicada) y elige el proyecto.

Se abre la misma ventana de publicación. NovelWorks publica la versión **guardada** del proyecto, leída desde su carpeta. El proyecto no se abre ni se cambia. En este caso, no puedes importar una imagen nueva para la portada: elige una que ya esté en el proyecto, o la captura de la pantalla de título.

Si el proyecto está abierto en una ventana con cambios sin guardar, NovelWorks se niega: «{tx.workshop.error.unsaved}»

## Si no se envía

| Mensaje | Qué hacer |
|---|---|
| Faltan imágenes o vídeos de tu historia en la carpeta assets del proyecto: … | El mensaje nombra los archivos que faltan. Vuelve a importarlos y luego publica. No se envió nada a Steam. |
| {tx.workshop.error.steamClosed} | Abre Steam y vuelve a intentarlo. Cuando la ventana se abre con Steam cerrado, tiene un botón **{ui.workshop.retry}**. |
| {tx.workshop.error.steam} | Comprueba tu conexión. En una actualización, también puedes probar **{ui.workshop.publish.asNew}**. |
| {tx.workshop.error.export} | Guarda tu proyecto y vuelve a intentarlo. |
| {tx.workshop.error.notOwner} | Inicia sesión en Steam con la cuenta que la publicó. |
| {tx.workshop.error.busy} | Espera a que termine el envío en curso. |
| {tx.workshop.error.unsaved} | Guarda el proyecto, o publica desde dentro de él. |

Una historia nunca se envía con archivos que faltan: los jugadores recibirían fondos o vídeos vacíos.

## En la demo y en la versión de itch.io

- **Demo de Steam**: el menú Publicar muestra **{ui.workshop.menu.publish}**, pero abre una ventana titulada **{ui.workshop.demo.title}**, con **{ui.demoLimit.continue}** y **{ui.demoLimit.wishlist}**. Tus proyectos se abren sin cambios en la versión completa.
- **Versión de itch.io y demo de itch.io**: el menú Publicar solo tiene **{ui.topBar.exportZip}**. Para compartir tu juego, mira [Exportación web](/novelworks-docs/es/publish/web-export/) y [Publicar en itch.io](/novelworks-docs/es/publish/itch-io/).

## Plantillas en el Workshop

También puedes compartir tus plantillas de Interfaz del juego en el Workshop. Mira [Plantillas](/novelworks-docs/es/game-ui/templates/).

## Páginas relacionadas

- [Biblioteca, Descubrir y Mis publicaciones](/novelworks-docs/es/publish/workshop-library/)
- [Advertencia de contenido](/novelworks-docs/es/game-ui/content-warning/)
- [Exportación web](/novelworks-docs/es/publish/web-export/)
- [La demo gratuita](/novelworks-docs/es/getting-started/demo-edition/)
