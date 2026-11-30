---
title: Menu rapide
description: "Les commandes de lecture affichées par-dessus l’histoire : position, apparence et boutons à montrer."
---

Le **{ui.quickMenu.title}** est une petite barre de « commandes de lecture de l’histoire ». Les joueurs peuvent cliquer sur ses boutons au lieu d’utiliser les touches.

![Les réglages du menu rapide, avec l’aperçu de la barre en haut du jeu.](/novelworks-docs/screenshots/game-ui-quick-menu.png)

## L’afficher, le placer

- **{ui.quickMenu.enabled}** : activé par défaut. Désactivez-le pour masquer toute la barre.
- **{ui.quickMenu.position}** : en haut à gauche, en haut au centre (par défaut), en haut à droite, en bas à gauche, en bas au centre ou en bas à droite.
- **{ui.quickMenu.margin}** : l’écart avec les bords, de 0 à 10 % (1,5 par défaut).

## Apparence

- **{ui.gameUIInspector.buttonStyle}** : Capsule par défaut.
- **{ui.gameUIInspector.skinChoiceButtons}** : par défaut, l’image de bouton choisie dans {ui.gameUI.fontsColors}, s’il y en a une. Vous pouvez donner à cet écran sa propre image, ou garder ses couleurs. Voir [Habillage en images](/novelworks-docs/fr/game-ui/picture-skin/).
- **{ui.quickMenu.textSize}** : de 60 à 140 % de la taille de texte de base (80 par défaut).
- **{ui.quickMenu.buttonColor}** : par défaut, un fond sombre translucide. Un lien rétablit la valeur par défaut.
- **{ui.gameUIInspector.textColor}** : « {tx.gameUIInspector.sameAsTheTextColor} » par défaut.

## Boutons visibles

Neuf boutons, chacun avec un interrupteur. Leur **ordre est fixe** : vous pouvez les montrer ou les masquer, pas les réordonner.

| Bouton | Par défaut | Touche | Ce qu’il fait |
|---|---|---|---|
| {ui.quickMenu.button.history} | activé | H | Ouvre l’Historique. |
| {ui.quickMenu.button.auto} | activé | A | Active ou désactive le mode Auto. |
| {ui.quickMenu.button.skip} | activé | S | Active ou désactive le mode Passer. |
| {ui.quickMenu.button.save} | désactivé | | Ouvre l’écran de sauvegarde. |
| {ui.quickMenu.button.load} | désactivé | | Ouvre l’écran de chargement. |
| {ui.quickMenu.button.quickSave} | désactivé | F5 | Sauvegarde rapide. |
| {ui.quickMenu.button.quickLoad} | désactivé | F9 | Chargement rapide (grisé tant qu’aucune sauvegarde rapide n’existe). |
| {ui.quickMenu.button.options} | désactivé | | Ouvre les options du joueur. |
| {ui.quickMenu.button.menu} | désactivé | Échap | Ouvre le menu pause. |

**{ui.quickMenu.shortcutsHelp}**

## Quand la barre s’affiche

La barre est masquée sur l’écran-titre et l’écran de fin, quand un menu, l’Historique, les Options, la sauvegarde ou le chargement est ouvert, et quand tous les boutons sont masqués. **{rt.game.quickLoad}** est grisé tant qu’aucune sauvegarde rapide n’existe. Auto et Passer indiquent s’ils sont activés.
