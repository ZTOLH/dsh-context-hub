[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

#  ⁇ Context Hub

 ⁇ ️ ⁇ ️ ⁇ One plugin that brings compaction, memory and insights together in a single DSH bundle: install once, pure ESM JavaScript on the host with no build step, and data stored in local SQLite. ⁇ ️ ⁇ 

## Faka'aonga'i

-  ⁇ Memory: at turn/end, the current model extracts structured memories that pass 5 quality criteria before being written to SQLite
-  ⁇ Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
-  ⁇ Retrieval quality: context_hub_probe tests top-k hit rate with self-generated queries; context_Hub_explain gives per-item score breakdowns
-  ⁇ Governance: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
-  ⁇ Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ( ⁇ ) and stores summaries as searchable memories
-  ⁇ ️ ⁇ ️ ⁇ 🏻 ⁇ ️ ⁇ 🏼 ⁇ 🏼 ⁇ ️ ⁇ ♀️ ⁇ ♂️ ⁇ 🏼
-  ⁇ ️ Insights and audit: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
-  ⁇ Hard budget: a single recall injection is capped at 1200 tokens and 4000 ms; on timeout nothing is injected and only recall-timeout is logged

## Fakahingoa ʻo e Faʻahinga

 ⁇ ⁇ ⁇ N/m2
 ⁇ ️ ⁇ ️ ⁇ 🏻 ⁇ ️ ⁇ 🏼 ⁇ ️ ⁇ 
 ⁇ ⁇ ⁇: ⁇ 
 ⁇ `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Requirements

 ⁇ DeepSeek Harness with bundle support; Node.js/npm for installation; local vectors require `cd embed && npm install --ignore-scripts`.

## Fakahinohino

-  ⁇ `parameters` / `output.schema` in ctx.tools.register must be standard JSON Schema (array `required: [...]`).
-  ⁇ The full documentation and specifications are available in Simplified Chinese and English under docs/ and docs/ i18n/.

## Laiseni mo e ngaahi totongi

 ⁇ See LICENSE in the repository; published on npm as dsh-context-hub.

---

ʻI he ngaahi fakamatala lahi ange, screenshots mo e ngaahi tohi ngāue kotoa pē, vakai ki [Full Simplified Chinese README](../../../README.md)

