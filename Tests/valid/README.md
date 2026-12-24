# Корректные примеры — структура урока

- [.gitkeep](.gitkeep) — Служебный файл для сохранения каталога в Git. В проверке XML не участвует.
- [competencies-frameworks.xml](competencies-frameworks.xml) — **Принять.** Одинаковые коды компетенций допустимы в разных справочниках.
- [competencies-history.xml](competencies-history.xml) — **Принять.** Ревизия 2 наследует обе привязки. В ревизии 3 аудирование снято, грамматика сохранена с прежним порядком.
- [competencies/](competencies/) — Состояния списка компетенций активности.
- [lesson-competencies.xml](lesson-competencies.xml) — **Принять.** Секция `competencies` следует за реестром ресурсов.
- [lesson.xml](lesson.xml) — **Принять.** Минимальный урок с одной ревизией и обязательными полями.
- [meta-complete.xml](meta-complete.xml) — **Принять.** Заполнены все поля состояния метаданных.
- [meta-inheritance.xml](meta-inheritance.xml) — **Принять.** Вторая ревизия наследует первое состояние. В третьей меняется заголовок и исчезает подзаголовок.
- [meta/](meta/) — Проверки идентификатора и состава состояния метаданных.
- [resources-linked.xml](resources-linked.xml) — **Принять.** Аудио ссылается на субтитры VTT и расшифровку TXT в том же реестре.
- [resources-minimal.xml](resources-minimal.xml) — **Принять.** Один ресурс с обязательными полями.
- [resources/](resources/) — Реестр ресурсов и идентификаторы.
- [revisions-history.xml](revisions-history.xml) — **Принять.** При полном откате в ревизии 3 записано отдельное состояние с содержимым ревизии 1.
- [revisions/](revisions/) — Проверки полей и номеров ревизий.
- [types/](types/) — Проверки общих типов данных.
- [README.md](README.md) — Описание содержимого этого каталога.
