---
title: Personnages et expressions
description: Créer des personnages, leur donner des expressions et des avatars, et savoir ce qui se passe quand on en supprime un.
---

Un personnage est une personne de votre histoire. Chaque personnage a un nom, une couleur de nom et des **expressions** : une image par humeur. Les personnages se trouvent dans l’onglet **{ui.leftPanel.characters}**.

## Créer un personnage

Cliquez sur **{ui.charactersTab.newCharacter}**. Le personnage s’appelle « Personnage N », où N est le nombre de personnages que vous avez déjà plus un (deux personnages peuvent finir avec le même nom, pensez donc à les renommer), et reçoit une couleur de nom parmi huit. Sélectionnez-le pour le modifier dans l’inspecteur.

Vous pouvez aussi créer un personnage pendant l’importation d’images : voir [Ressources](/novelworks-docs/fr/writing/assets/).

## Nom et couleur

- **{ui.characterInspector.name}** : tapez-le dans l’inspecteur (il n’y a pas de renommage dans la liste elle-même, mais **{ui.contextMenus.rename}** dans le menu du clic droit vous amène au champ).
- **{ui.characterInspector.nameColor}** : choisissez l’une des huit couleurs prédéfinies, ou n’importe quelle couleur avec **{ui.characterInspector.pickAnyColor}**. Elle colore le nom dans la boîte de dialogue et en mode Script.

## Expressions

Sous **{ui.characterInspector.expressions}**, ajoutez une image pour chaque humeur (joyeux, triste, en colère…).

- Cliquez sur **{ui.characterInspector.addExpression}** et choisissez une image de type « {tx.assetTypes.characterSprite} », ou importez-en une nouvelle depuis le sélecteur. L’expression prend le nom de l’image.
- Tapez un autre nom dans **{ui.characterInspector.expressionName}** si vous le souhaitez.
- Cliquez sur l’étoile pour **{ui.characterInspector.makeThisTheDefaultExpression}**. La première expression que vous ajoutez est celle par défaut. C’est celle qui s’affiche quand un personnage arrive sans expression.
- Cliquez sur l’image pour **{ui.characterInspector.changeImage}**. L’ancienne image reste dans vos ressources.
- Cliquez sur la croix pour retirer l’expression. Si des moments l’utilisent, NovelWorks vous dit qu’ils utiliseront l’expression par défaut à la place. Si vous retirez celle par défaut, la première expression restante devient l’expression par défaut.

## Expressions animées et en vidéo

Une expression peut bouger. Utilisez un GIF, un WebP ou un PNG animé, ou transformez un dossier d’images PNG numérotées en image animée : voir [Animations : séquences PNG et Live2D](/novelworks-docs/fr/writing/animations/).

Une expression peut aussi être une **vidéo WebM à fond transparent**, par exemple une animation Live2D exportée en vidéo. Elle tourne en boucle, sans son, dans le jeu. Un MP4 est refusé pour un personnage, car il ne peut pas garder le fond transparent. Les vêtements ne peuvent pas aller sur une expression en vidéo. Voir [Cinématiques et personnages en vidéo](/novelworks-docs/fr/writing/cinematics-and-video/).

## Tenues

Sous {ui.outfits.heading}, {ui.wardrobe.open} ouvre la garde-robe, où vous combinez des pièces de vêtements pour créer des tenues. Voir [Tenues et garde-robe](/novelworks-docs/fr/writing/outfits/).

## Avatar

Un avatar est un petit portrait affiché dans la boîte de dialogue à côté du nom. Dans **{ui.characterInspector.avatar}**, choisissez :

- **{ui.characterInspector.none}** : pas de portrait dans la boîte de dialogue ;
- **{ui.characterInspector.fixed}** : le même portrait chaque fois que ce personnage parle ;
- **{ui.characterInspector.perExpression}** : un portrait pour chaque expression. Les expressions qui n’en ont pas utilisent l’avatar par défaut.

Les avatars peuvent être des images de type « {tx.assetTypes.avatar} », « {tx.assetTypes.characterSprite} » ou « UI ».

## Mettre un personnage en scène

Voir [Mettre en scène une scène](/novelworks-docs/fr/writing/staging/). En bref : dans un moment, utilisez **{ui.momentInspector.add}** sous **{ui.momentInspector.onStage}** dans l’onglet **{ui.inspectorTabs.image}** (ou le bouton **{ui.stageControls.character}** au-dessus de l’écran du jeu), puis faites glisser le personnage où vous voulez.

## Supprimer un personnage

Utilisez **{ui.characterInspector.deleteCharacter}** dans l’inspecteur ou **{ui.contextMenus.delete}** dans le menu du clic droit. Si le personnage n’est pas utilisé, NovelWorks le retire avec ses expressions ; les images restent dans vos ressources. S’il apparaît dans votre histoire, NovelWorks liste où, et vous prévient qu’il **quittera ces moments et que ses répliques deviendront de la narration**. Utilisez d’abord **{ui.contextMenus.showUsages}** pour voir où un personnage est utilisé.

Vous pouvez annuler une suppression.
