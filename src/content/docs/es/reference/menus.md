---
title: "Todos los menús"
description: "Cada elemento de los menús de la aplicación, con su atajo."
---

NovelWorks usa los menús nativos de tu ordenador. **Cmd** es **Ctrl** en Windows. Algunos elementos necesitan un proyecto abierto, y la mayoría de los comandos de edición se ignoran mientras juegas.

## Menú de la aplicación (solo en Mac)

**Acerca de Novelworks**, Servicios, **Ocultar Novelworks** (**Cmd+H**), **{ui.native.role.hideOthers}**, **{ui.native.role.unhide}**, **Salir de Novelworks** (**Cmd+Q**). En Windows, Salir está al final del menú Archivo, y Acerca de está en el menú Ayuda.

## Archivo

| Elemento | Atajo | Qué hace |
|---|---|---|
| {ui.native.menu.newProject} | **Cmd+N** | Abre la pantalla de nuevo proyecto. |
| {ui.native.menu.openProject} | **Cmd+O** | Abre la carpeta de un proyecto. |
| {ui.native.menu.save} | **Cmd+S** | Guarda el proyecto. |
| {ui.native.menu.restoreFromBackup} | | Vuelve a una versión anterior. Mira [Guardar, copias de seguridad y deshacer](/novelworks-docs/es/getting-started/saving-and-undo/). |
| {ui.native.menu.importScript} | | Añade un archivo de texto a tus escenas. Mira [Importar y exportar un guion](/novelworks-docs/es/writing/import-a-script/). |
| {ui.native.menu.exportScript} | | Guarda todo tu juego como un archivo de texto. |
| {ui.native.menu.exportForWeb} | **Cmd+E** | Exporta tu juego para la web. Mira [Exportación web](/novelworks-docs/es/publish/web-export/). |
| {ui.native.menu.closeProject} | **Cmd+Mayús+W** | Vuelve a la pantalla de proyectos. |

## Edición

| Elemento | Atajo |
|---|---|
| {ui.native.menu.undo} | **Cmd+Z** |
| {ui.native.menu.redo} | **Mayús+Cmd+Z** (Windows: **Ctrl+Mayús+Z**, y **Ctrl+Y** en el editor) |
| {ui.native.menu.findAndReplace} | **Cmd+F** |
| Cortar, Copiar, Pegar, Seleccionar todo | **Cmd+X**, **Cmd+C**, **Cmd+V**, **Cmd+A** |
| {ui.native.spelling.spellingLanguage} | En Windows: los idiomas de tu ordenador más inglés, u otro idioma. En Mac, macOS detecta el idioma de tu texto. Se guarda en el proyecto. |

Deshacer y Rehacer actúan sobre el proyecto, salvo en el campo de nombre de la pantalla de nuevo proyecto.

## Ver

- **{ui.native.menu.theme}**: {ui.native.menu.dark}, {ui.native.menu.light} o {ui.native.menu.system}.
- **{ui.native.menu.language}**: {ui.native.menu.languageAuto} o uno de los siete idiomas.
- **{ui.native.role.togglefullscreen}** (**Control+Cmd+F** en Mac).

Los elementos para desarrolladores (Reload, Toggle Developer Tools) solo aparecen en las versiones de desarrollo, no en la aplicación publicada.

## Ventana

Minimizar, Zoom y Traer todo al frente en Mac; Minimizar y Cerrar en Windows.

## Ayuda

| Elemento | Qué hace |
|---|---|
| {ui.menu.documentation} | Abre esta documentación en tu navegador. |
| {ui.native.menu.replayTutorial} | Repite la [visita guiada](/novelworks-docs/es/getting-started/guided-tour/). |
| {ui.native.menu.keyboardShortcuts} (**Cmd+/**) | Muestra la lista de atajos. |
| {ui.native.menu.activateNovelWorks} | Solo en la versión completa de itch.io. Mira [Instalar y activar](/novelworks-docs/es/getting-started/install-and-activate/). |
| {ui.native.menu.reportABug} | Abre el formulario de contacto. Mira [Informar de un error](/novelworks-docs/es/reference/report-a-bug/). |
| Acerca de Novelworks | Solo en Windows: la ventana Acerca de. |

## El menú Publicar (barra superior)

Este menú no está en la barra de menús: se abre desde el botón **{ui.workshop.menu.button}** de la barra superior del editor, junto a **{ui.topBar.play}**.

| Elemento | Qué hace |
|---|---|
| {ui.workshop.menu.publish} | Solo en las versiones de Steam (versión completa y demo). Publica tu historia en el Steam Workshop. Una vez publicada, el elemento dice {ui.workshop.menu.update}. En la demo de Steam, indica que publicar está en la versión completa. Mira [Publicar en el Steam Workshop](/novelworks-docs/es/publish/steam-workshop/). |
| {ui.topBar.exportZip} | Lo mismo que {ui.native.menu.file} → {ui.native.menu.exportForWeb}. Mira [Exportación web](/novelworks-docs/es/publish/web-export/). |

## Menús de la pantalla de proyectos

En la pantalla de proyectos, solo funcionan los comandos de menú de nuevo proyecto, abrir proyecto, Acerca de, atajos y Deshacer/Rehacer (para el campo de nombre).
