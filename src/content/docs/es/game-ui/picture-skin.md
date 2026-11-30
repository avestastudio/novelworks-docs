---
title: "Aspecto con imágenes"
description: Usa tus propias imágenes para los botones y los marcos de tu juego, y dale una imagen de fondo a las pantallas de menú.
---

El aspecto con imágenes te permite dibujar los botones y los marcos de tu juego con tus propias imágenes, en lugar de colores lisos. Lo configuras una vez, y todas las pantallas lo usan. Después, cada pantalla puede mantenerlo, usar sus propias imágenes o volver a sus colores.

## Configurar el aspecto con imágenes

1. En el modo **{ui.topBar.gameUI}**, haz clic en **{ui.gameUI.fontsColors}** en la lista de pantallas.
2. Busca la sección **{ui.gameUIInspector.skinTitle}**.
3. En **{ui.gameUIInspector.skinButton}**, haz clic en **{ui.gameUIInspector.choose_c7f937}** y elige una imagen del tipo {ui.assetTypes.uI}, o importa una nueva (recibe ese tipo).
4. En **{ui.gameUIInspector.skinPanel}**, haz lo mismo para los marcos.

![La sección Aspecto con imágenes de Fuentes y colores, con una imagen de botón y una imagen de marco, y la vista previa que las usa.](/novelworks-docs/screenshots/picture-skin-fonts-colors.png)

- **La imagen de los botones** la usan los botones de los menús, las elecciones, el menú rápido, la pantalla de título y las demás pantallas.
- **La imagen de los marcos** la usan los menús, las ranuras de guardado, los avisos y el cuadro de diálogo cuando usa un color.

Sin imagen, los botones usan su estilo y sus colores, y los marcos usan sus colores, como antes.

### El botón bajo el puntero

Cuando eliges una imagen de botón, aparece un segundo campo: **{ui.gameUIInspector.skinButtonHover}**. Es opcional. Elige aquí una segunda imagen, por ejemplo una versión más clara del botón. El juego la muestra cuando el puntero está sobre un botón, y cuando un jugador llega al botón con el teclado. Sin ella, el botón mantiene la misma imagen.

### Esquinas que mantienen su tamaño

Los botones y los marcos tienen muchos tamaños. Para que tu imagen no se vea aplastada, deja activado **{ui.gameUIInspector.skinKeepCorners}** (está activado por defecto): las esquinas mantienen su tamaño, y solo se estiran los bordes y el centro.

- **{ui.gameUIInspector.skinCornerSize}**: qué parte de tu imagen cuenta como esquina, de 1 a 50 % de la imagen (25 % por defecto). Ajústalo para que cada esquina contenga todo tu adorno o tu borde redondeado.
- Si desactivas el interruptor, toda la imagen se estira al tamaño de cada botón o marco.

Lo que mejor funciona es una imagen con el centro liso y las esquinas decoradas. Las partes transparentes de la imagen siguen siendo transparentes.

## Cada pantalla: sus propias imágenes o sus colores

Las pantallas con botones o marcos tienen una opción **{ui.gameUIInspector.skinChoiceButtons}**, y algunas una opción **{ui.gameUIInspector.skinChoiceFrame}**. Cada una tiene tres opciones:

- **{ui.gameUIInspector.skinGeneral}** (por defecto): la imagen elegida en **{ui.gameUI.fontsColors}**. Si aún no hay ninguna, la pantalla usa sus colores.
- **{ui.gameUIInspector.skinOwn}**: una imagen solo para esta pantalla. Elígela en los campos que aparecen. Funcionan como los de **{ui.gameUI.fontsColors}**: una imagen bajo el puntero para los botones, y los ajustes de las esquinas.

- **{ui.gameUIInspector.skinNone}**: ninguna imagen en esta pantalla. Usa los colores definidos más abajo.

| Pantalla | Botones | Marco |
|---|---|---|
| {ui.gameUI.titleScreen} | sí | |
| {ui.gameUI.choices} | sí | |
| {ui.gameUI.pauseMenu} | sí | sí |
| {ui.gameUI.saveLoad} | sí | sí (las ranuras) |
| {ui.gameUI.history} | sí | |
| {ui.gameUI.options} | sí | |
| {ui.quickMenu.title} | sí | |
| {ui.gameUI.inventory} | sí | sí |
| {ui.gameUI.mapButton} | sí | |
| {ui.gameUI.notices} | | sí |
| {ui.gameUI.contentWarning} | sí | |
| {ui.gameUI.credits} | sí | |
| {ui.gameUI.chapters} | sí | |

Si eliges **{ui.gameUIInspector.skinOwn}** pero aún no eliges una imagen, la pantalla no cambia.

![La pantalla Menú de pausa: sus botones y su marco usan el aspecto general, y el panel derecho muestra las tres opciones.](/novelworks-docs/screenshots/picture-skin-pause-menu.png)

### El cuadro de diálogo

Cuando el cuadro de diálogo usa un fondo de tipo **{ui.gameUIInspector.color}** y **{ui.gameUI.fontsColors}** tiene una imagen de marco, el cuadro usa esa imagen de marco. Su sección de fondo ofrece entonces **{ui.gameUIInspector.skinGeneral}** o **{ui.gameUIInspector.skinNone}**. Cuando el cuadro usa su propia **{ui.gameUIInspector.image}**, esa imagen tiene prioridad. Mira [Cuadro de diálogo](/novelworks-docs/es/game-ui/dialogue-box/).

## Una imagen de fondo para las pantallas de menú

Estas pantallas pueden tener una **{ui.gameUIInspector.skinBackground}**: {ui.gameUI.saveLoad}, {ui.gameUI.history}, {ui.gameUI.options}, {ui.gameUI.theEnd}, {ui.gameUI.contentWarning}, {ui.gameUI.credits} y {ui.gameUI.chapters}.

Elige un fondo o una imagen de interfaz. Cubre toda la pantalla, por encima del color de fondo y por debajo de los botones y el texto. Si la imagen no tiene la forma de la pantalla, sus bordes se recortan. Sin imagen, la pantalla muestra su color de fondo.

La pantalla de título tiene su propio ajuste de fondo. Mira [Pantalla de título](/novelworks-docs/es/game-ui/title-screen/).

## Casos especiales y límites

- **Los proyectos antiguos** se ven exactamente igual: un proyecto sin aspecto con imágenes conserva sus colores en todas partes.
- **Alto contraste.** Un jugador que activa {rt.optionsScreen.highContrast} en las opciones del juego no ve las imágenes del aspecto ni las imágenes de fondo: los botones y los marcos reciben en su lugar un contorno blanco, para que todo se siga viendo bien. Mira [Opciones y accesibilidad](/novelworks-docs/es/player/options-and-accessibility/).
- **Borrar una imagen.** Si borras una imagen que usa el aspecto, se quita. Una pantalla que la tenía como imagen propia vuelve a seguir el aspecto general.
- **Exportación.** Las imágenes del aspecto y las imágenes de fondo van en tu juego exportado.
- **Plantillas.** Una plantilla puede guardar tu aspecto con imágenes y tus imágenes de fondo, con las propias imágenes. Mira [Plantillas](/novelworks-docs/es/game-ui/templates/).

## Páginas relacionadas

- [Fuentes y colores](/novelworks-docs/es/game-ui/fonts-and-colors/)
- [Visión general de la interfaz del juego](/novelworks-docs/es/game-ui/game-ui-editor/)
- [Plantillas](/novelworks-docs/es/game-ui/templates/)
