# Допустимые значения метаданных

Примеры показывают допустимые значения отдельных полей в составе полного XML-документа.

- [created-at-offset.xml](created-at-offset.xml) — **Принять.** Смещение `+03:00` допустимо вместо `Z`.
- [description-multiline.xml](description-multiline.xml) — **Принять.** Описание может занимать несколько строк.
- [document-id-digits.xml](document-id-digits.xml) — **Принять.** Код `0007` сохраняет ведущие нули.
- [document-id-leading-digit.xml](document-id-leading-digit.xml) — **Принять.** Идентификатор `9ABC` может начинаться с цифры.
- [document-id-letters.xml](document-id-letters.xml) — **Принять.** Четырёх заглавных латинских букв `ABCD` достаточно.
- [generator-unicode.xml](generator-unicode.xml) — **Принять.** Название программы может содержать кириллицу и пробелы.
- [generator-version-prerelease.xml](generator-version-prerelease.xml) — **Принять.** Версия `2.0.0-beta.1` может содержать суффикс предварительного выпуска.
- [language-regional.xml](language-regional.xml) — **Принять.** Код `en-GB` включает регион.
- [resource-dir-multiple.xml](resource-dir-multiple.xml) — **Принять.** Два разных каталога могут иметь один тип `audio`.
- [resource-dir/](resource-dir/) — Проверки записей каталогов ресурсов и их типов.
- [subtitle-only.xml](subtitle-only.xml) — **Принять.** Подзаголовок допустим без описания.
- [title-unicode.xml](title-unicode.xml) — **Принять.** Название содержит кириллицу и экранированный амперсанд `&amp;`.
- [updated-at-fractional.xml](updated-at-fractional.xml) — **Принять.** Время изменения может содержать доли секунды.
- [README.md](README.md) — Описание содержимого этого каталога.
