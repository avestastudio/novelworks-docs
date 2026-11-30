---
title: Титры
description: Добавьте в игру бегущие титры на титульный экран, после концовки или в оба места.
---

«{ui.gameUI.credits}» добавляет в игру бегущие титры. Откройте «{ui.topBar.gameUI}» и выберите «{ui.gameUI.credits}» в списке экранов.

![Экран титров в интерфейсе игры: переключатели, ваши строки и предпросмотр.](/novelworks-docs/screenshots/game-ui-credits.png)

В новой игре титры отключены. Включите «{ui.credits.enabled}», чтобы начать.

## Где они показываются

В разделе «{ui.credits.where}» два независимых переключателя. Сначала оба включены.

- «{ui.credits.onTitleScreen}» добавляет на титульный экран кнопку «{rt.game.credits}».
- «{ui.credits.afterEnding}» запускает титры, когда игрок покидает концовку: [момент «Концовка»](/novelworks-docs/ru/branching/endings/) или [экран «{ui.gameUI.theEnd}»](/novelworks-docs/ru/game-ui/ending-screen/). Титульный экран идёт после них.

## Что в них написано

Титры начинаются с названия игры и её автора, взятых из [настроек проекта](/novelworks-docs/ru/getting-started/editor-settings/).

Затем идут «{ui.credits.lines}». Нажмите «{ui.credits.addLine}» и заполните:

- «{ui.credits.role}», например «Графика»;
- «{ui.credits.names}», по одному имени в строке.

Строк может быть до 30. Стрелки меняют их порядок, а пустая строка игнорируется.

«{ui.credits.madeWith}» сначала включено. Это можно отключить.

## Внешний вид

Можно задать «{ui.gameUIInspector.backgroundColor}», «{ui.gameUIInspector.textColor}» и «{ui.gameUIInspector.buttonStyle}». У этого экрана также есть выбор «{ui.gameUIInspector.skinChoiceButtons}» (по умолчанию картинка кнопок, заданная в «{ui.gameUI.fontsColors}», если она есть) и необязательная «{ui.gameUIInspector.skinBackground}», которая закрывает весь экран. Смотрите [Оформление картинками](/novelworks-docs/ru/game-ui/picture-skin/). «{ui.gameUIInspector.resetToDefault}» сбрасывает всю страницу, а не только внешний вид: ваши строки удаляются, а титры отключаются. NovelWorks сначала спрашивает, а «{ui.topBar.undo}» всё возвращает.

## В игре

Титры сами прокручиваются вверх и останавливаются в конце, когда последние строки ещё на экране. Кнопка «{rt.credits.back}» закрывает их, как и клавиши `Esc`, `Enter` и `Space`.

Если игрок попросил свою систему уменьшить анимацию, ничего не движется: показан весь список, который можно прокручивать. Предпросмотр в редакторе работает так же.
