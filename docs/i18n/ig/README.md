[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Eze ezi ebele na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụrụ na ọ bụr

## Ihe Ndị Dị Mkpa

- Eze na-eme, na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe na-eme na-eme, ebe ezi ebe
- Iwe na: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Eze ebe ọmụ, context_hub_probe ịgbo ọkwa na ọkwa ọkwa ọrụ na ọrụ, context_hub_explain ịgbo ọkwa na ọkwa ọrụ ọrụ
- Eze ebe, session/project/global ọmụ, TTL ọrụ, capacity eviction, na conflict supersede
- Compaction: ịgbo ọkwa na DSH compaction; na compactor: hub ịgbo ọkwa na summarize() na ọrụ ọrụ ọrụ ọrụ
- Folded-range restoration: ọrụ ọrụ na full session log, na folded ranges, ọrụ ọrụ na seq range, summary, na reversible unfold
- Insights and audit: context surface na total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain, na JSON export
- Hard budget: ọrụ ọrụ ọkwa na 1200 tokens na 4000 ms; na timeout, ọrụ ọrụ ọrụ na recall-timeout ịgbo

## Malite Ngwa ngwa

Install (npm, slim bundle): ZTP*Z
Ọrụ na Marketplace -> Add Index -> Context Hub; local directories na.tgz archives with dependencies ịgbo ọrụ
Reload after editing source without reinstalling: ZTP*Z
Commands: ZTP*Z, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Ihe Ndị A Chọrọ

DeepSeek Harness with bundle support; Node.js/npm for installation; local vectors require ZTP*Z

## Ihe odide

- ZTP*Z / `output.schema` in ctx.tools.register must be standard JSON Schema (array `required: [...]`)
- Eze ezi ebele na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọmụma na ọ

## Akwụkwọ ikike & Ebe E Si Nweta

Eze LICENSE na ezi ebele; ọmụla na npm ọrụ dsh-context-hub

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

