[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

A plugin that brings compaction, memory and insights together in a single DSH bundle: install once, pure ESM JavaScript on the host with no build step, and data stored in local SQLite.

## Функции

- Мемори: at turn/end, the current model extracts structured memories that pass 5 quality criteria before being written to SQLite (Memoria: a turno / endorse, el modelo actual extrae memorias estructuradas que pasan 5 criterios de calidad antes de ser escritas al SQL)
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Kвалитет на извличање: context_hub_probe тестира топ-к хит рата со самогенерирани запитувања; context_Hub_Explain дава по-итеме резултатски разбивки
- Governance: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
- Compression: reuses native DSH compaction; with compactor: hub it wraps summarize() and stores summaries as searchable memories
- Folded-range restoration: searches the full session log including folded ranges, and restores original text by seq range, summary or reversible unfold
- Insights and audit: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Hard budget: a single recall injection is capped at 1200 tokens and 4000 ms; on timeout nothing is injected and only recall-timeout is logged

## Quick Start

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Или via Marketplace -> Add Index -> Context Hub; локални директории и.tgz архива со зависимости исто така се поддържат.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Командаш: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Рекомендации

DeepSeek Harness with bundle support; Node.js/npm for installation; local vectors require `cd embed && npm install --ignore-scripts`.

## Ноты

- `parameters` / `output.schema` in ctx.tools.register must be standard JSON Schema (array `required: [...]`).
- Full documentation and specifications are available in Simplified Chinese and English under docs/ и docs / i18n /.

## Licence & Credits

See LICENSE in the repository; published on npm as dsh-context-hub.

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

