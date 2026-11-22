# BPMN 2.0 — основной процесс AVGALAXY (витрина)

Канон детализации — private VIP `architecture/bpmn-core-process.md`.

**Процесс:** требования → сужение ТЗ → (опц.) варианты → проверка → human decision → snapshot.

```mermaid
flowchart TB
  start([Старт]) --> ingest[Вход IFC из CAD]
  ingest --> pack[Пакет аватара]
  pack --> tz[ТЗ: сузить рамки]
  tz --> varQ{Варианты?}
  varQ -->|да| var[VAR: кандидаты в рамках]
  varQ -->|нет| check[Проверка criteria]
  var --> check
  check --> human{Human decision}
  human -->|ok| snap[Новый snapshot]
  human -->|нет| fix[Править модель/ТЗ]
  fix --> pack
  snap --> end([Исход для Sponsor])
```

Модули: CONN · BUILD · TZ · VAR · BASE · IDS · CALC · HUB.
