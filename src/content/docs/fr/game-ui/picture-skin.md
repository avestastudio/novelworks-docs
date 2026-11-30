---
title: "Habillage en images"
description: Utilisez vos propres images pour les boutons et les cadres de votre jeu, et donnez une image de fond aux écrans de menu.
---

L’habillage en images vous permet de dessiner les boutons et les cadres de votre jeu avec vos propres images, au lieu de couleurs unies. Vous le réglez une fois, et tous les écrans l’utilisent. Chaque écran peut ensuite le garder, utiliser ses propres images, ou revenir à ses couleurs.

## Régler l’habillage en images

1. Dans le mode **{ui.topBar.gameUI}**, cliquez sur **{ui.gameUI.fontsColors}** dans la liste des écrans.
2. Trouvez la section **{ui.gameUIInspector.skinTitle}**.
3. Sous **{ui.gameUIInspector.skinButton}**, cliquez sur **{ui.gameUIInspector.choose_c7f937}** et prenez une image du type {ui.assetTypes.uI}, ou importez-en une nouvelle (elle reçoit ce type).
4. Sous **{ui.gameUIInspector.skinPanel}**, faites de même pour les cadres.

![La section Habillage en images de Polices et couleurs, avec une image de bouton et une image de cadre, et l’aperçu qui les utilise.](/novelworks-docs/screenshots/picture-skin-fonts-colors.png)

- **L’image des boutons** sert aux boutons des menus, des choix, du menu rapide, de l’écran-titre et des autres écrans.
- **L’image des cadres** sert aux menus, aux emplacements de sauvegarde, aux notifications, et à la boîte de dialogue quand elle utilise une couleur.

Sans image, les boutons utilisent leur style et leurs couleurs, et les cadres leurs couleurs, comme avant.

### Le bouton sous la souris

Une fois l’image des boutons choisie, un second champ apparaît : **{ui.gameUIInspector.skinButtonHover}**. Il est facultatif. Choisissez ici une seconde image, par exemple une version plus claire du bouton. Le jeu la montre quand le pointeur est sur un bouton, et quand un joueur atteint le bouton au clavier. Sans elle, le bouton garde la même image.

### Des coins qui gardent leur taille

Les boutons et les cadres ont des tailles très variées. Pour que votre image ne paraisse pas écrasée, laissez **{ui.gameUIInspector.skinKeepCorners}** activé (c’est le cas par défaut) : les coins gardent leur taille, et seuls les bords et le milieu s’étirent.

- **{ui.gameUIInspector.skinCornerSize}** : la part de votre image qui compte comme un coin, de 1 à 50 % de l’image (25 % par défaut). Réglez-la pour que chaque coin contienne tout votre ornement ou tout votre bord arrondi.
- Désactivez l’interrupteur, et toute l’image s’étire à la taille de chaque bouton ou cadre.

Une image au milieu uni et aux coins décorés donne le meilleur résultat. Les parties transparentes de l’image restent transparentes.

## Chaque écran : ses propres images ou ses couleurs

Les écrans qui ont des boutons ou des cadres ont un choix **{ui.gameUIInspector.skinChoiceButtons}**, et certains un choix **{ui.gameUIInspector.skinChoiceFrame}**. Chacun a trois options :

- **{ui.gameUIInspector.skinGeneral}** (par défaut) : l’image choisie dans **{ui.gameUI.fontsColors}**. S’il n’y en a pas encore, l’écran utilise ses couleurs.
- **{ui.gameUIInspector.skinOwn}** : une image pour cet écran seulement. Choisissez-la dans les champs qui apparaissent. Ils fonctionnent comme ceux de **{ui.gameUI.fontsColors}** : une image sous la souris pour les boutons, et les réglages des coins.

- **{ui.gameUIInspector.skinNone}** : pas d’image sur cet écran. Il utilise les couleurs réglées plus bas.

| Écran | Boutons | Cadre |
|---|---|---|
| {ui.gameUI.titleScreen} | oui | |
| {ui.gameUI.choices} | oui | |
| {ui.gameUI.pauseMenu} | oui | oui |
| {ui.gameUI.saveLoad} | oui | oui (les emplacements) |
| {ui.gameUI.history} | oui | |
| {ui.gameUI.options} | oui | |
| {ui.quickMenu.title} | oui | |
| {ui.gameUI.inventory} | oui | oui |
| {ui.gameUI.mapButton} | oui | |
| {ui.gameUI.notices} | | oui |
| {ui.gameUI.contentWarning} | oui | |
| {ui.gameUI.credits} | oui | |
| {ui.gameUI.chapters} | oui | |

Si vous choisissez **{ui.gameUIInspector.skinOwn}** sans encore prendre d’image, l’écran ne change pas.

![L’écran Menu pause : ses boutons et son cadre utilisent l’habillage général, et le panneau de droite montre les trois choix.](/novelworks-docs/screenshots/picture-skin-pause-menu.png)

### La boîte de dialogue

Quand la boîte de dialogue a un fond **{ui.gameUIInspector.color}** et que **{ui.gameUI.fontsColors}** a une image de cadre, la boîte utilise cette image de cadre. Sa section de fond propose alors **{ui.gameUIInspector.skinGeneral}** ou **{ui.gameUIInspector.skinNone}**. Quand la boîte utilise sa propre **{ui.gameUIInspector.image}**, c’est cette image qui l’emporte. Voir [Boîte de dialogue](/novelworks-docs/fr/game-ui/dialogue-box/).

## Une image de fond pour les écrans de menu

Ces écrans peuvent avoir une **{ui.gameUIInspector.skinBackground}** : {ui.gameUI.saveLoad}, {ui.gameUI.history}, {ui.gameUI.options}, {ui.gameUI.theEnd}, {ui.gameUI.contentWarning}, {ui.gameUI.credits} et {ui.gameUI.chapters}.

Choisissez un décor ou une image d’interface. Elle couvre tout l’écran, par-dessus la couleur de fond et sous les boutons et le texte. Si l’image n’a pas la forme de l’écran, ses bords sont coupés. Sans image, l’écran montre sa couleur de fond.

L’écran-titre a son propre réglage de fond. Voir [Écran-titre](/novelworks-docs/fr/game-ui/title-screen/).

## Cas particuliers et limites

- **Les anciens projets** gardent exactement le même aspect : un projet sans habillage en images garde ses couleurs partout.
- **Contraste élevé.** Un joueur qui active {rt.optionsScreen.highContrast} dans les options du jeu ne voit ni les images de l’habillage ni les images de fond : les boutons et les cadres reçoivent à la place un contour blanc, pour que tout reste facile à voir. Voir [Options et accessibilité](/novelworks-docs/fr/player/options-and-accessibility/).
- **Supprimer une image.** Si vous supprimez une image que l’habillage utilise, elle est retirée. Un écran qui l’avait comme image à part suit de nouveau l’habillage général.
- **Export.** Les images de l’habillage et les images de fond vont dans votre jeu exporté.
- **Modèles.** Un modèle peut garder votre habillage en images et vos images de fond, avec les images elles-mêmes. Voir [Modèles](/novelworks-docs/fr/game-ui/templates/).

## Pages liées

- [Polices et couleurs](/novelworks-docs/fr/game-ui/fonts-and-colors/)
- [Aperçu de l’interface du jeu](/novelworks-docs/fr/game-ui/game-ui-editor/)
- [Modèles](/novelworks-docs/fr/game-ui/templates/)
