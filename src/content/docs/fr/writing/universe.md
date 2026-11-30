---
title: "L’Univers : le monde de votre jeu"
description: "Gardez tout ce que vous savez de votre monde au même endroit : fiches de personnages, relations, lieux, ce qui s’est passé avant, et vos idées. Les joueurs ne le voient jamais."
---

L’Univers est l’endroit où vous gardez ce que vous savez du monde de votre jeu : qui sont vos personnages, ce qu’ils ressentent les uns pour les autres, les lieux de votre histoire, ce qui s’est passé avant qu’elle commence, et vos idées en vrac. C’est un carnet pour vous. **Rien de ce qu’il contient ne va dans votre jeu.**

## Ouvrir l’Univers

Dans la barre du haut, cliquez sur {ui.topBar.world}. Il se trouve parmi les modes, entre {ui.topBar.storyMap} et {ui.topBar.gameUI}.

En haut de l’Univers, vous trouvez cinq onglets : {ui.world.tabCharacters}, {ui.world.tabRelations}, {ui.world.tabPlaces}, {ui.world.tabTimeline} et {ui.world.tabIdeas}. À côté, un cadenas vous rappelle : « {tx.world.neverExported} ». Le bouton pour ajouter quelque chose est à droite de la même barre, et change selon l’onglet.

Tout ce que vous faites ici peut être annulé avec **Cmd+Z** / **Ctrl+Z**, même quand une fiche est ouverte, et tout est enregistré avec votre projet.

## Personnages

Chacun de vos personnages a une carte, avec son expression par défaut en portrait. La carte montre la première ligne de sa fiche, une barre qui se remplit à mesure que vous écrivez et, pour un personnage de votre jeu, combien de répliques il dit et dans combien de scènes.

![L’onglet Personnages de l’Univers : une carte par personnage, avec un portrait et une barre qui montre quelle part de la fiche est écrite.](/novelworks-docs/screenshots/universe-characters.png)

### La fiche du personnage

Cliquez sur une carte pour ouvrir la fiche. Elle a huit cases, chacune avec une question pour vous aider :

![La fiche d’un personnage : le portrait à gauche, les huit cases à droite et, en dessous, les scènes où le personnage parle.](/novelworks-docs/screenshots/universe-character-sheet.png)

- {ui.world.fieldSummary}
- {ui.world.fieldGoal}
- {ui.world.fieldFear}
- {ui.world.fieldSecret}
- {ui.world.fieldSpeech}
- {ui.world.fieldAge}
- {ui.world.fieldLikes}
- {ui.world.fieldDislikes}

Écrivez autant ou aussi peu que vous voulez. Votre texte est gardé pendant que vous tapez.

Sous les cases :

- {ui.world.theirLinks} liste les personnes auxquelles ce personnage est lié. Cliquez sur l’une d’elles pour aller aux [relations](#relations).
- {ui.world.inYourStory} liste les scènes où le personnage parle ou est à l’écran, avec le nombre de répliques. NovelWorks le calcule pour vous. Cliquez sur une scène pour l’ouvrir.

### Voir la fiche pendant que vous écrivez

Dans le mode {ui.topBar.story}, sélectionnez un personnage dans l’onglet {ui.leftPanel.characters}. L’inspecteur montre un petit encadré {ui.world.inTheUniverse} avec ses cases {ui.world.fieldSummary}, {ui.world.fieldGoal} et {ui.world.fieldSpeech}, quand vous les avez écrites. Son bouton, {ui.world.openSheet} (ou {ui.world.fillSheet} quand ces cases sont vides), vous emmène à la fiche.

### Les personnages que vous imaginez seulement

Vous pouvez décrire un personnage avant qu’il existe dans votre jeu. Cliquez sur {ui.world.addIdeaCharacter}, puis donnez-lui un nom et remplissez la fiche. Sa carte indique {ui.world.notInGameYet}.

En bas de sa fiche :

- {ui.world.makeReal} l’ajoute aux personnages de votre jeu. Donnez-lui d’abord un nom : le bouton reste gris sans nom. Sa fiche et ses liens restent. NovelWorks le montre ensuite dans l’onglet {ui.leftPanel.characters}, où vous pouvez ajouter ses expressions. Dans la démo, le nombre de personnages de la démo s’applique : voir [La démo gratuite](/novelworks-docs/fr/getting-started/demo-edition/).
- {ui.world.removeIdea} supprime l’idée, avec ses liens.

Si vous fermez la fiche d’une nouvelle idée sans rien écrire, elle n’est pas gardée.

## Relations

L’onglet {ui.world.tabRelations} dessine une toile de vos personnages, des personnages que vous imaginez, et de {ui.world.player}, au centre.

![L’onglet Relations : les personnages autour du joueur, reliés par des lignes de couleur avec quelques mots sur chacune.](/novelworks-docs/screenshots/universe-relationships.png)

### Relier deux personnes

1. Cliquez sur {ui.world.linkPeople}.
2. Cliquez sur la première personne, puis sur la seconde. (Cliquez de nouveau sur la première personne pour annuler, puis cliquez sur quelqu’un d’autre.) Un nouveau lien commence comme {ui.world.kindFriendship}.
3. Le lien apparaît, et son panneau s’ouvre à droite.

Si les deux personnes étaient déjà liées, NovelWorks ouvre leur lien au lieu d’en créer un second. Pour arrêter de relier, cliquez sur {ui.world.cancel}.

### Un lien qui change au fil de l’histoire

Au-dessus de la toile, trois boutons choisissent un moment de votre histoire : {ui.world.stageStart}, {ui.world.stageMiddle} et {ui.world.stageEnd}. Chaque lien a quelques mots pour chacun de ces moments : vous pouvez ainsi suivre comment deux personnes se rapprochent ou s’éloignent. Changez de moment, et les mots sur les lignes changent avec. Un lien sans rien d’écrit pour ce moment indique {ui.world.toWrite}.

Dans le panneau d’un lien :

- écrivez où en est le lien au moment choisi ;
- choisissez son {ui.world.linkType} : {ui.world.kindFriendship}, {ui.world.kindLove}, {ui.world.kindRivalry}, {ui.world.kindFamily} ou {ui.world.kindSecret}. Chacun a sa propre couleur sur la toile ;
- dans {ui.world.whatChangesIt}, vous pouvez choisir une de vos [variables](/novelworks-docs/fr/branching/variables/). C’est seulement un pense-bête pour vous : cela ne change rien dans le jeu ;
- {ui.world.removeLink} supprime le lien.

### Se déplacer dans la toile

- **Faites glisser** une personne pour la placer où vous voulez. NovelWorks s’en souvient.
- **Cliquez** sur une personne pour voir tous ses liens à droite, et {ui.world.openSheet}. Les lignes des autres personnes s’estompent.
- **Cliquez** sur les mots d’une ligne pour ouvrir ce lien.

## Lieux

L’onglet {ui.world.tabPlaces} a une carte pour chaque décor que vous avez importé : NovelWorks crée ces cartes tout seul. Vous pouvez aussi ajouter un lieu qui n’a pas encore d’image avec {ui.world.addIdeaPlace} : sa carte indique {ui.world.noBackgroundYet}.

Cliquez sur une carte pour ouvrir le lieu. Vous pouvez écrire :

- {ui.world.fieldPlaceName}
- {ui.world.fieldFeeling}
- {ui.world.fieldMemory}
- {ui.world.fieldDetails}

À gauche, les images du lieu :

- le bouton plus ajoute un décor (une image ou une vidéo) au lieu, ou en importe un nouveau. Un lieu peut avoir plusieurs décors, par exemple la même rue de jour et de nuit. Un décor appartient à un seul lieu : l’ajouter ici le retire d’un autre lieu ;
- la croix sur une petite image la retire du lieu, quand le lieu en a plus d’une. Elle retrouve alors sa propre carte.

{ui.world.inYourStory} liste les scènes qui utilisent un des décors du lieu. Cliquez sur l’une d’elles pour l’ouvrir.

{ui.world.clearPlace} efface ce que vous avez écrit sur un lieu. Un lieu créé à partir de décors redevient une simple carte pour chaque décor. Une idée de lieu sans image disparaît. Une nouvelle idée de lieu laissée vide n’est pas gardée quand vous la fermez.

## Frise du temps

L’onglet {ui.world.tabTimeline} a deux rangées.

**{ui.world.beforeTheGame}** : ce qui s’est passé avant que votre histoire commence. Cliquez sur {ui.world.addEvent} (ou sur {ui.world.add} au bout de la rangée) et remplissez :

- {ui.world.whatHappened}, un nom court pour l’événement ;
- {ui.world.inAFewWords} ;
- {ui.world.whoWasThere} : cliquez sur les portraits de vos personnages pour les ajouter ou les retirer.

{ui.world.earlier} et {ui.world.later} déplacent l’événement dans la rangée. {ui.world.removeEvent} le supprime.

**{ui.world.duringTheGame}** : vos scènes, dans l’ordre de votre liste de scènes, avec leur premier décor et leur [état d’écriture](/novelworks-docs/fr/writing/notes/). Cliquez sur l’une d’elles pour écrire son résumé dans {ui.world.inAFewWords}. C’est le même résumé que celui de la scène : vous le voyez donc partout où le résumé de la scène apparaît. Le panneau montre aussi {ui.world.whoIsThere} et un bouton, {ui.world.openScene}.

## Idées

L’onglet {ui.world.tabIdeas} est un tableau de cartes que vous placez librement. Quatre boutons ajoutent une carte :

- {ui.world.noteIdea} : une idée pour votre histoire ;
- {ui.world.noteRule} : quelque chose qui est toujours vrai dans votre monde ;
- {ui.world.noteCheck} : quelque chose à vérifier plus tard ;
- {ui.world.noteImage} : une image de votre projet (un décor, une CG, une image de personnage ou un accessoire), ou une nouvelle que vous importez.

Chaque carte a un titre et, sauf pour les images, un texte. Faites glisser une carte par sa bande du haut pour la déplacer. La croix la supprime.

Sur une carte {ui.world.noteIdea}, {ui.world.makeScene} crée une nouvelle scène avec le titre de la carte comme nom et le texte de la carte comme résumé. La scène apparaît dans votre liste de scènes et sur la [carte de l’histoire](/novelworks-docs/fr/branching/story-map/). La carte reste sur le tableau.

## Quand vous supprimez quelque chose

- **Un personnage** : l’avertissement indique « {tx.shared.references.universeSheet} » quand sa fiche contient du texte ou qu’il a des liens. Sa fiche et ses liens sont supprimés avec lui, et il est retiré des événements de la frise.
- **Un décor** : un lieu qui ne montrait que cette image disparaît avec elle. Un lieu que vous avez nommé ou décrit reste, sans l’image. Une carte image du tableau est supprimée.

**{ui.topBar.undo}** (**Cmd+Z** / **Ctrl+Z**) ramène tout. Le menu du clic droit sur un personnage ou une image propose {ui.contextMenus.showUsages}, qui liste aussi où l’Univers l’utilise.

## Ce que voient les joueurs

Rien. Quand vous [exportez votre jeu pour le web](/novelworks-docs/fr/publish/web-export/) ou que vous le publiez sur le [Steam Workshop](/novelworks-docs/fr/publish/steam-workshop/), l’Univers est laissé de côté. Vos secrets restent secrets.

Il reste dans votre fichier de projet, `project.json` : toute personne à qui vous donnez le dossier de votre projet peut donc le lire.

## Pages liées

- [Personnages](/novelworks-docs/fr/writing/characters/)
- [Notes, résumés et état d’écriture](/novelworks-docs/fr/writing/notes/)
- [La carte de l’histoire](/novelworks-docs/fr/branching/story-map/)
- [Variables](/novelworks-docs/fr/branching/variables/)
