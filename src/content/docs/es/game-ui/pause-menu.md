---
title: Menú de pausa
description: El menú que los jugadores abren durante el juego, con clic derecho o con Esc.
---

El **{ui.gameUI.pauseMenu}** se «abre con clic derecho o con Esc». En una pantalla táctil, el anfitrión del juego ofrece una forma de abrirlo.

## Qué puedes cambiar

- **{ui.gameUIInspector.buttonStyle}**: «{tx.gameUIInspector.sameAsFontsColors}» por defecto.
- **{ui.gameUIInspector.panelColor}**: «{tx.gameUIInspector.sameAsTheDialogueBox}» por defecto.
- **{ui.gameUIInspector.textColor}**: «{tx.gameUIInspector.sameAsTheTextColor}» por defecto.
- **{ui.gameUIInspector.skinChoiceButtons}**: por defecto, la imagen de botón elegida en {ui.gameUI.fontsColors}, si la hay. Puedes darle a esta pantalla su propia imagen, o mantener sus colores. Consulta [Aspecto con imágenes](/novelworks-docs/es/game-ui/picture-skin/).
- **{ui.gameUIInspector.skinChoiceFrame}**: la misma opción para el panel. Consulta [Aspecto con imágenes](/novelworks-docs/es/game-ui/picture-skin/).

## Los botones

No se pueden editar aquí, y siguen el idioma del juego:

- **{rt.game.resume}**;
- **{rt.game.save}**, **{rt.game.load}**, **{rt.game.quickSave}** (F5) y **{rt.game.quickLoad}** (F9): solo cuando se puede guardar. **{rt.game.quickLoad}** además espera a que exista un guardado rápido;
- el botón de Inventario (con la etiqueta «{rt.theme.inventory}» salvo que la cambies en la [pantalla de Inventario](/novelworks-docs/es/game-ui/inventory-ui/)), cuando la función Inventario está activada;
- **{rt.game.history}** (H);
- **{rt.game.options}**;
- el botón del Mapa (con la etiqueta «{rt.theme.map}» salvo que la cambies en la [pantalla del botón del mapa](/novelworks-docs/es/game-ui/map-button/)), cuando el mapa se puede abrir en ese momento (siempre, o después de que la historia lo muestre por primera vez);
- **{rt.game.backToTitle}**.

El título del panel es «{tx.game.paused}».
