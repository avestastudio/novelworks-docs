---
title: "Biblioteca, Descubrir y Mis publicaciones"
description: "Encuentra y lee historias del Steam Workshop, añade plantillas y gestiona lo que publicaste, desde la Biblioteca de la pantalla de proyectos."
---

La **{ui.library.title}** es una sección de la pantalla de proyectos, en la **versión de Steam** de NovelWorks. Tiene tres pestañas:

- **{ui.discover.tab}**: las historias y plantillas más recientes publicadas en el Steam Workshop, para añadirlas con un clic;
- **{ui.library.mineTab}**: las historias y plantillas que añadiste, para leerlas o usarlas;
- **{ui.myPublications.tab}**: todo lo que publicaste, incluso los elementos privados.

Haz clic en **{ui.library.title}** en la columna izquierda de la pantalla de proyectos. Un número a su lado cuenta los nuevos elementos del Workshop publicados desde la última vez que miraste **{ui.discover.tab}**.

La Biblioteca necesita que Steam esté abierto. Si está cerrado, la Biblioteca dice «{tx.workshop.status.steamClosed}» con **{ui.workshop.retry}**.

## Descubrir

**{ui.discover.tab}** se abre primero. Muestra, del Workshop:

- **{ui.discover.newStories}**: las últimas historias publicadas;
- **{ui.discover.newTemplates}**: estilos ya hechos para tu juego;
- **{ui.discover.topRated}**: las historias con más votos de Steam, cuando hay al menos 8 historias.

![La pestaña Descubrir: etiquetas de género arriba y luego filas de tarjetas de historias y plantillas. Aquí, las historias ya están en la biblioteca (Leer) y la plantilla ya está añadida.](/novelworks-docs/screenshots/library-discover.png)

Las etiquetas de género de arriba (**{ui.discover.allGenres}** y luego una etiqueta por género) muestran solo las historias de ese género.

Cada tarjeta muestra la portada, el título, el autor, el género y cuándo se publicó. Etiquetas sobre la portada:

- **{ui.discover.new}**: publicada hace menos de 14 días;
- **{ui.library.sensitivePill}**: el creador indicó que la historia tiene contenido sensible;
- en tus propios elementos que no son públicos, **{ui.discover.ownPrivate}** o **{ui.discover.ownFriends}**.

Tus propios elementos nuevos (de los últimos 14 días, los vea quien los vea) aparecen primero, porque Steam puede tardar unos minutos en mostrar un elemento nuevo a todo el mundo.

**{ui.library.refresh}** vuelve a consultar el Workshop.

### Ver todo

**{ui.discover.seeAll}** muestra todas las historias (o todas las plantillas), página por página. Ordénalas por **{ui.discover.sort.newest}**, **{ui.discover.sort.topRated}** o **{ui.discover.sort.mostPlayed}**. **{ui.discover.previous}** y **{ui.discover.next}** pasan de una página a otra. El botón **{ui.discover.tab}** de arriba vuelve atrás.

### La página de una historia

Haz clic en una tarjeta para abrir su página. Muestra la descripción, los géneros, quién la creó, cuándo se publicó, cuántas personas la añadieron y si tiene contenido sensible.

- **{ui.discover.steamPage}** abre el elemento en Steam.
- **{ui.discover.theirCreations}** enumera las demás historias y plantillas del mismo creador.

### Añadir

Haz clic en **{ui.discover.add}** en una tarjeta o en la página de una historia. NovelWorks se suscribe al elemento en Steam, y Steam lo descarga. El botón dice entonces **{ui.discover.added}**. Cuando una historia está descargada, el botón pasa a ser **{ui.library.read}**.

Una plantilla añadida va a la ventana Plantillas de Interfaz del juego, en su pestaña Workshop. Mira [Plantillas](/novelworks-docs/es/game-ui/templates/).

Si aún no hay nada publicado, **{ui.discover.tab}** lo indica y ofrece **{ui.discover.publish}**.

## Mi biblioteca

**{ui.library.mineTab}** enumera las historias y plantillas que añadiste, con dos pestañas: historias y plantillas, cada una con su número. El cuadro de búsqueda encuentra un elemento por título, autor o género.

![La pestaña Mi biblioteca: las historias que añadiste, cada una con su portada, sus géneros, un botón Leer y un menú ….](/novelworks-docs/screenshots/library-my-library.png)

Cada tarjeta muestra:

- la portada, el título y los géneros;
- **{ui.library.sensitivePill}** cuando la historia tiene contenido sensible;
- mientras Steam la descarga, una barra de progreso. «{tx.library.notInstalled}» cuando aún no ha empezado. La lista vuelve a mirar por sí sola cada pocos segundos mientras algo se descarga.

**{ui.library.findStories}** (o **{ui.library.findTemplates}**) abre el Workshop en Steam. Cuando tu biblioteca aún está vacía, **{ui.library.findStories}** te lleva en cambio a **{ui.discover.tab}**. **{ui.library.refresh}** vuelve a mirar la lista.

### Leer una historia

Haz clic en **{ui.library.read}**. La historia se abre en su propia ventana, como un juego. Es **solo para leer**: no hay herramientas de edición, y desde ella no se puede llegar a nada de tus proyectos.

- Si el creador indicó que la historia tiene contenido sensible, primero un aviso enumera los temas. Haz clic en **{ui.library.sensitive.read}** para abrirla, o en **{ui.library.cancel}**.
- Cada historia guarda sus propias partidas y líneas leídas en este ordenador, separadas de las demás historias y de tus proyectos.
- Mientras una ventana de historia está delante, los comandos de menú van a tu ventana del editor.

### El menú … de una tarjeta

- **{ui.library.menu.steamPage}**.
- **{ui.library.menu.reset}** (solo historias): borra tus partidas y las líneas que has leído en esta historia, en este ordenador.
- **{ui.library.menu.report}**: Steam gestiona las denuncias. NovelWorks abre la página del elemento en Steam, donde usas su botón de denuncia.
- **{ui.library.menu.unsubscribe}**: el elemento sale de tu Biblioteca. Puedes volver a suscribirte en Steam.

### Plantillas

En la pestaña de plantillas, **{ui.library.useTemplate}** te dice dónde encontrar la plantilla: en Interfaz del juego, en cualquier proyecto abierto, en la ventana Plantillas, pestaña Workshop. **{ui.uiTemplates.new}** guarda el aspecto de uno de tus proyectos como plantilla. Mira [Plantillas](/novelworks-docs/es/game-ui/templates/).

## Mis publicaciones

**{ui.myPublications.tab}** enumera todas las historias y plantillas que publicaste con la cuenta de Steam conectada ahora, las vea quien las vea, de la más reciente a la más antigua. Las etiquetas **{ui.myPublications.filter.all}**, **{ui.myPublications.filter.stories}** y **{ui.myPublications.filter.templates}** filtran la lista.

![La pestaña Mis publicaciones: una fila por elemento publicado, con su visibilidad, sus cifras y un botón Editar.](/novelworks-docs/screenshots/library-my-publications.png)

Cada fila muestra la portada, el título, si es una historia o una plantilla, quién puede verla (**{ui.myPublications.pill.public}**, **{ui.myPublications.pill.friends}** o **{ui.myPublications.pill.private}**), cuántas personas la añadieron, sus votos positivos y cuándo se actualizó por última vez.

**{ui.myPublications.publish}**, arriba, publica una historia nueva: NovelWorks pregunta primero qué proyecto. Mira [Publicar en el Steam Workshop](/novelworks-docs/es/publish/steam-workshop/).

### El menú … de una fila

- **{ui.myPublications.menu.steamPage}**.
- **{ui.myPublications.menu.copyLink}**: copia la dirección de Steam del elemento.
- **{ui.myPublications.menu.openProject}**: abre el proyecto desde el que se publicó, cuando ese proyecto está en tus proyectos recientes en este ordenador.
- **{ui.myPublications.menu.delete}**: Steam no permite que NovelWorks borre un elemento. Se abre su página de Steam, con el botón para eliminarlo abajo a la derecha.

### Editar

Haz clic en **{ui.myPublications.edit}** en una fila. Se abre su página, donde puedes cambiar:

- el **{ui.workshop.publish.titleLabel}** y la **{ui.workshop.publish.description}**;
- la portada: **{ui.myPublications.edit.changeCover}** elige uno de los fondos o CG del proyecto, y **{ui.myPublications.edit.titleScreenCover}** hace una imagen de su pantalla de título. Para esto, el proyecto tiene que estar en este ordenador: «{tx.myPublications.edit.coverNeedsProject}»
- las etiquetas de **{ui.workshop.publish.genre}**;
- la respuesta sobre el contenido sensible;
- **{ui.workshop.visibility}**.

En una plantilla, los géneros y la pregunta del contenido sensible no aparecen, y la portada sigue siendo la imagen propia de la plantilla.

Haz clic en **{ui.myPublications.edit.save}**. Sin la casilla de abajo, solo cambian el texto, la imagen y los ajustes, al instante: «{tx.myPublications.edit.saved}»

### Enviar también la nueva versión del juego

Marca **{ui.myPublications.edit.sendGame}** para volver a enviar el juego al mismo tiempo, como en una actualización.

- NovelWorks usa el proyecto desde el que se publicó la historia. Si no lo conoce, elige uno en **{ui.myPublications.edit.pickProject}** entre tus proyectos recientes.
- Puedes escribir qué ha cambiado.
- Una nueva respuesta sobre el contenido sensible necesita esta casilla, porque los jugadores ven el aviso desde dentro del juego: «{tx.myPublications.edit.sensitiveNeedsGame}»

En una plantilla, la casilla dice **{ui.myPublications.edit.sendTemplate}**. Necesita que la plantilla siga en Mis plantillas en este ordenador.

Cuando termina: «{tx.myPublications.edit.savedWithGame}»

Solo la cuenta de Steam que publicó un elemento puede cambiarlo. Una historia puesta como oculta (unlisted) en el sitio de Steam aparece como **{ui.myPublications.pill.private}**, y sigue oculta si mantienes ese ajuste.

## En la demo y en la versión de itch.io

- **Demo de Steam**: la **{ui.library.title}** está en la pantalla de proyectos, pero muestra **{ui.library.demo.title}**, con **{ui.demoLimit.wishlist}**. Steam reserva el Workshop del juego completo solo para el juego completo, así que la demo no puede leerlo.
- **Versión de itch.io y demo de itch.io**: no hay Biblioteca en la pantalla de proyectos.

## Mensajes

| Mensaje | Qué hacer |
|---|---|
| {tx.library.openError.notInstalled} | Espera a que termine la descarga. |
| {tx.library.openError.damaged} | Cancela la suscripción y vuelve a suscribirte en Steam. |
| {tx.discover.error.steam} | Comprueba tu conexión a internet y luego haz clic en **{ui.workshop.retry}**. |
| No se pudo cancelar la suscripción a «…». | Comprueba que Steam está abierto y vuelve a intentarlo. |
| No se pudo añadir «…». | Comprueba que Steam está abierto y vuelve a intentarlo. |

## Páginas relacionadas

- [Publicar en el Steam Workshop](/novelworks-docs/es/publish/steam-workshop/)
- [La pantalla de proyectos y los proyectos nuevos](/novelworks-docs/es/getting-started/projects-screen/)
- [Plantillas](/novelworks-docs/es/game-ui/templates/)
