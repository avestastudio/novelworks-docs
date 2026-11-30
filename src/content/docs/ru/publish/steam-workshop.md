---
title: "Публикация в Steam Workshop"
description: "Поделитесь историей в Steam Workshop через меню «Опубликовать», обновляйте её позже и узнайте, что происходит в демоверсии и в версии с itch.io."
---

В **версии NovelWorks для Steam** можно опубликовать историю в Steam Workshop. Тогда другие пользователи NovelWorks в Steam добавляют её в свою Библиотеку и читают в NovelWorks. Для публикации Steam должен быть открыт.

Игроки получают версию только для чтения. Окно публикации говорит об этом так: «{tx.workshop.publish.receiveText}»

## Меню «Опубликовать»

На верхней панели, рядом с **{ui.topBar.play}**, нажмите **{ui.workshop.menu.button}**. Откроется небольшое меню:

- **{ui.workshop.menu.publish}** открывает окно публикации. Когда история уже в Workshop, этот пункт называется **{ui.workshop.menu.update}**.
- **{ui.topBar.exportZip}** создаёт веб-версию игры. См. [Веб-экспорт](/novelworks-docs/ru/publish/web-export/).

![Меню «Опубликовать», открытое под кнопкой «Опубликовать» на верхней панели. Эта история уже опубликована, поэтому первый пункт предлагает её обновить.](/novelworks-docs/screenshots/publish-menu.png)

Пункт Workshop есть только в версии для Steam. Что вместо него показывают демоверсия и версия с itch.io, объяснено в конце этой страницы.

## Опубликовать историю

Выберите **{ui.workshop.menu.publish}**. Откроется окно **{ui.workshop.publish.title}**.

![Окно публикации: обложка слева, справа название, описание, жанры, вопрос о деликатном содержании и выбор, кто может видеть историю.](/novelworks-docs/screenshots/workshop-publish-window.png)

1. **Выберите обложку.** В разделе **{ui.workshop.publish.cover}** выберите один из двух вариантов:
   - **{ui.workshop.publish.coverPicture}**: нажмите на обложку, чтобы выбрать один из ваших фонов или CG, или **{ui.workshop.publish.noCover}**. Сначала NovelWorks берёт ваш первый фон или CG.
   - **{ui.workshop.publish.coverTitleScreen}**: NovelWorks запускает игру в фоне, без звука, и делает снимок её титульного экрана. Заставку «Сделано в NovelWorks», ваши вступительные картинки и предупреждение о содержании он пропускает сам. Если в проекте нет ни фона, ни CG, этот вариант выбран с самого начала.

   Обложка делается шириной не больше 1280 пикселей.
2. Проверьте **{ui.workshop.publish.titleLabel}**. Сначала там стоит название вашей игры. Оно может быть длиной до 128 символов.
3. Напишите **{ui.workshop.publish.description}**, до 8000 символов. Оно показывается в Steam.
4. Нажмите на метки **{ui.workshop.publish.genre}**, которые подходят вашей истории, сколько угодно: {ui.workshop.genre.Romance}, {ui.workshop.genre.Mystery}, {ui.workshop.genre.Comedy}, {ui.workshop.genre.Drama}, {ui.workshop.genre.Fantasy}, {ui.workshop.genre.Horror}, {ui.workshop.genre.SliceOfLife} или {ui.workshop.genre.SciFi}. Нажмите на метку ещё раз, чтобы убрать её.
5. **Ответьте на вопрос о деликатном содержании.** Ответ **обязателен**. Выберите **{ui.workshop.publish.sensitiveNo}** или **{ui.workshop.publish.sensitiveYes}** и отметьте хотя бы одну тему: {ui.contentWarning.topic.violence}, {ui.contentWarning.topic.blood}, {ui.contentWarning.topic.death}, {ui.contentWarning.topic.suicide}, {ui.contentWarning.topic.selfHarm}, {ui.contentWarning.topic.abuse}, {ui.contentWarning.topic.horror}, {ui.contentWarning.topic.sexualContent}, {ui.contentWarning.topic.drugs}, {ui.contentWarning.topic.strongLanguage}, {ui.contentWarning.topic.flashingLights}. При ответе «да» читатели видят эти темы в предупреждении, прежде чем история откроется в их Библиотеке.
6. Выберите, **{ui.workshop.visibility}**: **{ui.workshop.visibility.public}**, **{ui.workshop.visibility.friends}** или **{ui.workshop.visibility.private}**. Новая история начинает с варианта **{ui.workshop.visibility.public}**.
7. Нажмите **{ui.workshop.publish.publish}**.

Кнопка остаётся серой, пока форма не заполнена. Строка под формой говорит, чего не хватает, например: «{tx.workshop.publish.needSensitive}»

Внизу окна NovelWorks напоминает: «{tx.workshop.publish.agreement}»

### Пока идёт отправка

NovelWorks готовит игру («{tx.workshop.progress.preparing}»), отправляет её в Steam с полосой прогресса, затем пишет «{tx.workshop.progress.committing}» Не закрывайте NovelWorks до окончания. Одновременно отправляется только что-то одно.

Отправляется ваша игра, подготовленная так же, как при [веб-экспорте](/novelworks-docs/ru/publish/web-export/): только картинки, видео и звуки, которые использует игра, и никаких ваших личных рабочих данных.

### Когда всё готово

Окно сообщает: «{tx.workshop.result.storyPublished}» Оно также говорит, что история уже есть в разделе **{ui.myPublications.tab}** и что Steam может показать её другим во вкладке **{ui.discover.tab}** только через несколько минут.

- **{ui.workshop.result.viewOnSteam}** открывает страницу истории в Steam.
- **{ui.workshop.result.done}** закрывает окно.

Если обложку не удалось сделать, история всё равно публикуется, без обложки, и окно об этом сообщает. Позже можно выбрать другую обложку и обновить историю.

### Соглашение Steam Workshop

Steam просит каждого автора принять соглашение Steam Workshop. Если вы его ещё не приняли, окно сообщает: «{tx.workshop.result.agreement}» До этого Steam скрывает вашу историю.

## Обновить историю

Когда вы изменили историю, выберите **{ui.workshop.menu.update}** в меню «Опубликовать». Теперь окно называется **{ui.workshop.publish.updateTitle}** и начинает с того, что вы опубликовали в прошлый раз: название, описание, жанры, ответ о деликатном содержании и кто может видеть историю. Ничего не стирается. Обложка не запоминается: проверьте её, прежде чем нажать **{ui.workshop.publish.update}**, иначе ваш первый фон заменит обложку, выбранную раньше.

- Если хотите, заполните поле **{ui.workshop.publish.changeNote}** (например: «{tx.workshop.publish.changeNotePlaceholder}»).
- Нажмите **{ui.workshop.publish.update}**. Подписчики получат новую версию автоматически.

Полезно знать:

- NovelWorks запоминает **на этом компьютере**, какой публикацией в Workshop стал проект. На другом компьютере меню снова показывает **{ui.workshop.menu.publish}**, и публикация создаст новую историю. Чтобы обновить ту же историю с другого компьютера, используйте **{ui.myPublications.tab}** → **{ui.myPublications.edit}** и отметьте **{ui.myPublications.edit.sendGame}**.
- Обновить историю может только аккаунт Steam, который её опубликовал. Если вы вошли под другим аккаунтом, NovelWorks вместо этого опубликует новую историю.
- Если NovelWorks не знает, кто мог видеть историю в прошлый раз, нужно выбрать снова: «{tx.workshop.publish.needVisibility}» Сама по себе история никогда не становится общедоступной.
- История, для которой на сайте Steam выбрано **«скрыто из списков»**, показывается в NovelWorks как **{ui.workshop.visibility.private}**. Если оставить **{ui.workshop.visibility.private}**, она останется скрытой из списков, когда вы отправите новую версию или измените её данные.

### Опубликовать как новую историю

В окне обновления есть флажок **{ui.workshop.publish.asNew}**. Отметьте его, если история была удалена из Steam или если этот проект — копия другого. Создаётся новая история, а история, которая уже есть в Workshop, не меняется.

Если обновление не удалось, потому что Steam не смог его принять, окно предлагает ту же кнопку.

Изменить данные истории (название, описание, обложку, жанры, кто может её видеть), не отправляя игру заново, можно и в разделе **{ui.myPublications.tab}**. См. [Библиотека, Обзор и Мои публикации](/novelworks-docs/ru/publish/workshop-library/).

## Опубликовать с экрана проектов

Чтобы опубликовать проект, его не обязательно открывать.

- На экране проектов нажмите **…** в строке проекта (или щёлкните по ней правой кнопкой мыши) и выберите **{ui.workshop.menu.publish}**.
- Или в разделе **{ui.library.title}** нажмите **{ui.myPublications.publish}** во вкладке **{ui.myPublications.tab}** (или **{ui.discover.publish}** во вкладке **{ui.discover.tab}**, пока ни одна история не опубликована), затем выберите проект.

Откроется то же окно публикации. NovelWorks публикует **сохранённую** версию проекта, прочитанную из его папки. Проект не открывается и не меняется. В этом случае нельзя импортировать новую картинку для обложки: выберите ту, что уже есть в проекте, или снимок титульного экрана.

Если проект открыт в окне с несохранёнными изменениями, NovelWorks отказывает: «{tx.workshop.error.unsaved}»

## Если отправить не удалось

| Сообщение | Что делать |
|---|---|
| В папке assets проекта нет изображений или видео, которые использует история: … | Сообщение называет недостающие файлы. Импортируйте их снова, затем опубликуйте. В Steam ничего не отправлено. |
| {tx.workshop.error.steamClosed} | Откройте Steam и попробуйте снова. Если окно открылось, когда Steam был закрыт, в нём есть кнопка **{ui.workshop.retry}**. |
| {tx.workshop.error.steam} | Проверьте подключение. Для обновления можно также попробовать **{ui.workshop.publish.asNew}**. |
| {tx.workshop.error.export} | Сохраните проект и попробуйте снова. |
| {tx.workshop.error.notOwner} | Войдите в Steam под аккаунтом, который её опубликовал. |
| {tx.workshop.error.busy} | Дождитесь окончания текущей отправки. |
| {tx.workshop.error.unsaved} | Сохраните проект или опубликуйте его изнутри. |

История никогда не отправляется с недостающими файлами: игроки получили бы пустые фоны или видео.

## В демоверсии и в версии с itch.io

- **Демоверсия для Steam**: меню «Опубликовать» показывает **{ui.workshop.menu.publish}**, но этот пункт открывает окно с заголовком **{ui.workshop.demo.title}** и кнопками **{ui.demoLimit.continue}** и **{ui.demoLimit.wishlist}**. Ваши проекты откроются в полной версии без изменений.
- **Версия с itch.io и демоверсия с itch.io**: в меню «Опубликовать» есть только **{ui.topBar.exportZip}**. Чтобы поделиться игрой, см. [Веб-экспорт](/novelworks-docs/ru/publish/web-export/) и [Публикация на itch.io](/novelworks-docs/ru/publish/itch-io/).

## Шаблоны в Workshop

В Workshop можно также делиться шаблонами интерфейса игры. См. [Шаблоны](/novelworks-docs/ru/game-ui/templates/).

## Связанные страницы

- [Библиотека, Обзор и Мои публикации](/novelworks-docs/ru/publish/workshop-library/)
- [Предупреждение о содержании](/novelworks-docs/ru/game-ui/content-warning/)
- [Веб-экспорт](/novelworks-docs/ru/publish/web-export/)
- [Бесплатная демоверсия](/novelworks-docs/ru/getting-started/demo-edition/)
