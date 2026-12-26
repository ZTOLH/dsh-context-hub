[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Контекстдин марказ

Sad plugin: compaction, гьал ва анализ DSH bundle-да: сад install, ESM JavaScript build авач, малумат lokal SQLite-да.

## Функциялар

- Гьал: turn/end модель 5 quality критерийдиз авай structured memory SQLite-диз кьада
- Эл.ачух: keyword + FTS5 trigram, synonym, scope, вахт, vector; кьведлагьай step-диз «тек малумат» хьиз
- Compaction: DSH native, `compactor: hub` summarize() авур, резюме memory-диз
- Эл.ачух: вири log, seq, резюме, unfold
- Анализ ва audit: token, watermark, memory, soft delete, JSON export, graph, index
- Кьатӏ: 1200 token ва 4000 ms; 7 чӏалдин панел

## Ваддик Башлаву

Install: `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Marketplace → Add Index → Context Hub яки lokal папка /.tgz.
Reload: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Командаяр: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Талабар

DSH bundle; Node.js/npm; vector патал `cd embed && npm install --ignore-scripts`.

## Кьетӏен ахвар

- `parameters` / `output.schema` стандарт JSON Schema (`required: [...]`).
- Тамам документация docs/ ва docs/i18n/да ава.

## Лицензия ва рахмет

LICENSE; npm `dsh-context-hub`.

---

Вириrolysis Details, сиретар ва тафсифат патал [Китай чӏалдин сад-сад README](../../../README.md)

