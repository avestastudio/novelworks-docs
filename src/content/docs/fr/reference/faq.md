---
title: FAQ
description: Des réponses rapides aux questions les plus fréquentes.
---

## Pour commencer

**Faut-il savoir programmer ?** Non. NovelWorks est conçu pour ceux qui ne savent pas : vous construisez le jeu tel qu’il apparaît, et vous appuyez sur Jouer.

**À qui appartiennent mes jeux ?** À vous : « Vos jeux vous appartiennent, sans redevances », dit la fenêtre À propos. Les polices gratuites incluses dans vos jeux gardent leurs propres licences ouvertes.

**Dans quelles langues l’éditeur est-il disponible ?** Anglais, français, espagnol, portugais du Brésil, chinois simplifié, russe et japonais. Changez-la dans **{ui.menu.view} → Langue**. Votre histoire reste dans la langue où vous l’écrivez.

**Puis-je utiliser la démo pour faire un jeu complet ?** Vous pouvez tout essayer et y jouer dans l’éditeur, mais la démo limite certaines choses, comme le nombre de personnages et de sons, et elle exporte des jeux de 5 scènes ou moins. Voir [La démo gratuite](/novelworks-docs/fr/getting-started/demo-edition/) et [Licences et éditions](/novelworks-docs/fr/reference/licenses-and-editions/).

**Puis-je utiliser NovelWorks sur un Steam Deck ?** Oui, avec la version Steam : chaque écran s’adapte, et le clavier à l’écran de Steam s’ouvre par-dessus le champ de texte que vous touchez. Voir [Steam Deck](/novelworks-docs/fr/getting-started/steam-deck/).

## Votre travail

**Où est mon projet ?** Dans le dossier que vous avez choisi en le créant. Les réglages du projet l’indiquent sous « {tx.projectSettings.savedIn} ». Pour copier un projet, copiez tout le dossier.

**J’ai perdu une modification.** Essayez **{ui.topBar.undo}** (jusqu’à 200 étapes), puis **{ui.native.menu.file} → {ui.native.menu.restoreFromBackup}**. Voir [Enregistrement, sauvegardes de secours et annulation](/novelworks-docs/fr/getting-started/saving-and-undo/).

**J’ai supprimé une image, une scène ou une variable par erreur.** Appuyez sur **{ui.topBar.undo}**. Une image supprimée est conservée dans `backups/deleted-assets` et revient avec Annuler. Une scène ou une variable supprimée peut être annulée, et en attendant, les endroits qui l’utilisaient affichent des avertissements.

**Puis-je déplacer mon projet sur un autre ordinateur ?** Oui : copiez son dossier, puis ouvrez-le avec **{ui.native.menu.file} → {ui.native.menu.openProject}**.

## Écrire

**Pourquoi un personnage est-il encore à l’écran au moment suivant ?** Les personnages restent sur le plateau tant que vous ne les changez pas. Voir [Le plateau](/novelworks-docs/fr/concepts/stage/).

**Comment faire pour qu’un choix compte ?** Faites retenir quelque chose au jeu dans une option, puis utilisez un Si… ou une condition sur une option. Voir [Comment une histoire se ramifie](/novelworks-docs/fr/concepts/how-stories-branch/).

**Puis-je écrire toute mon histoire sous forme de texte ?** Oui : [le mode Script](/novelworks-docs/fr/writing/script-mode/), et [Importer et exporter un script](/novelworks-docs/fr/writing/import-a-script/).

**Puis-je ajouter de la musique, des bruitages ou des voix ?** Oui : importez des fichiers MP3, OGG ou WAV. Voir [Son et musique](/novelworks-docs/fr/writing/sound/).

**Un décor peut-il bouger ?** Oui : des images GIF et WebP animées, et des vidéos MP4 ou WebM (en boucle, sans son). Voir [Ambiance et décors animés](/novelworks-docs/fr/writing/ambience-and-animated-backgrounds/).

**Où garder les secrets de mes personnages et mes notes sur le monde ?** Dans le mode {ui.topBar.world}. Les joueurs ne le voient jamais : il n’est pas exporté. Voir [L’Univers](/novelworks-docs/fr/writing/universe/).

**Mes personnages peuvent-ils changer de vêtements ?** Oui. Voir [Tenues et garde-robe](/novelworks-docs/fr/writing/outfits/).

**Puis-je colorer ou faire trembler certains mots ?** Oui. Voir [Mettre en forme votre texte](/novelworks-docs/fr/writing/rich-text/).

**Puis-je ajouter des crédits ou des chapitres ?** Oui : [Crédits](/novelworks-docs/fr/game-ui/credits/) et [Chapitres](/novelworks-docs/fr/game-ui/chapters/).

**Puis-je utiliser ma propre police ?** Pas encore. Vous pouvez choisir parmi quatre polices. Voir [Polices et couleurs](/novelworks-docs/fr/game-ui/fonts-and-colors/).

## Tester et publier

**Comment tester à partir du milieu ?** Sélectionnez un moment et utilisez **{ui.leftPanel.playFromHere}**. Voir [Jouer, Jouer à partir d’ici, Tester la carte](/novelworks-docs/fr/testing/play/).

**Que signifient les avertissements ?** Voir [Problèmes : tous les avertissements](/novelworks-docs/fr/testing/problems/). Un avertissement ne vous empêche jamais de jouer ni d’exporter.

**Les joueurs doivent-ils installer quelque chose ?** Non. Un export web se joue dans n’importe quel navigateur, sur ordinateur et sur téléphone. Voir [Export web](/novelworks-docs/fr/publish/web-export/).

**Où vont les sauvegardes des joueurs ?** Dans leur navigateur, pour votre jeu. Elles sont conservées quand vous mettez le jeu à jour. Voir [Sauvegarder et charger](/novelworks-docs/fr/player/save-and-load/).

## Problèmes

**L’export est verrouillé.** Dans la version complète, activez NovelWorks : **{ui.native.role.help} → {ui.native.menu.activateNovelWorks}**. Voir [Dépannage et messages](/novelworks-docs/fr/reference/troubleshooting/).

**Autre chose ne va pas.** Voir [Dépannage et messages](/novelworks-docs/fr/reference/troubleshooting/), ou [signalez un bug](/novelworks-docs/fr/reference/report-a-bug/).
