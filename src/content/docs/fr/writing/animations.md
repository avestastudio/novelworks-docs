---
title: "Animations : séquences PNG et Live2D"
description: Transformez un dossier d’images PNG numérotées venues de Live2D ou de n’importe quel logiciel d’animation en une seule image animée, ou importez un GIF ou un WebP animé tel quel.
---

Un personnage animé, un feu qui vacille, une enseigne qui clignote : si votre logiciel d’animation peut enregistrer votre animation sous forme d’images, NovelWorks peut la jouer. Le bouton d’animation de l’onglet **{ui.leftPanel.assets}** transforme un dossier d’images PNG numérotées (une « séquence PNG ») en **une seule image animée**. Dans votre jeu, elle tourne en boucle, comme un GIF, et vous l’utilisez comme n’importe quelle autre image.

- La qualité reste la même : les images ne sont pas compressées une seconde fois.
- La transparence est gardée : un personnage garde un fond transparent autour de lui.
- Vous pouvez l’utiliser comme expression d’un personnage, comme décor, comme CG ou comme accessoire.

NovelWorks n’ouvre pas les fichiers de projet des logiciels d’animation (un modèle Live2D, par exemple). Vous exportez d’abord votre animation depuis ce logiciel sous forme d’images, puis vous apportez ces images dans NovelWorks.

## Exporter une séquence PNG depuis votre logiciel d’animation

Live2D Cubism Editor, Spine et la plupart des logiciels d’animation peuvent exporter une animation sous forme d’une série d’images PNG, une par image de l’animation. Chaque logiciel le fait à sa façon : cherchez « export » et « séquence PNG » (ou « séquence d’images ») dans son aide. Ce dont NovelWorks a besoin :

- **Des images PNG**, une par image de l’animation, toutes dans **un seul dossier**. Ne mettez rien d’autre dans ce dossier : chaque fichier PNG qu’il contient devient une image de l’animation.
- **Des noms numérotés**, comme `frame_001.png`, `frame_002.png`… NovelWorks les joue dans l’ordre de leurs numéros : `frame_2` passe donc avant `frame_10`.
- **La même taille et le même format pour chaque image.** Exportez-les toutes en une fois, avec les mêmes réglages.
- **Un fond transparent** si l’animation passe par-dessus autre chose, comme un personnage sur un décor.
- Notez la vitesse de votre animation (le nombre d’images par seconde). NovelWorks vous la demande.

Votre logiciel peut aussi exporter une vidéo. Une vidéo peut aussi servir d’expression à un personnage, en WebM à fond transparent : voir [Cinématiques et personnages en vidéo](/novelworks-docs/fr/writing/cinematics-and-video/).

## Importer l’animation

1. Ouvrez l’onglet **{ui.leftPanel.assets}**, à gauche.
2. Cliquez sur le petit bouton en forme de clap à côté de **{ui.assetsTab.import}**. Son info-bulle indique « {tx.assetsTab.importAnimationHelp} ».
3. Choisissez quoi importer :
   - **Sur Mac**, choisissez le dossier d’images.
   - **Sous Windows**, choisissez **une des images** du dossier. NovelWorks prend tout le dossier quand le nom de l’image se termine par un numéro et qu’un autre PNG du dossier porte le même nom avec un autre numéro (`Breathing_001.png`, `Breathing_002.png`).
4. Une fenêtre montre le nom du dossier, le nombre d’images et leur taille, et demande à quelle vitesse jouer l’animation. Cliquez sur la vitesse réglée dans votre logiciel d’animation : **24**, **30** ou **60** images par seconde. 30 est le choix habituel. **{ui.animationImport.cancel}** s’arrête là.
5. L’éditeur affiche « {tx.animationImport.preparing} » pendant qu’il crée l’image animée. Cela peut prendre un petit moment pour une longue animation. Une seule animation est créée à la fois.
6. La fenêtre d’importation habituelle s’ouvre, avec le type réglé sur **{ui.assetTypes.characterSprite}**. Vérifiez le nom et le type (changez-le en **{ui.assetTypes.background}** ou **{ui.assetTypes.prop}** si vous le souhaitez), puis confirmez. Voir [Ressources](/novelworks-docs/fr/writing/assets/).

![La fenêtre qui demande à quelle vitesse jouer l’animation, avec les trois vitesses.](/novelworks-docs/screenshots/animation-import-speed.png)

La nouvelle image prend le nom du dossier. C’est un fichier PNG animé qui tourne en boucle sans fin.

## Utiliser l’animation

L’animation est maintenant une image de votre projet, comme les autres :

- **Comme expression** : ajoutez-la à un personnage avec **{ui.characterInspector.addExpression}**. Voir [Personnages et expressions](/novelworks-docs/fr/writing/characters/).
- **Comme décor** : choisissez-la dans le sélecteur de décor d’un moment. Voir [Mettre en scène une scène](/novelworks-docs/fr/writing/staging/).
- **Comme accessoire** d’un moment d’exploration. Voir [Exploration](/novelworks-docs/fr/features/exploration/).

## Fichiers GIF, WebP et PNG animés

Vous n’avez pas besoin du bouton d’animation pour les fichiers déjà animés. Les **fichiers GIF, WebP et PNG animés** sont importés tels quels, avec **{ui.assetsTab.import}** ou en les déposant sur la fenêtre. Ils bougent dans le jeu.

Si vous choisissez un de ces fichiers avec le bouton d’animation, NovelWorks l’importe aussi tel quel. Un PNG qui ne fait pas partie d’une séquence numérotée est importé comme une seule image.

## Limites

- Au moins **2 images**, et au plus **1 000**.
- Au plus **50 Mo** pour toutes les images ensemble, et pour l’image animée.
- Seules des images PNG peuvent former une séquence. Les fichiers dont le nom commence par un point sont ignorés.
- L’animation tourne toujours en boucle. Elle n’a pas de son.

## Messages

| Message | Ce qu’il faut faire |
|---|---|
| « {tx.animationImport.tooFewFrames} » | Choisissez un dossier qui contient au moins 2 images PNG aux noms numérotés. |
| « {tx.animationImport.differentFrames} » | Exportez de nouveau toutes les images en une fois, avec la même taille et les mêmes réglages. |
| Un message indiquant qu’une image « ne peut pas être lue comme une image PNG », avec son nom. | Ce fichier est abîmé, ou ce n’est pas un vrai PNG, ou c’est déjà un PNG animé. Exportez-le de nouveau, ou retirez-le du dossier. |
| « {tx.animationImport.unreadableAny} » | Comme ci-dessus, pour une image que NovelWorks n’a pas pu nommer. |
| « {tx.animationImport.tooBig} » | Exportez l’animation plus petite (moins de pixels) ou plus courte (moins d’images). |

## Voir aussi

- [Ressources](/novelworks-docs/fr/writing/assets/)
- [Cinématiques et personnages en vidéo](/novelworks-docs/fr/writing/cinematics-and-video/)
- [Ambiance et décors animés](/novelworks-docs/fr/writing/ambience-and-animated-backgrounds/)
