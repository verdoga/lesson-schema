# Общие типы данных

- [date-time-timezone.xsd](date-time-timezone.xsd) — `DateTimeTimezoneType` — дата и время с обязательным часовым поясом (`Z` или смещение).
- [file-name.xsd](file-name.xsd) — `FileNameType` — исходное имя без разделителей пути. Одних пробелов и точек недостаточно.
- [formatted-text.xsd](formatted-text.xsd) — `FormattedTextType` — текст хотя бы с одним непробельным символом. Атрибут `format` по умолчанию равен `plain`. HTML передаётся как текст в CDATA или с экранированием. XSD не проверяет разметку внутри строки.
- [media-type.xsd](media-type.xsd) — `MediaType` — MIME-тип в формате `тип/подтип` без параметров, например `image/svg+xml`.
- [non-blank-string.xsd](non-blank-string.xsd) — `NonBlankStringType` — строка хотя бы с одним непробельным символом.
- [non-whitespace-string.xsd](non-whitespace-string.xsd) — `NonWhitespaceStringType` — непустая строка без пробельных символов.
- [order.xsd](order.xsd) — `OrderType` — положительное целое число для позиции объекта. Допустимы пропуски между позициями.
- [sha256.xsd](sha256.xsd) — `Sha256Type` — 64 шестнадцатеричных символа в нижнем регистре.
- [strict-boolean.xsd](strict-boolean.xsd) — `StrictBooleanType` — только `true` и `false`, числовые записи запрещены.
- [tags.xsd](tags.xsd) — Список из одного или нескольких элементов `tag`. Каждый содержит хотя бы один непробельный символ.
- [text-format.xsd](text-format.xsd) — `TextFormatType` — обычный текст (`plain`) или фрагмент HTML (`html`).
- [timecode.xsd](timecode.xsd) — `TimecodeType` — время от начала записи в формате `HH:MM:SS.mmm`. Часы занимают не менее двух цифр, минуты и секунды от 00 до 59, миллисекунды ровно три цифры.
- [README.md](README.md) — Описание содержимого этого каталога.
