# Ошибки в полях метаданных

Каждый пример проверяет отдельное ограничение на значение или структуру поля `meta`.

- [created-at-calendar.xml](created-at-calendar.xml) — **Отклонить.** Дата 29 февраля 2026 года не существует.
- [created-at-missing-zone.xml](created-at-missing-zone.xml) — **Отклонить.** У времени создания отсутствует часовой пояс.
- [description-nested.xml](description-nested.xml) — **Отклонить.** В описание вложен элемент `p`, разрешён только текст.
- [document-id-cyrillic.xml](document-id-cyrillic.xml) — **Отклонить.** Первая буква `А` кириллическая, допустимы только заглавные латинские буквы и цифры.
- [document-id-long.xml](document-id-long.xml) — **Отклонить.** В идентификаторе пять символов вместо четырёх.
- [document-id-lowercase.xml](document-id-lowercase.xml) — **Отклонить.** Идентификатор содержит строчную `a`, буквы должны быть заглавными.
- [document-id-separator.xml](document-id-separator.xml) — **Отклонить.** Дефис в идентификаторе запрещён.
- [document-id-short.xml](document-id-short.xml) — **Отклонить.** В идентификаторе три символа вместо четырёх.
- [document-id-whitespace.xml](document-id-whitespace.xml) — **Отклонить.** Пробел перед `A7F2` нарушает формат четырёхсимвольного кода.
- [generator-empty.xml](generator-empty.xml) — **Отклонить.** У программы отсутствует название.
- [generator-version-empty.xml](generator-version-empty.xml) — **Отклонить.** Строка версии программы пуста.
- [generator-version-whitespace.xml](generator-version-whitespace.xml) — **Отклонить.** В версии программы есть пробел.
- [generator-whitespace.xml](generator-whitespace.xml) — **Отклонить.** Название программы состоит только из пробелов.
- [language-empty.xml](language-empty.xml) — **Отклонить.** Код языка пуст.
- [language-invalid-format.xml](language-invalid-format.xml) — **Отклонить.** В коде `en_US` используется подчёркивание вместо дефиса.
- [resource-dir-empty.xml](resource-dir-empty.xml) — **Отклонить.** Контейнер `resource-dir` должен содержать хотя бы одну запись `entry`.
- [resource-dir-unknown-child.xml](resource-dir-unknown-child.xml) — **Отклонить.** В `resource-dir` помещён `path`, допустимы только элементы `entry`.
- [resource-dir/](resource-dir/) — Проверки записей каталогов ресурсов и их типов.
- [subtitle-nested.xml](subtitle-nested.xml) — **Отклонить.** Подзаголовок содержит вложенный элемент `b`, разрешён только текст.
- [title-empty.xml](title-empty.xml) — **Отклонить.** Название урока пустое.
- [title-whitespace.xml](title-whitespace.xml) — **Отклонить.** Название урока состоит только из пробелов.
- [updated-at-invalid-offset.xml](updated-at-invalid-offset.xml) — **Отклонить.** Смещение `+15:00` превышает предел `+14:00`.
- [updated-at-missing-zone.xml](updated-at-missing-zone.xml) — **Отклонить.** У времени изменения отсутствует часовой пояс.
- [README.md](README.md) — Описание содержимого этого каталога.
