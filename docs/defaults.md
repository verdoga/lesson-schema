# Начальные значения и значения по умолчанию

Редактор явно записывает обязательные параметры при создании объекта. При чтении существующего урока приложение сначала определяет [актуальное состояние](states.md). Начальные настройки не заменяют значения, которые уже выбрал автор.

| Область | Параметр | Значение |
|---|---|---|
| [Ревизия](revisions.md) | `@number` | Первая — `1`, далее с шагом `1` |
| Новая ревизия | `@finalized` | `false` |
| [Состояние с признаком удаления](states.md) | `@deleted` | `false` при отсутствии |
| [Страницы и ноды](nodes.md) | `hidden` | `false` при отсутствии |
| [Порядок](ordering.md) | `order` | `10`, `20`, `30` и далее |
| [Форматированный текст](formatted-text.md) | `@format` | `plain` при отсутствии |
| [Оценивание активности](settings.md) | `grading/type` | `none` |
| Оценивание активности | `grading/maximum`, `grading/passing-grade` | Не заданы. В режиме `points` редактор рассчитывает максимум |
| Завершение активности | `completion/mode` | `none` |
| Завершение активности | `require-view`, `require-grade`, `require-passing-grade`, `require-end` | `false` |
| Настройки активности, источники, ноды, страницы и ресурсы | [`tags`](states.md#теги) | Пустой список |
| [Компетенция](competencies.md) | `outcome` | `evidence` |
| Компетенция | `override-grade` | `false` |
| [Упражнение и шаг](exercises.md) | `passing-percent` | `50` для каждого |
| Упражнение с шагами | `step-mode` | `require-success` |
| Упражнение | `hint-visibility` | `on-failure` |
| Упражнение | `show-correct-answers`, `show-errors` | `true` |
| Упражнение | `allow-partial-submission` | `false` |
| Упражнение | `retry-mode` | `preserve` |
| Задания с поддержкой автопроверки | `autocheckable` | `true` |
| Задания с поддержкой автопроверки | `points` | `1` |
| [Вопрос](question.md) и [пропуски](gap-fill.md) | `case-sensitive`, `ignore-punctuation`, `ignore-extra-spaces` | `true` |
| [Свободный текст](free-text.md) | `min-words`, `max-words` | Без ограничений |
| [Утверждения](statement.md) | `mode` | `true-false` |
| Утверждения | `shuffle` | `false` |
| [Одиночный выбор](single-choice.md), [множественный выбор](multi-choice.md), [сопоставление](matching.md), [группировка](grouping.md), [упорядочивание](ordering-node.md) | `shuffle` | `true` |
| [Устная работа](speaking.md) | `mode` | `individual` |
| Устная работа | `swap-roles` | `true` для `pair` и `group` при наличии ролей, иначе `false` |
| Есть хотя бы один диалог со сценарием | `trainer-mode` | `optional`, один цикл |
| Устная работа без сценариев | `trainer-mode` | `disabled`, без `cycles` |
| Новый цикл | `show-own-lines`, `show-other-lines`, `allow-cue-replay` | `true` |
| Новый цикл | `reference-playback` | `unlimited` |
