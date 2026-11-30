---
title: "Plantillas: un aspecto completo con un clic"
description: Dale a tu juego un aspecto completo con un clic, y guarda tu propio aspecto como plantilla para todos tus proyectos.
---

Una plantilla es un aspecto completo para tu juego: fuentes, colores, el cuadro de diálogo, la pantalla de título, los menús y sus imágenes. La aplicas con un clic, y puedes guardar tu propio aspecto como plantilla para volver a usarlo en tus otros proyectos.

Una plantilla solo cambia el aspecto. Tu historia, tus personajes y tus fondos se quedan como están.

## Abrir la ventana Plantillas

En el modo **{ui.topBar.gameUI}**, haz clic en **{ui.uiTemplates.open}** arriba de la lista de pantallas, a la izquierda.

![La ventana Plantillas: las tarjetas de plantilla a la izquierda y, a la derecha, la vista previa de tu juego con la plantilla elegida.](/novelworks-docs/screenshots/templates-window.png)

La ventana tiene tres pestañas:

- **{ui.uiTemplates.tabBuiltin}**: los aspectos que vienen con NovelWorks: **{ui.uiTemplates.look.classic}**, **{ui.uiTemplates.look.darkNight}**, **{ui.uiTemplates.look.soft}** y **{ui.uiTemplates.look.minimal}**.
- **{ui.uiTemplates.tabMineLoading}**: las plantillas que guardaste. El número de plantillas aparece junto al nombre.
- **{ui.uiTemplates.tabWorkshopSteam}**: plantillas del Steam Workshop, solo en la versión de Steam (ver más abajo).

Cada tarjeta muestra una pequeña imagen del aspecto: su color de fondo, sus botones y su cuadro de diálogo. Cuando una plantilla tiene sus propias imágenes de botón y de marco, la tarjeta muestra esas imágenes reales.

## Probar y aplicar una plantilla

1. Haz clic en una tarjeta. La vista previa de la derecha, **{ui.uiTemplates.previewLabel}**, muestra tu juego con ese aspecto: el menú de pausa sobre una línea de diálogo. Todavía no cambia nada en tu proyecto.
2. Haz clic en otras tarjetas para comparar. Mientras no eliges una, la parte inferior de la ventana dice «{tx.uiTemplates.pickOne}»
3. Haz clic en **{ui.uiTemplates.apply}**. La ventana se cierra y tu juego toma el nuevo aspecto.

**{ui.uiTemplates.cancel}** cierra la ventana sin cambiar nada.

Para volver atrás, haz clic en **{ui.topBar.undo}** o pulsa **Cmd+Z** / **Ctrl+Z**: toda la plantilla es un solo paso, así que un solo deshacer recupera tu aspecto anterior.

## Qué cambia una plantilla

- **Un aspecto de NovelWorks** cambia la fuente, los colores, el estilo de botón, el lugar, el tamaño y el color del cuadro de diálogo, y el color de fondo de la pantalla de título. No tiene imágenes, y nunca te quita las tuyas: tu aspecto con imágenes y las imágenes de tus pantallas se mantienen.
- **Una de tus propias plantillas** cambia cada parte que guarda (ver más abajo). Sus imágenes se copian en los recursos de tu proyecto. Una imagen que tu proyecto ya tiene (el mismo archivo) no se copia una segunda vez.

Después de aplicar una plantilla, puedes seguir cambiando cualquier ajuste a mano, pantalla por pantalla.

## Guardar mi aspecto como plantilla

Cuando te gusta el aspecto de tu juego, guárdalo para tus otros juegos:

1. En el modo **{ui.topBar.gameUI}**, haz clic en **{ui.uiTemplates.new}** bajo el botón **{ui.uiTemplates.open}**. También puedes hacer clic en **{ui.uiTemplates.saveCurrent}** al final de la pestaña **{ui.uiTemplates.tabMineLoading}** de la ventana Plantillas.
2. Se abre la ventana **{ui.uiTemplates.saveTitle}**. En **{ui.uiTemplates.name}**, escribe un nombre (60 caracteres como máximo). NovelWorks te propone uno a partir del título de tu juego.
3. En **{ui.uiTemplates.keeps}**, desmarca lo que no quieras guardar:
   - **{ui.uiTemplates.part.fontsColors}**: la fuente, el color del texto, el color principal y el estilo de botón;
   - **{ui.uiTemplates.part.skin}**: mira [Aspecto con imágenes](/novelworks-docs/es/game-ui/picture-skin/);
   - **{ui.uiTemplates.part.dialogue}**: su lugar, su tamaño, su fondo y los ajustes del nombre y del avatar;
   - **{ui.uiTemplates.part.title}**: su fondo y su estilo de botón;
   - **{ui.uiTemplates.part.menus}**: los colores y estilos de botón de las demás pantallas, el menú rápido y los avisos.
4. Haz clic en **{ui.uiTemplates.save}**.

![La ventana Guardar mi aspecto como plantilla: el nombre y las cinco partes que la plantilla puede guardar.](/novelworks-docs/screenshots/templates-save-my-look.png)

Las imágenes que usa la plantilla se copian en ella. Tu plantilla queda entonces en **{ui.uiTemplates.tabMineLoading}**, en todos tus proyectos.

Una plantilla nunca guarda tu historia: ni logo, ni música de título, ni líneas de créditos, ni nombres de botones.

También puedes crear una plantilla desde la pantalla de proyectos, sin abrir el proyecto: haz clic allí en **{ui.uiTemplates.new}** y elige el proyecto cuyo aspecto quieres guardar. Mira [La pantalla de proyectos y los proyectos nuevos](/novelworks-docs/es/getting-started/projects-screen/).

## Eliminar una plantilla

En **{ui.uiTemplates.tabMineLoading}**, haz clic en la pequeña cruz de una tarjeta (**{ui.uiTemplates.delete}**). NovelWorks pregunta antes: «{tx.uiTemplates.deleteMessage}»

No puedes cambiar el nombre de una plantilla. Para cambiarlo, vuelve a guardar tu aspecto con un nombre nuevo y luego elimina la antigua.

## Empezar un proyecto nuevo con un aspecto

Cuando creas un proyecto, puedes elegir un aspecto de NovelWorks o una de tus plantillas, para que el proyecto empiece con él. Mira [La pantalla de proyectos y los proyectos nuevos](/novelworks-docs/es/getting-started/projects-screen/).

## Plantillas del Workshop

El Workshop solo está en la versión de Steam de NovelWorks. En la versión de itch.io y en la demo, la pestaña **{ui.uiTemplates.tabWorkshopSteam}** aparece en gris.

En la versión de Steam, la pestaña **{ui.uiTemplates.tabWorkshopSteam}** muestra:

- **{ui.uiTemplates.newOnWorkshop}**: hasta tres de las plantillas más recientes del Workshop que aún no has añadido. Haz clic en **{ui.discover.add}** en una. Steam la descarga y luego aparece en la lista de abajo. Haz clic en su imagen para abrir su página en Steam.
- **{ui.uiTemplates.addedOnWorkshop}**: las plantillas que añadiste (a las que te suscribiste). Las pruebas y las aplicas como tus propias plantillas.
- **{ui.uiTemplates.findTemplates}** abre el Workshop en Steam, para buscar más.

Si Steam no está abierto, la pestaña lo indica. Abre Steam y haz clic en **{ui.workshop.retry}**.

### Compartir tu plantilla

En la versión de Steam, cada tarjeta de **{ui.uiTemplates.tabMineLoading}** tiene un botón para compartir (**{ui.uiTemplates.share}**). Solo comparte el aspecto de tu juego, nunca tu historia ni tus personajes.

1. Haz clic en el botón para compartir de la tarjeta.
2. Revisa el **{ui.uiTemplates.shareName}**, y escribe una **{ui.workshop.publish.description}** si quieres.
3. Elige **{ui.uiTemplates.shareVisibility}**: **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** o **{ui.workshop.visibility.private}**.
4. Haz clic en **{ui.uiTemplates.shareButton}**. Al compartir, aceptas el acuerdo del Steam Workshop.

Mira [Publicar en el Steam Workshop](/novelworks-docs/es/publish/steam-workshop/) para saber cómo funciona el Workshop.

## Casos especiales y límites

- Una plantilla hecha con una versión más reciente de NovelWorks muestra «{tx.uiTemplates.tooNew}» y no se puede aplicar.
- Una imagen que falta en una plantilla se deja fuera: la plantilla se aplica sin ella.
- La vista previa muestra hasta 50 imágenes de una plantilla, 20 MB en total, y ninguna imagen de más de 8 MB. Una imagen que falta en la vista previa se aplica igualmente.

## Mensajes

- «{tx.uiTemplates.couldNotApply}»: el archivo de la plantilla está dañado. Tu proyecto no cambia.
- «{tx.uiTemplates.listError}»: NovelWorks no pudo leer la carpeta de tus plantillas.
- «{tx.uiTemplates.workshopNeedsSteam}»: aparece cuando apuntas a la pestaña Workshop en gris en las versiones de itch.io (versión completa y demo).
- «{tx.uiTemplates.workshopNeedsFull}»: aparece cuando apuntas a la pestaña Workshop en gris en la demo de Steam.

## Páginas relacionadas

- [Aspecto con imágenes](/novelworks-docs/es/game-ui/picture-skin/)
- [Visión general de la interfaz del juego](/novelworks-docs/es/game-ui/game-ui-editor/)
- [Biblioteca, Descubrir y Mis publicaciones](/novelworks-docs/es/publish/workshop-library/)
