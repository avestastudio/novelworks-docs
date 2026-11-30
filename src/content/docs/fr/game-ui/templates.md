---
title: "Modèles : toute une apparence en un clic"
description: Donnez à votre jeu toute une apparence en un clic, et gardez votre propre apparence comme modèle pour tous vos projets.
---

Un modèle est toute une apparence pour votre jeu : les polices, les couleurs, la boîte de dialogue, l’écran-titre, les menus et leurs images. Vous l’appliquez en un clic, et vous pouvez garder votre propre apparence comme modèle pour la réutiliser dans vos autres projets.

Un modèle ne change que l’apparence. Votre histoire, vos personnages et vos décors restent comme ils sont.

## Ouvrir la fenêtre Modèles

Dans le mode **{ui.topBar.gameUI}**, cliquez sur **{ui.uiTemplates.open}** en haut de la liste des écrans, à gauche.

![La fenêtre Modèles : les cartes des modèles à gauche, et à droite l’aperçu de votre jeu avec le modèle choisi.](/novelworks-docs/screenshots/templates-window.png)

La fenêtre a trois onglets :

- **{ui.uiTemplates.tabBuiltin}** : les looks fournis avec NovelWorks : **{ui.uiTemplates.look.classic}**, **{ui.uiTemplates.look.darkNight}**, **{ui.uiTemplates.look.soft}** et **{ui.uiTemplates.look.minimal}**.
- **{ui.uiTemplates.tabMineLoading}** : les modèles que vous avez enregistrés. Leur nombre s’affiche à côté du nom.
- **{ui.uiTemplates.tabWorkshopSteam}** : des modèles du Steam Workshop, dans la version Steam seulement (voir plus bas).

Chaque carte montre une petite image du look : sa couleur de fond, ses boutons et sa boîte de dialogue. Quand un modèle a ses propres images de boutons et de cadres, la carte montre ces vraies images.

## Essayer et appliquer un modèle

1. Cliquez sur une carte. L’aperçu à droite, **{ui.uiTemplates.previewLabel}**, montre votre jeu avec ce look : le menu pause par-dessus une ligne de dialogue. Rien n’est encore changé dans votre projet.
2. Cliquez sur d’autres cartes pour comparer. Tant que vous n’en avez pas choisi une, le bas de la fenêtre indique « {tx.uiTemplates.pickOne} »
3. Cliquez sur **{ui.uiTemplates.apply}**. La fenêtre se ferme et votre jeu prend le nouveau look.

**{ui.uiTemplates.cancel}** ferme la fenêtre sans rien changer.

Pour revenir en arrière, cliquez sur **{ui.topBar.undo}** ou appuyez sur **Cmd+Z** / **Ctrl+Z** : tout le modèle compte pour une seule étape, donc une seule annulation remet votre look précédent.

## Ce que change un modèle

- **Un look de NovelWorks** change la police, les couleurs, le style des boutons, la place, la taille et la couleur de la boîte de dialogue, et la couleur de fond de l’écran-titre. Il n’a pas d’images, et il ne retire jamais les vôtres : votre habillage en images et les images de vos écrans restent.
- **Un de vos propres modèles** change chaque partie qu’il garde (voir plus bas). Ses images sont copiées dans les ressources de votre projet. Une image que votre projet a déjà (le même fichier) n’est pas copiée une seconde fois.

Après avoir appliqué un modèle, vous pouvez toujours changer n’importe quel réglage à la main, écran par écran.

## Enregistrer mon look comme modèle

Quand le look de votre jeu vous plaît, gardez-le pour vos autres jeux :

1. Dans le mode **{ui.topBar.gameUI}**, cliquez sur **{ui.uiTemplates.new}** sous le bouton **{ui.uiTemplates.open}**. Vous pouvez aussi cliquer sur **{ui.uiTemplates.saveCurrent}** à la fin de l’onglet **{ui.uiTemplates.tabMineLoading}** de la fenêtre Modèles.
2. La fenêtre **{ui.uiTemplates.saveTitle}** s’ouvre. Sous **{ui.uiTemplates.name}**, tapez un nom (60 caractères au plus). NovelWorks en propose un à partir du titre de votre jeu.
3. Sous **{ui.uiTemplates.keeps}**, décochez ce que vous ne voulez pas garder :
   - **{ui.uiTemplates.part.fontsColors}** : la police, la couleur du texte, la couleur principale et le style des boutons ;
   - **{ui.uiTemplates.part.skin}** : voir [Habillage en images](/novelworks-docs/fr/game-ui/picture-skin/) ;
   - **{ui.uiTemplates.part.dialogue}** : ses réglages de place, de taille, de fond, de nom et d’avatar ;
   - **{ui.uiTemplates.part.title}** : son fond et son style de boutons ;
   - **{ui.uiTemplates.part.menus}** : les couleurs et les styles de boutons des autres écrans, du menu rapide et des notifications.
4. Cliquez sur **{ui.uiTemplates.save}**.

![La fenêtre Enregistrer mon look comme modèle : le nom, et les cinq parties que le modèle peut garder.](/novelworks-docs/screenshots/templates-save-my-look.png)

Les images utilisées par le modèle y sont copiées. Votre modèle se trouve ensuite dans **{ui.uiTemplates.tabMineLoading}**, dans tous vos projets.

Un modèle ne garde jamais votre histoire : pas de logo, pas de musique de l’écran-titre, pas de lignes de crédits, pas de noms de boutons.

Vous pouvez aussi créer un modèle depuis l’écran des projets, sans ouvrir le projet : cliquez sur **{ui.uiTemplates.new}** à cet endroit, puis choisissez le projet dont vous voulez garder le look. Voir [L’écran des projets](/novelworks-docs/fr/getting-started/projects-screen/).

## Supprimer un modèle

Dans **{ui.uiTemplates.tabMineLoading}**, cliquez sur la petite croix d’une carte (**{ui.uiTemplates.delete}**). NovelWorks demande d’abord : « {tx.uiTemplates.deleteMessage} »

Vous ne pouvez pas renommer un modèle. Pour changer son nom, enregistrez de nouveau votre look sous un nouveau nom, puis supprimez l’ancien.

## Commencer un nouveau projet avec un look

Quand vous créez un projet, vous pouvez choisir un look de NovelWorks ou un de vos modèles : le projet démarre alors avec. Voir [L’écran des projets](/novelworks-docs/fr/getting-started/projects-screen/).

## Les modèles du Workshop

Le Workshop n’existe que dans la version Steam de NovelWorks. Dans la version itch.io et dans la démo, l’onglet **{ui.uiTemplates.tabWorkshopSteam}** est grisé.

Dans la version Steam, l’onglet **{ui.uiTemplates.tabWorkshopSteam}** montre :

- **{ui.uiTemplates.newOnWorkshop}** : jusqu’à trois des modèles les plus récents du Workshop que vous n’avez pas encore ajoutés. Cliquez sur **{ui.discover.add}** sur l’un d’eux. Steam le télécharge, puis il apparaît dans la liste en dessous. Cliquez sur son image pour ouvrir sa page dans Steam.
- **{ui.uiTemplates.addedOnWorkshop}** : les modèles que vous avez ajoutés (auxquels vous êtes abonné). Vous les essayez et les appliquez comme vos propres modèles.
- **{ui.uiTemplates.findTemplates}** ouvre le Workshop dans Steam, pour en chercher d’autres.

Si Steam n’est pas ouvert, l’onglet le dit. Ouvrez Steam, puis cliquez sur **{ui.workshop.retry}**.

### Partager votre modèle

Dans la version Steam, chaque carte de **{ui.uiTemplates.tabMineLoading}** a un bouton de partage (**{ui.uiTemplates.share}**). Il ne partage que le look de votre jeu, jamais votre histoire ni vos personnages.

1. Cliquez sur le bouton de partage de la carte.
2. Vérifiez le **{ui.uiTemplates.shareName}**, et écrivez une **{ui.workshop.publish.description}** si vous le souhaitez.
3. Choisissez **{ui.uiTemplates.shareVisibility}** : **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** ou **{ui.workshop.visibility.private}**.
4. Cliquez sur **{ui.uiTemplates.shareButton}**. En partageant, vous acceptez l’accord du Steam Workshop.

Voir [Publier sur le Steam Workshop](/novelworks-docs/fr/publish/steam-workshop/) pour savoir comment fonctionne le Workshop.

## Cas particuliers et limites

- Un modèle créé avec une version plus récente de NovelWorks affiche « {tx.uiTemplates.tooNew} » et ne peut pas être appliqué.
- Une image qui manque dans un modèle est laissée de côté : le modèle est appliqué sans elle.
- L’aperçu montre jusqu’à 50 images d’un modèle, 20 Mo en tout, et aucune image de plus de 8 Mo. Une image absente de l’aperçu est quand même appliquée.

## Messages

- « {tx.uiTemplates.couldNotApply} » : le fichier du modèle est abîmé. Votre projet n’est pas modifié.
- « {tx.uiTemplates.listError} » : NovelWorks n’a pas pu lire le dossier de vos modèles.
- « {tx.uiTemplates.workshopNeedsSteam} » : s’affiche quand vous pointez l’onglet Workshop grisé dans les versions itch.io (version complète et démo).
- « {tx.uiTemplates.workshopNeedsFull} » : s’affiche quand vous pointez l’onglet Workshop grisé dans la démo Steam.

## Pages liées

- [Habillage en images](/novelworks-docs/fr/game-ui/picture-skin/)
- [Aperçu de l’interface du jeu](/novelworks-docs/fr/game-ui/game-ui-editor/)
- [Bibliothèque, Découvrir et Mes publications](/novelworks-docs/fr/publish/workshop-library/)
