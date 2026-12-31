[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin baako a ɛde compaction, nkae ne nhumu ba faako wɔ DSH bundle biako mu: installe prɛko, pure ESM JavaScript wɔ host no so a ɛnni build step biara, na data a wɔde asie wɔ SQLite hɔ.

## Nneɛma a ɛwɔ hɔ

- Nkae: wɔ asesa/wie mu no, mfoni a ɛwɔ hɔ seesei yi twe nkae a wɔahyehyɛ a etumi di gyinapɛn ahorow 5 so ansa na wɔde akyerɛw akɔ SQLite
- kae: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Retrieval quality: context_hub_probe tests top-k hit rate with self-generated queries; context_ hub_explain ma no nsunsuansoo a ɛfa ade biara ho
- Governance: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Folded-range restoration: hwehwɛ session log no nyinaa a ɔfaso ka folded ranges no, na ɔsan de mfitiase nkyerɛwee no si hɔ ma seq range, summary anaa reversible unfold
- Insights and audit: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Hard budget: a single recall injection is capped at 1200 tokens and 4000 ms; on timeout nothing is injected and only recall-timeout is logged

## Ahyɛase a Ɛtwa Ntɛm

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Anaasɛ ɛdenam Marketplace -> Add Index -> Context Hub so; wɔn nso wɔboa amantam nkrataa a ɛwɔ hɔ ne.tgz akoraeɛ a ɛfa nneɛma ho.
Sε w'asan de asεm no adi dwuma a, san fa bio: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Commands: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Nsεm a wɔde di dwuma

DeepSeek Harness ne bundle support; Node.js/npm ma installation; local vectors hia `cd embed && npm install --ignore-scripts`.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- `parameters` / `output.schema` wɔ ctx.tools.register yɛ JSON Schema (array `required: [...]`).
- Wobetumi anya nkrataa ne ɛho nsɛnkyerɛne nyinaa wɔ Simplified Chinese ne English mu wɔ docs/ ne docs/ i18n/.

## Adwumayɛ ho agyinatuo ne nkontaabu

Hwɛ LICENSE wɔ akoraeɛ no mu; wɔatintim wɔ npm sɛ dsh-context-hub.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

