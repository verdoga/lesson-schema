# Ошибки в записях ресурсов

Примеры проверяют содержимое `entry` и обязательный атрибут `type`.

- [entry-missing-type.xml](entry-missing-type.xml) — **Отклонить.** У записи отсутствует обязательный атрибут `type`.
- [entry-nested.xml](entry-nested.xml) — **Отклонить.** Путь записан во вложенном элементе `path`, требуется текст внутри `entry`.
- [resource-type-case.xml](resource-type-case.xml) — **Отклонить.** Значение `Audio` отличается регистром от допустимого `audio`.
- [resource-type-empty.xml](resource-type-empty.xml) — **Отклонить.** Пустое значение `type` отсутствует в перечне категорий.
- [resource-type-unknown.xml](resource-type-unknown.xml) — **Отклонить.** Значение `music` отсутствует в перечне категорий.
- [README.md](README.md) — Описание содержимого этого каталога.
