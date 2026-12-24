# Ревизии урока

- [revision-number.xsd](revision-number.xsd) — Положительное целое число без знака плюса и ведущих нулей. Используется для номера ревизии и ссылок на неё.
- [revision.xsd](revision.xsd) — Требует атрибуты `number` и `finalized`, поля `created-at`, `updated-at`, `generator` и `generator-version`. Допускает `finalized-at`, `author`, `comment` и `restored-from`. Порядок полей произвольный.
- [README.md](README.md) — Описание содержимого этого каталога.
