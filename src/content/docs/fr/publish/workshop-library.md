---
title: "Bibliothèque, Découvrir et Mes publications"
description: "Trouvez et lisez des histoires du Steam Workshop, ajoutez des modèles et gérez ce que vous avez publié, depuis la Bibliothèque de l’écran des projets."
---

La **{ui.library.title}** est une section de l’écran des projets, dans la **version Steam** de NovelWorks. Elle a trois onglets :

- **{ui.discover.tab}** : les histoires et les modèles les plus récents publiés sur le Steam Workshop, à ajouter en un clic ;
- **{ui.library.mineTab}** : les histoires et les modèles que vous avez ajoutés, pour les lire ou les utiliser ;
- **{ui.myPublications.tab}** : tout ce que vous avez publié, même les éléments privés.

Cliquez sur **{ui.library.title}** dans la colonne de gauche de l’écran des projets. Un nombre à côté compte les nouveaux éléments du Workshop publiés depuis votre dernière visite dans **{ui.discover.tab}**.

La Bibliothèque a besoin que Steam soit ouvert. S’il est fermé, la Bibliothèque affiche « {tx.workshop.status.steamClosed} » avec **{ui.workshop.retry}**.

## Découvrir

**{ui.discover.tab}** s’ouvre en premier. Il montre, depuis le Workshop :

- **{ui.discover.newStories}** : les dernières histoires publiées ;
- **{ui.discover.newTemplates}** : des looks tout prêts pour votre jeu ;
- **{ui.discover.topRated}** : les histoires qui ont le plus de votes Steam, dès qu’il y a au moins 8 histoires.

![L’onglet Découvrir : les pastilles de genre en haut, puis des rangées de cartes d’histoires et de modèles. Ici, les histoires sont déjà dans la bibliothèque (Lire) et le modèle est déjà ajouté.](/novelworks-docs/screenshots/library-discover.png)

Les pastilles de genre en haut (**{ui.discover.allGenres}**, puis une pastille par genre) n’affichent que les histoires de ce genre.

Chaque carte montre la couverture, le titre, l’auteur, le genre et la date de publication. Étiquettes sur la couverture :

- **{ui.discover.new}** : publié il y a moins de 14 jours ;
- **{ui.library.sensitivePill}** : le créateur a indiqué que l’histoire a du contenu sensible ;
- sur vos propres éléments qui ne sont pas publics, **{ui.discover.ownPrivate}** ou **{ui.discover.ownFriends}**.

Vos propres nouveaux éléments (des 14 derniers jours, quelle que soit leur visibilité) viennent en premier, car Steam peut mettre quelques minutes à afficher un nouvel élément pour tout le monde.

**{ui.library.refresh}** regarde de nouveau le Workshop.

### Tout voir

**{ui.discover.seeAll}** montre toutes les histoires (ou tous les modèles), page par page. Triez-les par **{ui.discover.sort.newest}**, **{ui.discover.sort.topRated}** ou **{ui.discover.sort.mostPlayed}**. **{ui.discover.previous}** et **{ui.discover.next}** passent d’une page à l’autre. Le bouton **{ui.discover.tab}** en haut ramène en arrière.

### La page d’une histoire

Cliquez sur une carte pour ouvrir sa page. Elle montre la description, les genres, qui l’a créée, quand elle a été publiée, combien de personnes l’ont ajoutée, et si elle a du contenu sensible.

- **{ui.discover.steamPage}** ouvre l’élément dans Steam.
- **{ui.discover.theirCreations}** liste les autres histoires et modèles du même créateur.

### Ajouter

Cliquez sur **{ui.discover.add}** sur une carte ou sur la page d’une histoire. NovelWorks s’abonne à l’élément sur Steam, et Steam le télécharge. Le bouton affiche alors **{ui.discover.added}**. Une fois une histoire téléchargée, le bouton devient **{ui.library.read}**.

Un modèle ajouté va dans la fenêtre Modèles de l’Interface du jeu, dans son onglet Workshop. Voir [Modèles](/novelworks-docs/fr/game-ui/templates/).

Si rien n’est encore publié, **{ui.discover.tab}** le dit et propose **{ui.discover.publish}**.

## Ma bibliothèque

**{ui.library.mineTab}** liste les histoires et les modèles que vous avez ajoutés, avec deux onglets : histoires et modèles, chacun avec son nombre. La zone de recherche trouve un élément par titre, auteur ou genre.

![L’onglet Ma bibliothèque : les histoires que vous avez ajoutées, chacune avec sa couverture, ses genres, un bouton Lire et un menu ….](/novelworks-docs/screenshots/library-my-library.png)

Chaque carte montre :

- la couverture, le titre et les genres ;
- **{ui.library.sensitivePill}** quand l’histoire a du contenu sensible ;
- pendant que Steam la télécharge, une barre de progression. « {tx.library.notInstalled} » quand le téléchargement n’a pas encore commencé. La liste se met à jour toute seule toutes les quelques secondes pendant un téléchargement.

**{ui.library.findStories}** (ou **{ui.library.findTemplates}**) ouvre le Workshop dans Steam. Quand votre bibliothèque est encore vide, **{ui.library.findStories}** vous emmène plutôt dans **{ui.discover.tab}**. **{ui.library.refresh}** regarde de nouveau la liste.

### Lire une histoire

Cliquez sur **{ui.library.read}**. L’histoire s’ouvre dans sa propre fenêtre, comme un jeu. Elle est en **lecture seule** : il n’y a pas d’outils d’édition, et rien de vos projets n’est accessible depuis elle.

- Si le créateur a indiqué que l’histoire a du contenu sensible, un avertissement liste d’abord les sujets. Cliquez sur **{ui.library.sensitive.read}** pour l’ouvrir, ou sur **{ui.library.cancel}**.
- Chaque histoire garde ses propres sauvegardes et ses lignes lues sur cet ordinateur, séparées des autres histoires et de vos projets.
- Quand une fenêtre d’histoire est au premier plan, les commandes des menus vont à votre fenêtre d’éditeur.

### Le menu … d’une carte

- **{ui.library.menu.steamPage}**.
- **{ui.library.menu.reset}** (histoires seulement) : efface vos sauvegardes et les lignes déjà lues de cette histoire, sur cet ordinateur.
- **{ui.library.menu.report}** : Steam gère les signalements. NovelWorks ouvre la page de l’élément dans Steam, où vous utilisez son bouton Signaler.
- **{ui.library.menu.unsubscribe}** : l’élément quitte votre Bibliothèque. Vous pouvez vous réabonner sur Steam.

### Modèles

Dans l’onglet des modèles, **{ui.library.useTemplate}** vous dit où trouver le modèle : dans Interface du jeu, dans n’importe quel projet ouvert, dans la fenêtre Modèles, onglet Workshop. **{ui.uiTemplates.new}** garde le look d’un de vos projets comme modèle. Voir [Modèles](/novelworks-docs/fr/game-ui/templates/).

## Mes publications

**{ui.myPublications.tab}** liste toutes les histoires et tous les modèles que vous avez publiés avec le compte Steam connecté en ce moment, quelle que soit leur visibilité, du plus récent au plus ancien. Les pastilles **{ui.myPublications.filter.all}**, **{ui.myPublications.filter.stories}** et **{ui.myPublications.filter.templates}** filtrent la liste.

![L’onglet Mes publications : une ligne par élément publié, avec sa visibilité, ses chiffres et un bouton Modifier.](/novelworks-docs/screenshots/library-my-publications.png)

Chaque ligne montre la couverture, le titre, s’il s’agit d’une histoire ou d’un modèle, qui peut le voir (**{ui.myPublications.pill.public}**, **{ui.myPublications.pill.friends}** ou **{ui.myPublications.pill.private}**), combien de personnes l’ont ajouté, ses votes positifs, et la date de sa dernière mise à jour.

**{ui.myPublications.publish}** en haut publie une nouvelle histoire : NovelWorks demande d’abord quel projet. Voir [Publier sur le Steam Workshop](/novelworks-docs/fr/publish/steam-workshop/).

### Le menu … d’une ligne

- **{ui.myPublications.menu.steamPage}**.
- **{ui.myPublications.menu.copyLink}** : copie l’adresse Steam de l’élément.
- **{ui.myPublications.menu.openProject}** : ouvre le projet à partir duquel il a été publié, quand ce projet est dans vos projets récents sur cet ordinateur.
- **{ui.myPublications.menu.delete}** : Steam ne laisse pas NovelWorks supprimer un élément. Sa page Steam s’ouvre, avec Supprimer en bas à droite.

### Modifier

Cliquez sur **{ui.myPublications.edit}** sur une ligne. Sa page s’ouvre, où vous pouvez changer :

- le **{ui.workshop.publish.titleLabel}** et la **{ui.workshop.publish.description}** ;
- la couverture : **{ui.myPublications.edit.changeCover}** choisit un des décors ou une des CG du projet, et **{ui.myPublications.edit.titleScreenCover}** prend une photo de son écran-titre. Il faut pour cela le projet sur cet ordinateur : « {tx.myPublications.edit.coverNeedsProject} »
- les pastilles **{ui.workshop.publish.genre}** ;
- la réponse sur le contenu sensible ;
- **{ui.workshop.visibility}**.

Pour un modèle, les genres et la question du contenu sensible ne s’affichent pas, et la couverture reste l’image propre au modèle.

Cliquez sur **{ui.myPublications.edit.save}**. Sans la case ci-dessous, seuls le texte, l’image et les réglages changent, tout de suite : « {tx.myPublications.edit.saved} »

### Envoyer aussi la nouvelle version du jeu

Cochez **{ui.myPublications.edit.sendGame}** pour renvoyer le jeu en même temps, comme une mise à jour.

- NovelWorks utilise le projet à partir duquel l’histoire a été publiée. S’il ne le connaît pas, choisissez-en un sous **{ui.myPublications.edit.pickProject}** parmi vos projets récents.
- Vous pouvez écrire ce qui a changé.
- Une nouvelle réponse sur le contenu sensible demande cette case, car les joueurs voient l’avertissement depuis l’intérieur du jeu : « {tx.myPublications.edit.sensitiveNeedsGame} »

Pour un modèle, la case s’intitule **{ui.myPublications.edit.sendTemplate}**. Il faut que le modèle soit encore dans Mes modèles sur cet ordinateur.

Quand c’est fini : « {tx.myPublications.edit.savedWithGame} »

Seul le compte Steam qui a publié un élément peut le modifier. Une histoire réglée sur non répertoriée (unlisted) sur le site de Steam apparaît comme **{ui.myPublications.pill.private}**, et reste non répertoriée si vous gardez ce réglage.

## Dans la démo et dans la version itch.io

- **Démo Steam** : la **{ui.library.title}** est sur l’écran des projets, mais elle affiche **{ui.library.demo.title}**, avec **{ui.demoLimit.wishlist}**. Steam réserve le Workshop du jeu complet au jeu complet, donc la démo ne peut pas le lire.
- **Version itch.io et démo itch.io** : il n’y a pas de Bibliothèque sur l’écran des projets.

## Messages

| Message | Ce qu’il faut faire |
|---|---|
| {tx.library.openError.notInstalled} | Attendez la fin du téléchargement. |
| {tx.library.openError.damaged} | Désabonnez-vous, puis abonnez-vous de nouveau dans Steam. |
| {tx.discover.error.steam} | Vérifiez votre connexion internet, puis cliquez sur **{ui.workshop.retry}**. |
| Impossible de te désabonner de « … ». | Vérifiez que Steam est ouvert, puis réessayez. |
| « … » n’a pas pu être ajouté. | Vérifiez que Steam est ouvert, puis réessayez. |

## Pages liées

- [Publier sur le Steam Workshop](/novelworks-docs/fr/publish/steam-workshop/)
- [L’écran des projets et les nouveaux projets](/novelworks-docs/fr/getting-started/projects-screen/)
- [Modèles](/novelworks-docs/fr/game-ui/templates/)
