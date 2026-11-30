# Traductions à faire relire par des natifs

Les 73 pages anglaises sont traduites en 6 langues (fr, es, pt-BR, zh-CN, ru, ja) par Claude, puis relues par un second agent indépendant par langue (termes, liens, chiffres, anglais oublié). **Aucune n'a été relue par une personne native.**
Les **noms de boutons** ne sont pas tapés à la main : ils viennent des catalogues de l'éditeur (`data/ui/`), donc ils sont exacts. À relire : le ton et les phrases d'explication.

## État par langue
| Langue | Pages | Relecture agent indépendant | Relue par un natif |
|---|---|---|---|
| fr | 73/73 | oui | non |
| es | 73/73 | oui | non |
| pt-BR | 73/73 | oui | non |
| zh-CN | 73/73 | oui | non |
| ru | 73/73 | oui | non |
| ja | 73/73 | oui | non |

Limite honnête : les relecteurs n'ont pas tout lu ligne à ligne (es ≈ 60 %, ja : surtout par scripts ; zh-CN lu en entier mais comparé à l'anglais seulement en cas de doute). Les chiffres et limites ont été comparés par script : identiques à l'anglais.

## Mots choisis (une seule traduction par notion, tirée du catalogue de l'éditeur)
| Notion | es | pt-BR | zh-CN | ja |
|---|---|---|---|---|
| scène | escena | cena | 场景 | シーン |
| moment | momento | momento | 片段 | カット |
| scène à l'écran (stage) | escenario / « en escena » | palco / « em cena » | 舞台 / 在台上 | ステージ |
| décor | fondo | cenário | 背景 | 背景 |
| zone | zona | zona | 区域 | エリア |
| fin | Final | final | 结局 | エンディング |
| mode Script | modo Guion | modo Roteiro | 剧本模式 | スクリプトモード |

(fr et ru : voir `data/glossary/fr.md` et `data/glossary/ru.md`.)

## Doutes à trancher avec un natif
- **Vocabulaire « stage »** : le catalogue de l'éditeur mélange deux mots dans plusieurs langues (es escenario/en escena, zh 舞台/在台上, ja ステージ/舞台 corrigé). Un mot par langue a été imposé aux pages ; vérifier que les pages « Les personnages restent en scène » sonnent juste.
- **fr** : « plateau » (catalogue : « Sur le plateau ») vs « en scène » pour le stage ; « décor » vs « arrière-plan » (catalogue ≈ 21/32) ; « roman visuel » (docs) vs « visual novel » (app) ; le catalogue tutoie (« Tes choix… »), les pages vouvoient ; ton parfois formel (« Servez-vous-en »).
- **es** : « Entrada » (élément de menu), « tira » (bande) peu usuels ; « recorrido guiado » (didacticiel) et « visita guiada por el editor » (page) très proches.
- **pt-BR** : « recursos » désigne à la fois Assets et Fonctions (ambigu dans le catalogue) ; « Criado com » / « Feito com » pour le même écran, tels que dans le catalogue ; ton « te / seu » un peu familier ; « visual novel » au masculin.
- **zh-CN** : 笔记 (prose) vs 备注 (messages du catalogue) mélangés ; 片段 vs 时刻 (messages cités tels quels) ; 玩家 vs 你 ; 游玩 vs 试玩.
- **ja** : 小道具 (type de ressource) vs 小物 (inspecteur) ; 物語 vs ストーリー ; ton です・ます dense sur les pages Exploration et Script ; le catalogue mélange ゾーン et エリア (les messages cités du panneau Problèmes disent encore ゾーン) ; ：/: dans les titres.
- **ru** : le catalogue mélange « на сцене » et « на площадке » (les pages disent « на сцене ») ; « Эмоция » (glossaire) vs « выражение » (messages du Script) ; « Сделано в / Создано в NovelWorks » (écran) à choisir ; « заставка » désigne à la fois splash et intro ; « Ресурсы » à côté de « картинки ».
- **Liens** : les liens courts en milieu de phrase (« Si… », « mode Guion ») ne reprennent pas le titre complet de la page cible, volontairement.
- **Tableaux générés** (raccourcis, mots du Script) : la page anglaise est générée par `scripts/gen-reference.mjs` ; les versions traduites sont maintenues à la main (le générateur ne les touche pas). Le mot « or » du raccourci Rétablir et les en-têtes « Word for » sont traduits dans les pages, pas dans le générateur.

## Titres ajoutés par Claude (non relus)
« Key ideas » → fr « Les idées clés », es « Ideas clave », pt-BR « Ideias-chave », zh-CN « 核心概念 », ru « Ключевые идеи ». Titre « Your first visual novel » (ancien : « Make your first visual novel in 15 minutes »).

## Texte hors catalogue
- « Export for Web… » : désormais dans le catalogue de l'éditeur, identique en anglais dans les 7 langues (demande de l'utilisateur) ; plus d'avertissement « pending merge ».
- Pages mises à jour le 2026-11-07 dans les 6 langues par un agent (import, collage entre projets, inventaire) : non relues par un second agent.
- Les captures d'écran et schémas sont en anglais pour toutes les langues (décision de l'utilisateur).
- Les mots du Script dans les exemples de code ne sont pas traduits (l'éditeur comprend tous les mots) ; la page « Script syntax in 7 languages » donne chaque langue.

## Lot du 26 novembre 2026

La page Univers et les mises à jour des pages Visite de l’éditeur, Projets, Sauvegardes et Export web sont disponibles dans les sept langues du site. Les libellés de l’interface proviennent du catalogue de l’éditeur Steam. Les six traductions de ce lot restent à relire par des personnes natives.

## Mise à jour du 2026-11-30 (Workshop, modèles, habillage, animations, cinématiques, Univers, Steam Deck)
8 pages nouvelles et 34 pages mises à jour, traduites par un agent par langue (contrôle `check-one` OK partout). **Non relues par un natif ni par un second agent ligne à ligne.**
- **Tous** : les citations de l'app non balisées (tableaux de messages de web-export, steam-workshop, workshop-library) sont recopiées du catalogue à la main : à comparer au catalogue. « Made with NovelWorks » reste en anglais dans certaines langues, traduit dans d'autres (comme les pages existantes). « unlisted » (visibilité Steam) : vérifier le mot de Steam dans chaque langue. Le catalogue tutoie parfois, les pages vouvoient (fr, ru).
- **fr** : « Habillage en images » ; « look » (catalogue) et « apparence » (texte) : un seul mot ? ; « Frise du temps » ; « accord du Steam Workshop » ; « non répertoriée (unlisted) » ; accord de « un {Bouton sous la souris} ».
- **es** : « Aspecto con imágenes » (long) ; « estilo » (Nouveau projet) vs « aspecto » (modèles) ; « vídeo » accentué comme l'app ; « una Steam Deck » au féminin ; « oculta (unlisted) » ; accord « el estilo Clásica ».
- **pt-BR** : « Visual com imagens » ; « o Steam » dans les pages, « a Steam » dans certains messages de l'app ; phrase lourde dans steam-workshop (« lembra… como qual item ») ; deux lignes « Modelos » dans le glossaire.
- **zh-CN** : 世界观, 资料库 (sonne « base de données »), 创意工坊, 不公开列出, 图片皮肤 ; 存档栏位/存档位 à unifier ; 50 % vs 50%. **Erreur dans le catalogue de l'éditeur** : `discover.sort.mostPlayed` = 最多人玩 (« les plus joués ») alors que l'anglais dit « les plus ajoutés ».
- **ru** : « Оформление картинками », « Видеоролик », « Стиль/Шаблон », « анкета », « скрыто из списков », « деликатное содержание » ; génitifs « Персонажа/Фона » dans Univers.
- **ja** : titres choisis (ムービー, 画像スキン, 世界観…) ; 製品版 / フル版 mélangés selon les pages ; le catalogue mélange 会話ボックス/ダイアログボックス, お知らせ/通知, フォルダ/フォルダー, ライブラリ/ライブラリー ; 限定公開(unlisted).
