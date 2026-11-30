---
title: La demo gratuita
description: Qué puede y qué no puede hacer NovelWorks Demo, y cómo se relaciona con la versión completa.
---

**NovelWorks Demo** es la edición gratuita. Tienes todo el editor y el modo Jugar, así que puedes crear un juego y probarlo de principio a fin.

## El límite: los juegos exportados tienen como máximo 5 escenas

En la demo puedes exportar tu juego **si tiene 5 escenas o menos** y no supera los límites que se indican más abajo. Las escenas que cuentan son las de la pestaña **{ui.leftPanel.scenes}**. (La escena oculta propia del espacio de trabajo del mapa no cuenta.)

Si tu proyecto va más allá, **{ui.native.menu.exportForWeb}** (en el menú Archivo), o **{ui.topBar.exportZip}** (en el menú **{ui.workshop.menu.button}** de la barra superior), abre una ventana titulada **{ui.demoExportDialog.exportYourGame}**. Te dice qué supera el límite: el número de escenas y cualquier otra cosa que vaya más allá de la demo. Ofrece dos botones:

- **{ui.demoExportDialog.getTheFullVersion}** abre la página de NovelWorks donde puedes conseguir la versión completa. En la demo de Steam, este botón es **{ui.demoLimit.wishlist}**.
- **{ui.demoExportDialog.notNow}** cierra la ventana.

Las escenas, los momentos y las imágenes son ilimitados mientras editas y juegas. Borra escenas, o consigue la versión completa, para exportar un juego más largo.

## Lo que puedes añadir en la demo

La demo lo abre todo, pero no te deja añadir más que esto:

| Qué | La demo permite |
|---|---|
| Personajes | 3 |
| Atuendos por personaje | 2 |
| Efectos | 10 de los 25: dos entradas, dos salidas, dos reacciones, dos efectos de pantalla y dos transiciones |
| Partículas | 2 de las 5: lluvia y nieve |
| Planos de cámara por momento | 2 |
| Archivos de sonido | 5 |
| Variables | 5 |
| Objetos | 3 |

Cuando llegas a un límite, una ventana te lo dice, con **{ui.demoLimit.continue}** y un botón hacia la versión completa. No se pierde nada. Un efecto con un candado se puede probar en la ventana de efectos, pero no añadir a un momento.

Un proyecto que ya supera estos límites (por ejemplo, uno hecho con la versión completa) se abre con normalidad, y puedes seguir trabajando en él. No se puede exportar desde la demo hasta que quepa en ellos.

## Qué muestra un juego exportado desde la demo

Un juego exportado desde la demo lleva marcas:

- la pantalla de inicio dice **«Made with NovelWorks Demo»** en lugar del lema habitual;
- un pequeño logotipo de **NovelWorks Demo** se queda en una esquina mientras se juega.

El archivo de tu proyecto nunca cambia, y los juegos exportados desde la versión completa no llevan ninguna de las dos marcas.

## El Steam Workshop en la demo

Steam reserva el Workshop de un juego solo para ese juego, y la demo es una aplicación aparte en Steam. Por eso el Workshop está en la versión completa de Steam:

- En la demo de Steam, **{ui.workshop.menu.publish}** en el menú **{ui.workshop.menu.button}** abre una ventana titulada **{ui.workshop.demo.title}**, con **{ui.demoLimit.continue}** y **{ui.demoLimit.wishlist}**.
- La **{ui.library.title}** de la pantalla de proyectos muestra **{ui.library.demo.title}**, con **{ui.demoLimit.wishlist}**.
- La demo de itch.io no tiene ni el elemento del Workshop ni la Biblioteca.

Mira [Publicar en el Steam Workshop](/novelworks-docs/es/publish/steam-workshop/) y [Biblioteca, Descubrir y Mis publicaciones](/novelworks-docs/es/publish/workshop-library/).

## La demo y la versión completa juntas

- Las dos ediciones usan el **mismo formato de proyecto**. Un proyecto hecho en la demo se abre en la versión completa sin ningún cambio, y al revés.
- La demo se instala junto a la versión completa, así que puedes tener las dos. Tiene sus propios ajustes y su propia lista de proyectos recientes, y nunca toca la licencia de la versión completa. Su ventana y su ventana Acerca de se titulan **NovelWorks Demo**.
- Para quitar los límites y las marcas, consigue la versión completa y consulta [Instalar y activar](/novelworks-docs/es/getting-started/install-and-activate/).
