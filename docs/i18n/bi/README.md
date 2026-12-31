[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Wan plugin we i bringa compaction, memory mo insights wetem ol wan DSH bundle: install blong wan taem, pure ESM JavaScript on the host from no build step, and data saved in local SQLite.

## Feature

- Memori: long turn/ending, ol model ya i stap extractem memori blong oli pas 5 kriteria blong kwaliti taem oli no bin save mekem.
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Quality of retrieval: context_hub_probe tests top-k hit rate with self-generated queries; context_Hub_Explain gives per-item score breakdowns
- Governance: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
- Compression: i mekem reuse native DSH compaction; with compactor: hub it wraps summarize() and stores summaries as searchable memories
- Folded-range restoration: i mekem search long ol full session log, mo i restore original text by seq range, summary or reversible unfold
- Insights and audit: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Hard budget: wan 1 recall injection i gat kapet blong 1200 tokens and 4000 ms; long timeout noting, nothing i injected mo nomo recall-timeout i logged

## Start

Instalem (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Mo long Marketplace -> Add Index -> Context Hub; local directories and.tgz archives with dependencies are also supported.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
100% `/context-hub compact` `/context-hub status` Z `/context-hub review` TP, `/context-hub forget/supersede/audit/log/export`, ZT3Z.

## Requirements

DeepSeek Harness with bundle support; Node.js/npm for installation; local vectors require `cd embed && npm install --ignore-scripts`.

## Not blong

- `parameters` / `output.schema` in ctx.tools.register i mas blong mekem JSON Schema (array `required: [...]`).
- Full documentation and specifications are available in Simpled Chinese and English under docs/ and docs /i18n/.

## Lisensi mo Credits

Look LICENSE long repository; published on npm as dsh-context-hub.

---

For more details, screenshots and full documentation, see the [Full Simplified Chinese README](../../../README.md)

