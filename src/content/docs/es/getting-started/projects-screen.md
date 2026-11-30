---
title: La pantalla de proyectos y los proyectos nuevos
description: Abre, busca y crea proyectos, y qué contiene la carpeta de un proyecto.
---

La **pantalla de proyectos** es lo primero que ves cuando arranca NovelWorks, y el lugar al que vuelves con la flecha atrás de la barra superior.

## La lista de proyectos

La lista muestra tus **proyectos recientes**, los más nuevos primero, hasta 30. Cada fila muestra:

- una imagen: la última pantalla de juego guardada, o el primer fondo, o el logotipo de NovelWorks si el proyecto aún no tiene imágenes;
- el nombre del proyecto y la carpeta en la que está;
- cuándo lo abriste por última vez.

Haz clic en una fila para abrir el proyecto.

Encima de la lista:

- **{ui.projectHub.open}** abre una carpeta de proyecto de tu ordenador. El atajo es **Cmd+O** en Mac y **Ctrl+O** en Windows.
- **{ui.projectHub.newProject}** empieza un proyecto nuevo (**Cmd+N** / **Ctrl+N**).
- **{ui.uiTemplates.new}** guarda el aspecto de uno de tus proyectos como plantilla, para todos tus proyectos. Aparece en cuanto tienes al menos un proyecto. Tú eliges el proyecto; no se abre ni se cambia. Mira [Plantillas](/novelworks-docs/es/game-ui/templates/).
- El cuadro de búsqueda (**{ui.projectHub.searchProjects}**) filtra por nombre o carpeta. **Esc** lo borra y la flecha abajo salta al primer resultado.

El botón **…** de una fila (o un clic derecho sobre ella) abre un menú:

- **{ui.projectHub.open_ed077f}**;
- **{ui.projectHub.showInFinder}** en Mac, **{ui.projectHub.showInExplorer}** en Windows;
- en las versiones de Steam, **{ui.workshop.menu.publish}**: abre la ventana de publicación para la versión guardada del proyecto, sin abrir el proyecto. No se envía nada hasta que rellenas la ventana y confirmas. En la demo de Steam, indica que publicar está en la versión completa. El elemento aparece en gris cuando no se encuentra la carpeta del proyecto. Mira [Publicar en el Steam Workshop](/novelworks-docs/es/publish/steam-workshop/);
- **{ui.projectHub.removeFromList}**: quita el proyecto solo de esta lista.

Si moviste o borraste la carpeta de un proyecto, su fila se pone gris y dice **{ui.projectHub.folderNotFound}**. Haz clic en **{ui.projectHub.locate}** y elige el nuevo lugar de la carpeta.

En el lado izquierdo de la pantalla también están **{ui.projectHub.reportABug}**, el número de versión y, en la versión completa de itch.io antes de activarla, **{ui.projectHub.activateNovelWorks}**.

## La Biblioteca (versión de Steam)

En la versión de Steam, la columna izquierda tiene una segunda sección bajo **{ui.projectHub.projects}**: la **{ui.library.title}**. Un número a su lado cuenta los nuevos elementos del Workshop publicados desde la última vez que miraste. La Biblioteca tiene tres pestañas:

- **{ui.discover.tab}**: las historias y plantillas más recientes del Steam Workshop, para añadirlas con un clic;
- **{ui.library.mineTab}**: las historias que añadiste, que lees en su propia ventana, solo para leer, y las plantillas que añadiste;
- **{ui.myPublications.tab}**: todo lo que publicaste, con un botón **{ui.myPublications.edit}** para cada elemento.

Mira [Biblioteca, Descubrir y Mis publicaciones](/novelworks-docs/es/publish/workshop-library/). En la demo de Steam, la Biblioteca solo indica que está en la versión completa. La versión de itch.io no tiene Biblioteca.

## Crea un proyecto nuevo

Haz clic en **{ui.projectHub.newProject}**.

![La ventana Nuevo proyecto: los estilos para elegir a la izquierda, con tus propias plantillas debajo, las funciones, y el nombre y la ubicación del proyecto a la derecha.](/novelworks-docs/screenshots/new-project-look.png)

1. Escribe el **{ui.newProjectScreen.projectName}**. NovelWorks quita los caracteres que un nombre de carpeta no puede contener (`/ \ : * ? " < > |`) y te avisa si el nombre está vacío o ya existe.
2. Comprueba la **{ui.newProjectScreen.location}**. Empieza en el último lugar que usaste, o en Documentos → NovelWorks. Haz clic en **{ui.newProjectScreen.browse}** para elegir otro lugar. La línea **{ui.newProjectScreen.willBeCreatedIn}** muestra la carpeta final.
3. Elige un **{ui.newProjectScreen.look}**: el estilo de los menús y del cuadro de diálogo. Elige uno de los estilos de NovelWorks ({ui.uiTemplates.look.classic}, {ui.uiTemplates.look.darkNight}, {ui.uiTemplates.look.soft} o {ui.uiTemplates.look.minimal}) o, en **{ui.uiTemplates.tabMineLoading}**, una de las plantillas que guardaste. Al principio está seleccionado el estilo **{ui.uiTemplates.look.classic}**. Con una de tus plantillas, sus imágenes se copian en la carpeta `assets` del nuevo proyecto. Puedes cambiar el estilo más tarde en Interfaz del juego. Mira [Plantillas](/novelworks-docs/es/game-ui/templates/). Si una plantilla guardada no se puede leer, NovelWorks dice «{tx.native.ipc.lookNotUsable}» y no crea nada.
4. Si quieres, marca las **{ui.newProjectScreen.features}** que necesita tu juego: **{ui.shared.features.inventory}** y **{ui.shared.features.map}**. Todas están desactivadas por defecto y puedes activarlas o desactivarlas más tarde sin perder nada.
5. Haz clic en **{ui.newProjectScreen.createProject}** (o pulsa **Intro**). **Esc** cancela.

NovelWorks crea la carpeta, con un archivo `project.json` y una carpeta `assets` (vacía, salvo si el estilo que elegiste trae imágenes), y abre el proyecto con una escena, «{tx.shared.project.firstScene}», que contiene una línea de diálogo vacía. Una carpeta `backups` aparece la primera vez que se hace una copia de seguridad.

## Qué hay en la carpeta de un proyecto

- `project.json`: toda tu historia, en un solo archivo.
- `assets`: las imágenes, los vídeos y los sonidos que importaste.
- `backups`: versiones anteriores de `project.json` (consulta [Guardar, copias de seguridad y deshacer](/novelworks-docs/es/getting-started/saving-and-undo/)).

Para copiar un proyecto a otro ordenador, copia la carpeta entera. Después puedes abrirlo con **{ui.projectHub.open}**.

## Proyectos más antiguos y más nuevos

- Un proyecto hecho con una versión **anterior** de NovelWorks se abre con normalidad. Antes de actualizarlo, NovelWorks guarda en `backups` una copia exacta del original y muestra una barra con **{ui.store.showCopy}**. No se cambia nada en el disco hasta que guardes.
- Un proyecto guardado con una versión **más nueva** de NovelWorks no se puede abrir. Actualiza primero NovelWorks.
