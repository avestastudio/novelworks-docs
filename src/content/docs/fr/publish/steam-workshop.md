---
title: "Publier sur le Steam Workshop"
description: "Partagez votre histoire sur le Steam Workshop depuis le menu Publier, mettez-la à jour plus tard, et ce qui se passe dans la démo et dans la version itch.io."
---

Dans la **version Steam** de NovelWorks, vous pouvez publier votre histoire sur le Steam Workshop. Les autres utilisateurs de NovelWorks sur Steam l’ajoutent alors à leur Bibliothèque et la lisent dans NovelWorks. Pour publier, Steam doit être ouvert.

Les joueurs reçoivent une version à lire seulement. La fenêtre de publication le dit ainsi : « {tx.workshop.publish.receiveText} »

## Le menu Publier

Dans la barre du haut, à côté de **{ui.topBar.play}**, cliquez sur **{ui.workshop.menu.button}**. Un petit menu s’ouvre :

- **{ui.workshop.menu.publish}** ouvre la fenêtre de publication. Une fois votre histoire sur le Workshop, cet élément devient **{ui.workshop.menu.update}**.
- **{ui.topBar.exportZip}** crée la version web de votre jeu. Voir [Export web](/novelworks-docs/fr/publish/web-export/).

![Le menu Publier ouvert sous le bouton Publier de la barre du haut. Cette histoire est déjà publiée, donc le premier élément propose de la mettre à jour.](/novelworks-docs/screenshots/publish-menu.png)

L’élément Workshop n’existe que dans la version Steam. Ce que la démo et la version itch.io affichent à la place est expliqué à la fin de cette page.

## Publier votre histoire

Choisissez **{ui.workshop.menu.publish}**. La fenêtre **{ui.workshop.publish.title}** s’ouvre.

![La fenêtre de publication : la couverture à gauche, le titre, la description, les genres, la question du contenu sensible et qui peut la voir à droite.](/novelworks-docs/screenshots/workshop-publish-window.png)

1. **Choisissez la couverture.** Sous **{ui.workshop.publish.cover}**, prenez l’un des deux choix :
   - **{ui.workshop.publish.coverPicture}** : cliquez sur la couverture pour choisir un de vos décors ou une de vos CG, ou **{ui.workshop.publish.noCover}**. NovelWorks commence avec votre premier décor ou votre première CG.
   - **{ui.workshop.publish.coverTitleScreen}** : NovelWorks ouvre votre jeu en arrière-plan, sans le son, et prend une photo de son écran-titre. Il passe tout seul l’écran « Made with NovelWorks », vos images d’intro et l’avertissement de contenu. Si votre projet n’a ni décor ni CG, ce choix est sélectionné au départ.

   La couverture fait au plus 1280 pixels de large.
2. Vérifiez le **{ui.workshop.publish.titleLabel}**. Il commence par le titre de votre jeu. Il peut compter jusqu’à 128 caractères.
3. Écrivez la **{ui.workshop.publish.description}**, jusqu’à 8000 caractères. Elle s’affiche sur Steam.
4. Cliquez sur les pastilles **{ui.workshop.publish.genre}** qui correspondent à votre histoire, autant que vous voulez : {ui.workshop.genre.Romance}, {ui.workshop.genre.Mystery}, {ui.workshop.genre.Comedy}, {ui.workshop.genre.Drama}, {ui.workshop.genre.Fantasy}, {ui.workshop.genre.Horror}, {ui.workshop.genre.SliceOfLife} ou {ui.workshop.genre.SciFi}. Cliquez de nouveau sur une pastille pour la retirer.
5. **Répondez à la question du contenu sensible.** Cette réponse est **obligatoire**. Choisissez **{ui.workshop.publish.sensitiveNo}**, ou **{ui.workshop.publish.sensitiveYes}** et cochez au moins un sujet : {ui.contentWarning.topic.violence}, {ui.contentWarning.topic.blood}, {ui.contentWarning.topic.death}, {ui.contentWarning.topic.suicide}, {ui.contentWarning.topic.selfHarm}, {ui.contentWarning.topic.abuse}, {ui.contentWarning.topic.horror}, {ui.contentWarning.topic.sexualContent}, {ui.contentWarning.topic.drugs}, {ui.contentWarning.topic.strongLanguage}, {ui.contentWarning.topic.flashingLights}. Avec un oui, les lecteurs voient ces sujets dans un avertissement avant que l’histoire s’ouvre dans leur Bibliothèque.
6. Choisissez **{ui.workshop.visibility}** : **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** ou **{ui.workshop.visibility.private}**. Une nouvelle histoire commence sur **{ui.workshop.visibility.public}**.
7. Cliquez sur **{ui.workshop.publish.publish}**.

Le bouton reste gris tant que le formulaire n’est pas complet. Une ligne sous le formulaire dit ce qui manque, par exemple « {tx.workshop.publish.needSensitive} »

En bas de la fenêtre, NovelWorks vous rappelle : « {tx.workshop.publish.agreement} »

### Pendant l’envoi

NovelWorks prépare votre jeu (« {tx.workshop.progress.preparing} »), l’envoie à Steam avec une barre de progression, puis indique « {tx.workshop.progress.committing} » Gardez NovelWorks ouvert jusqu’à la fin. Un seul envoi se fait à la fois.

Ce qui est envoyé, c’est votre jeu préparé de la même façon que pour un [export web](/novelworks-docs/fr/publish/web-export/) : seulement les images, vidéos et sons que le jeu utilise, et aucune de vos données d’écriture privées.

### Quand c’est fini

La fenêtre indique « {tx.workshop.result.storyPublished} » Elle vous dit aussi que l’histoire est déjà dans **{ui.myPublications.tab}**, et que Steam peut mettre quelques minutes à la montrer aux autres dans **{ui.discover.tab}**.

- **{ui.workshop.result.viewOnSteam}** ouvre la page de l’histoire dans Steam.
- **{ui.workshop.result.done}** ferme la fenêtre.

Si la couverture n’a pas pu être créée, l’histoire est quand même publiée, sans couverture, et la fenêtre le dit. Vous pourrez choisir une autre couverture plus tard et mettre à jour.

### L’accord du Steam Workshop

Steam demande à chaque créateur d’accepter l’accord du Steam Workshop. Si vous ne l’avez pas encore accepté, la fenêtre indique : « {tx.workshop.result.agreement} » D’ici là, Steam garde votre histoire cachée.

## Mettre à jour votre histoire

Quand vous changez votre histoire, choisissez **{ui.workshop.menu.update}** dans le menu Publier. La fenêtre s’appelle maintenant **{ui.workshop.publish.updateTitle}** et reprend ce que vous avez publié la dernière fois : titre, description, genres, réponse sur le contenu sensible et qui peut la voir. Rien n’est effacé. La couverture n’est pas mémorisée : vérifiez-la avant de cliquer sur **{ui.workshop.publish.update}**, sinon votre premier décor remplace la couverture choisie auparavant.

- Écrivez **{ui.workshop.publish.changeNote}** si vous le souhaitez (par exemple « {tx.workshop.publish.changeNotePlaceholder} »).
- Cliquez sur **{ui.workshop.publish.update}**. Les abonnés reçoivent la nouvelle version automatiquement.

Bon à savoir :

- NovelWorks retient sur **cet ordinateur** sous quel élément du Workshop un projet a été publié. Sur un autre ordinateur, le menu affiche de nouveau **{ui.workshop.menu.publish}**, et publier crée une nouvelle histoire. Pour mettre à jour la même histoire depuis un autre ordinateur, utilisez **{ui.myPublications.tab}** → **{ui.myPublications.edit}** et cochez **{ui.myPublications.edit.sendGame}**.
- Seul le compte Steam qui a publié l’histoire peut la mettre à jour. Connecté avec un autre compte, NovelWorks publie à la place une nouvelle histoire.
- Si NovelWorks ne sait pas qui pouvait voir l’histoire la dernière fois, vous devez choisir de nouveau : « {tx.workshop.publish.needVisibility} » Elle ne devient jamais publique toute seule.
- Une histoire réglée sur **non répertoriée** (unlisted) sur le site de Steam apparaît comme **{ui.workshop.visibility.private}** dans NovelWorks. Si vous gardez **{ui.workshop.visibility.private}**, elle reste non répertoriée quand vous envoyez une nouvelle version ou changez ses informations.

### Publier comme une nouvelle histoire

La fenêtre de mise à jour a une case **{ui.workshop.publish.asNew}**. Cochez-la si l’histoire a été supprimée de Steam, ou si ce projet est une copie d’un autre. Une nouvelle histoire est créée, et l’histoire déjà sur le Workshop ne change pas.

Si une mise à jour échoue parce que Steam n’a pas pu la recevoir, la fenêtre propose le même bouton.

Vous pouvez aussi changer les informations d’une histoire (titre, description, couverture, genres, qui peut la voir) sans renvoyer le jeu, depuis **{ui.myPublications.tab}**. Voir [Bibliothèque, Découvrir et Mes publications](/novelworks-docs/fr/publish/workshop-library/).

## Publier depuis l’écran des projets

Vous n’avez pas besoin d’ouvrir un projet pour le publier.

- Sur l’écran des projets, cliquez sur **…** sur la ligne d’un projet (ou faites un clic droit dessus) et choisissez **{ui.workshop.menu.publish}**.
- Ou, dans la **{ui.library.title}**, cliquez sur **{ui.myPublications.publish}** dans **{ui.myPublications.tab}** (ou sur **{ui.discover.publish}** dans **{ui.discover.tab}** tant qu’aucune histoire n’est publiée), puis choisissez le projet.

La même fenêtre de publication s’ouvre. NovelWorks publie la version **enregistrée** du projet, lue depuis son dossier. Le projet n’est ni ouvert ni modifié. Dans ce cas, vous ne pouvez pas importer une nouvelle image pour la couverture : choisissez-en une qui est déjà dans le projet, ou la capture de l’écran-titre.

Si le projet est ouvert dans une fenêtre avec des changements non enregistrés, NovelWorks refuse : « {tx.workshop.error.unsaved} »

## Si l’envoi ne se fait pas

| Message | Ce qu’il faut faire |
|---|---|
| Des images ou vidéos de ton histoire manquent dans le dossier assets du projet : … | Le message nomme les fichiers manquants. Importez-les de nouveau, puis publiez. Rien n’a été envoyé à Steam. |
| {tx.workshop.error.steamClosed} | Ouvrez Steam, puis réessayez. Quand la fenêtre s’ouvre alors que Steam est fermé, elle a un bouton **{ui.workshop.retry}**. |
| {tx.workshop.error.steam} | Vérifiez votre connexion. Pour une mise à jour, vous pouvez aussi essayer **{ui.workshop.publish.asNew}**. |
| {tx.workshop.error.export} | Enregistrez votre projet et réessayez. |
| {tx.workshop.error.notOwner} | Connectez-vous à Steam avec le compte qui l’a publiée. |
| {tx.workshop.error.busy} | Attendez que l’envoi en cours soit terminé. |
| {tx.workshop.error.unsaved} | Enregistrez le projet, ou publiez depuis l’intérieur du projet. |

Une histoire n’est jamais envoyée avec des fichiers manquants : les joueurs auraient des décors ou des vidéos vides.

## Dans la démo et dans la version itch.io

- **Démo Steam** : le menu Publier affiche **{ui.workshop.menu.publish}**, mais il ouvre une fenêtre intitulée **{ui.workshop.demo.title}**, avec **{ui.demoLimit.continue}** et **{ui.demoLimit.wishlist}**. Vos projets s’ouvrent sans changement dans la version complète.
- **Version itch.io et démo itch.io** : le menu Publier n’a que **{ui.topBar.exportZip}**. Pour partager votre jeu, voir [Export web](/novelworks-docs/fr/publish/web-export/) et [Publier sur itch.io](/novelworks-docs/fr/publish/itch-io/).

## Les modèles sur le Workshop

Vous pouvez aussi partager vos modèles d’Interface du jeu sur le Workshop. Voir [Modèles](/novelworks-docs/fr/game-ui/templates/).

## Pages liées

- [Bibliothèque, Découvrir et Mes publications](/novelworks-docs/fr/publish/workshop-library/)
- [Avertissement de contenu](/novelworks-docs/fr/game-ui/content-warning/)
- [Export web](/novelworks-docs/fr/publish/web-export/)
- [La démo gratuite](/novelworks-docs/fr/getting-started/demo-edition/)
