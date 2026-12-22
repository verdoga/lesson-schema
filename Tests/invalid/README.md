# Ошибки структуры урока

Документы синтаксически корректны, но нарушают правила для `lesson` или `meta`. Для каждого примера указана причина отказа.

- [.gitkeep](.gitkeep) — Служебный файл для сохранения каталога в Git. В проверке XML не участвует.
- [lesson-duplicate-meta.xml](lesson-duplicate-meta.xml) — **Отклонить.** Секция `meta` повторяется, допускается ровно одна.
- [lesson-empty-version.xml](lesson-empty-version.xml) — **Отклонить.** Значение `version` пустое, требуется `2.0`.
- [lesson-future-version.xml](lesson-future-version.xml) — **Отклонить.** Версия `2.1` не соответствует фиксированной версии `2.0`.
- [lesson-misplaced-title.xml](lesson-misplaced-title.xml) — **Отклонить.** Элемент `title` расположен непосредственно в `lesson`, его место внутри `meta`.
- [lesson-missing-meta.xml](lesson-missing-meta.xml) — **Отклонить.** Отсутствует обязательная секция `meta`.
- [lesson-missing-namespace.xml](lesson-missing-namespace.xml) — **Отклонить.** У корня отсутствует пространство имён Language Lesson.
- [lesson-missing-version.xml](lesson-missing-version.xml) — **Отклонить.** У `lesson` отсутствует обязательный атрибут `version`.
- [lesson-nested.xml](lesson-nested.xml) — **Отклонить.** Внутри `lesson` вложен второй `lesson`, допустимый только в корне.
- [lesson-wrong-root.xml](lesson-wrong-root.xml) — **Отклонить.** Корневой элемент `course` не объявлен в схеме.
- [lesson-wrong-version.xml](lesson-wrong-version.xml) — **Отклонить.** Устаревшая версия `1.0` не соответствует обязательной версии `2.0`.
- [meta-duplicate-created-at.xml](meta-duplicate-created-at.xml) — **Отклонить.** Поле `created-at` повторяется, допустимо только одно вхождение.
- [meta-duplicate-description.xml](meta-duplicate-description.xml) — **Отклонить.** Поле `description` повторяется, допустимо только одно вхождение.
- [meta-duplicate-document-id.xml](meta-duplicate-document-id.xml) — **Отклонить.** Поле `document-id` повторяется, допустимо только одно вхождение.
- [meta-duplicate-generator-version.xml](meta-duplicate-generator-version.xml) — **Отклонить.** Поле `generator-version` повторяется, допустимо только одно вхождение.
- [meta-duplicate-generator.xml](meta-duplicate-generator.xml) — **Отклонить.** Поле `generator` повторяется, допустимо только одно вхождение.
- [meta-duplicate-language.xml](meta-duplicate-language.xml) — **Отклонить.** Поле `language` повторяется, допустимо только одно вхождение.
- [meta-duplicate-resource-dir.xml](meta-duplicate-resource-dir.xml) — **Отклонить.** Поле `resource-dir` повторяется, допустимо только одно вхождение.
- [meta-duplicate-subtitle.xml](meta-duplicate-subtitle.xml) — **Отклонить.** Поле `subtitle` повторяется, допустимо только одно вхождение.
- [meta-duplicate-title.xml](meta-duplicate-title.xml) — **Отклонить.** Поле `title` повторяется, допустимо только одно вхождение.
- [meta-duplicate-updated-at.xml](meta-duplicate-updated-at.xml) — **Отклонить.** Поле `updated-at` повторяется, допустимо только одно вхождение.
- [meta-empty.xml](meta-empty.xml) — **Отклонить.** В пустой секции `meta` нет обязательных полей.
- [meta-misplaced-entry.xml](meta-misplaced-entry.xml) — **Отклонить.** Элемент `entry` помещён прямо в `meta` без контейнера `resource-dir`.
- [meta-missing-created-at.xml](meta-missing-created-at.xml) — **Отклонить.** Отсутствует обязательное поле `created-at`.
- [meta-missing-document-id.xml](meta-missing-document-id.xml) — **Отклонить.** Отсутствует обязательное поле `document-id`.
- [meta-missing-generator-version.xml](meta-missing-generator-version.xml) — **Отклонить.** Отсутствует обязательное поле `generator-version`.
- [meta-missing-generator.xml](meta-missing-generator.xml) — **Отклонить.** Отсутствует обязательное поле `generator`.
- [meta-missing-language.xml](meta-missing-language.xml) — **Отклонить.** Отсутствует обязательное поле `language`.
- [meta-missing-title.xml](meta-missing-title.xml) — **Отклонить.** Отсутствует обязательное поле `title`.
- [meta-missing-updated-at.xml](meta-missing-updated-at.xml) — **Отклонить.** Отсутствует обязательное поле `updated-at`.
- [meta-unknown-element.xml](meta-unknown-element.xml) — **Отклонить.** Поле `revision` не входит в состав `meta`.
- [meta/](meta/) — Проверки значений полей метаданных.
- [README.md](README.md) — Описание содержимого этого каталога.
