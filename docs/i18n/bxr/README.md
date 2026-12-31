[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Контекстно хаб

Энээнһээ гадна, SQLite-тэй хамта хэрэглэгдэдэг зарим функцэнүүд: нэгдэмэл DSH бундельда компактность, память ба ойлгосоо оруулдаг нэгэн плагин; нэгэтэ суулгаха, ESM JavaScript хостодоо бүтэхэ шатагүйгээр, болон датанууд локальна SQLit-дэ хадгалагдана.

## Түнхэнэй

- Memory: at turn/end, the current model extracts structured memories that pass 5 quality criteria before being written to SQLite
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; inserted into the next step as reference only
- ниитын_хэбшэлгэ: context_hub_probe туршана top-k hit rate self-generated queries; context_Hub_Explain үгэнэ per-item score breakdowns
- Захиргаа: сесси/проекты/глобальные уровни, TTL архивирование, способность выселения и конфликт заменяет
- Compression: reuses native DSH compaction; with compactor: hub it wraps summarize() and stores summaries as searchable memories
- Folded-range restoration: сэгнэдэг бүхэли сессиин лог, hайншье һаа folded ranges багтаажа, ба оршуулгын текст seq range, summary or reversible unfolding
- Интуициа ба аудит: контекстна нүлөө болон бүхэл тоонууд, композициин бэдэрэлтэ, output reserve, watermark, folded ranges, мүнөө үеын компактизация, эмээлгэтэ бүтэсэнүүд, мэдээнэй индекс, үнэ ханшын curve, soft delete, audit chain and JSON export
- Hard budget: single recall injection is capped at 1200 tokens and 4000 ms; on timeout nothing is injected and only call-timeout is logged

## Шэнэхээн

_Суулгаха (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Һургуулиин ниитын болон гэр бүлын архивууд, hуралсалай байгуулганууд, бусад эмхинүүд, олониитын ба хувийн сэсэрлигүүд, мүн бусад газарнуудта дансануудые хадхадаг.
Эхидэнь заһабарилхаһаа хойшо дахин ачаалха: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
1-дэхи, 2-д `/context-hub compact` охи, `/context-hub status` 3-дахи `/context-hub review` ба 4-дэхи `/context-hub forget/supersede/audit/log/export` хороонууд.

## Бүтэгдэл

DeepSeek Harness with bundle support; Node.js/npm для установки; местные векторы требуют `cd embed && npm install --ignore-scripts`.

## Номууд

- `parameters` `output.schema` / in ctx.tools.register гэбэл, стандарт JSON Schema (arr `required: [...]` ay Z2Z).
- Бүхы документаци болон спецификацинууд үргэн дэлгэрэнгы буряадаар ба англиар docs/ and docs /i18n/ дээрэ бии.

## Лиценз ба шагналнууд

LICENSE-эй репозиториин харуул; npm дээр dsh-context-hub гэжэ гаргаһан.

---

Тоон баримтанууд, зурагууд болон бусад дэлгэрэнгы мэдээнүүдые харахада, үзэхэ хэрэгтэй [Түнхэн уянгаталан бэшэһэн хятад README](../../../README.md)

