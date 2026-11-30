---
title: "Cinématiques et personnages en vidéo"
description: Jouez une vidéo en plein écran avec son son au milieu de votre histoire, et donnez à un personnage une expression faite de vidéo.
---

Une vidéo peut jouer deux rôles dans votre jeu :

- une {ui.moments.cinematic} : une vidéo en plein écran avec son son, comme une ouverture, un retour en arrière ou une scène forte. Quand elle se termine, l’histoire continue toute seule ;
- une **expression de personnage** : une courte vidéo qui tourne en boucle, comme un personnage qui respire et cligne des yeux. C’est une vidéo WebM à fond transparent.

Les vidéos peuvent aussi servir de [décors animés](/novelworks-docs/fr/writing/ambience-and-animated-backgrounds/).

## Ajouter une cinématique

Une cinématique est une sorte de moment, comme une ligne de dialogue ou un choix.

1. Sélectionnez le moment après lequel la vidéo doit se jouer.
2. Dans l’en-tête de la chronologie, au-dessus des cartes, cliquez sur **{ui.timeline.addOther}**, puis sur **{ui.moments.cinematic}**. Le nouveau moment est ajouté après celui qui est sélectionné.
3. L’écran du jeu indique « {tx.cinematic.noVideoYet} ». Cliquez sur **{ui.cinematic.choose}**.
4. Prenez une vidéo de votre projet, ou importez-en une nouvelle depuis le sélecteur. Une vidéo importée ici devient une **{ui.assetTypes.cG}**. Le sélecteur montre les vidéos de type **{ui.assetTypes.background}** et **{ui.assetTypes.cG}**.

Les réglages sont dans l’onglet **{ui.inspectorTabs.text}** du panneau de droite. Dans l’éditeur, l’écran du jeu montre la première image de la vidéo avec un signe de lecture. La carte de la chronologie montre le nom de la vidéo.

![Les réglages d’une cinématique dans l’onglet Texte : la vidéo, son volume, la musique, la possibilité de la passer et l’enchaînement.](/novelworks-docs/screenshots/cinematic-settings.png)

## Les réglages d’une cinématique

| Réglage | Ce qu’il fait | Pour une nouvelle cinématique |
|---|---|---|
| La vidéo, avec **{ui.cinematic.change}** | La vidéo qui se joue. {tx.cinematic.formats} | aucune |
| {ui.cinematic.volume} | La force du son de la vidéo, de 0 à 100 %. | 100 % |
| {ui.cinematic.stopMusic} | La musique du jeu se tait pendant la vidéo. Elle revient au moment suivant. | activé |
| {ui.cinematic.skippable} | Les joueurs peuvent passer la vidéo avant la fin. Désactivez-le pour une vidéo qu’ils doivent regarder jusqu’au bout. | activé |
| {ui.cinematic.transition} | **{ui.cinematic.fade}** : la vidéo arrive et repart en passant par le noir. **{ui.cinematic.cut}** : pas de fondu. | {ui.cinematic.fade} |

## Ce que voient les joueurs

- La vidéo remplit l’écran sur un fond noir, avec une fine barre qui montre où en est la lecture. Toute la vidéo reste visible : si sa forme diffère de celle de votre jeu, des bandes noires l’entourent.
- La vidéo commence toujours au début. Quand elle se termine, l’histoire continue avec le moment suivant, sans clic.
- Si les joueurs peuvent la passer, un bouton **{rt.game.skipCinematic}** s’affiche. Ils peuvent aussi cliquer, ou appuyer sur **Échap**, **Espace** ou **Entrée**.

- Le son de la vidéo suit le volume **{rt.optionsScreen.musicVolume}** des options du jeu, multiplié par le volume que vous avez choisi.
- Le menu rapide, et les boutons Inventaire et Carte, sont masqués pendant une cinématique.
- Sur une cinématique que les joueurs ne peuvent pas passer, **Échap** ouvre le menu pause, qui met la vidéo en pause. Si la vidéo s’est terminée derrière le menu pause, l’histoire continue quand les joueurs reviennent.
- En mode **{rt.game.auto}**, le jeu attend la fin de la vidéo. En mode **{rt.game.skip}**, une cinématique que les joueurs peuvent passer est passée ; **{rt.game.skip}** s’arrête sur une cinématique qu’ils ne peuvent pas passer.
- Dans un navigateur web, le son n’est pas autorisé avant le premier clic ou la première touche du joueur. Si une cinématique vient avant, elle se joue sans son plutôt que pas du tout.

**{ui.topBar.play}** dans l’éditeur joue les cinématiques comme vos joueurs les verront. Voir [Jouer, Jouer à partir d’ici, Tester la carte](/novelworks-docs/fr/testing/play/).

![Une cinématique en cours dans le mode Jouer : la vidéo remplit l’écran, avec le bouton Passer en bas à droite.](/novelworks-docs/screenshots/cinematic-playing.png)

## Une cinématique sans vidéo

Une cinématique sans vidéo, ou dont la vidéo a été supprimée de votre projet, est passée : le jeu va directement au moment suivant. L’éditeur vous prévient avec « {tx.shared.problems.pickCinematicVideo} » ou « {tx.shared.problems.cinematicVideoDeleted} ». Voir [Problèmes](/novelworks-docs/fr/testing/problems/).

Si vous supprimez une vidéo, les cinématiques qui l’utilisaient se retrouvent sans vidéo.

## En mode Script

Une cinématique s’affiche comme une ligne `cinematic : ` suivie du nom de sa vidéo. Vous ne pouvez pas la modifier dans le texte : changez sa vidéo et ses réglages dans le panneau de droite. Voir [Mode Script](/novelworks-docs/fr/writing/script-mode/).

## Dans le jeu exporté

La vidéo de chaque cinématique va dans le dossier `assets` de votre jeu exporté, telle quelle, sans compression. Un jeu web avec de grosses vidéos met plus de temps à charger : NovelWorks vous prévient quand vous importez plus de 40 Mo de vidéo d’un coup. Voir [Export web](/novelworks-docs/fr/publish/web-export/).

## Personnages en vidéo

L’expression d’un personnage peut être une vidéo au lieu d’une image. C’est la façon d’utiliser une animation Live2D, ou toute animation que votre logiciel exporte en vidéo.

La vidéo doit être un **WebM à fond transparent** (avec un « canal alpha »). Seul un WebM peut garder l’espace transparent autour du personnage.

1. Exportez votre animation depuis votre logiciel d’animation en vidéo WebM avec transparence. Chaque logiciel le fait à sa façon : voir son aide.
2. Dans l’onglet **{ui.leftPanel.characters}**, sélectionnez le personnage et cliquez sur **{ui.characterInspector.addExpression}**, ou cliquez sur l’image d’une expression pour la remplacer (son info-bulle indique **{ui.characterInspector.changeImage}**).
3. Prenez la vidéo, ou importez-la depuis le sélecteur. Vous pouvez aussi l’importer avec **{ui.assetsTab.import}** et régler son type sur **{ui.assetTypes.characterSprite}**.

Dans le jeu, une expression en vidéo tourne en boucle sans son, comme une image animée. Dans l’éditeur, elle montre sa première image.

Les vêtements ne peuvent pas aller sur une expression en vidéo. La garde-robe l’indique : « {tx.wardrobe.videoNoClothes} » Voir [Tenues et garde-robe](/novelworks-docs/fr/writing/outfits/).

### Les vidéos MP4 sont refusées pour les personnages

Une vidéo MP4 ne peut pas être l’expression d’un personnage. Si vous en choisissez une, NovelWorks affiche une fenêtre intitulée « {tx.video.mp4CharacterTitle} », qui explique :

- « {tx.video.mp4CharacterWhy} »
- « {tx.video.mp4CharacterHow} »
- « {tx.video.mp4CharacterElsewhere} »

Cliquez sur **{ui.video.understood}**, puis exportez de nouveau la vidéo en WebM avec transparence, ou utilisez un GIF ou un WebP animé. Vous pouvez aussi transformer votre animation en image animée : voir [Animations : séquences PNG et Live2D](/novelworks-docs/fr/writing/animations/).

## Formats vidéo

| Usage | Formats |
|---|---|
| Cinématique | MP4 ou WebM |
| Décor ou CG | MP4 ou WebM (en boucle, sans son) |
| Expression de personnage | WebM à fond transparent seulement |

Les vidéos ne sont jamais refusées à cause de leur taille.

## Voir aussi

- [Animations : séquences PNG et Live2D](/novelworks-docs/fr/writing/animations/)
- [Personnages et expressions](/novelworks-docs/fr/writing/characters/)
- [Moments et dialogues](/novelworks-docs/fr/writing/moments-and-dialogue/)
- [Ressources](/novelworks-docs/fr/writing/assets/)
