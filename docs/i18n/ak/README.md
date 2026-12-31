[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Nsɛm a ɛfa ho Hub

Plugin baako a ɛde compaction, nkae ne nhumu ba faako wɔ DSH bundle biako mu: de di dwuma prɛko, ESM JavaScript kronn wɔ ɔhwɛfoɔ no so a ɛnni adebɔ ho nhyehyɛeɛ biara, na wɔde data sie wɔ SQLite hɔ.

## Nneɛma a ɛwɔ hɔ

- Nkae: wɔ asesa/wie a, mfoni a ɛwɔ hɔ seesei no twe nkae a wɔahyehyɛ a ɛboro gyinapɛn 5 so ansa na wɔatwerɛ ato SQLite
- kae: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; wɔde ka ho wɔ ɔfã a edi hɔ no mu sɛ reference nko
- Retrieval quality: context_hub_probe tests top-k hit rate with self-generated queries; context_hub _explain ma no nkyekyɛmu a ɛfa ade biara ho
- Governance: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize (en) na ɛkora nkae no sɛ nsɛm a wobetumi ahwehwɛ
- Folded-range restoration: hwehwɛ session log no nyinaa a ɔfaso ka folded ranges, na ɔde san text no ankasa wɔ seq range, summary anaa reversible unfold
- Nhunumu ne audit: context surface ne total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain ne JSON export
- Hard budget: a single recall injection is capped at 1200 tokens and 4000 ms; on timeout nothing is injected and only recall-timeout is logged

## Ahyɛase a Ɛtwa Ntɛm

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Anaasɛ ɛdenam Marketplace -> Add Index -> Context Hub so; wɔboa amansan nkrataa ne.tgz akoraeɛ a ɛwɔ nsonsonoe nso.
San fa so twe source no a wonsiesie bio: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ahyɛdeɛ: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Nsεm a wɔde di dwuma

DeepSeek Harness ne bundle mmoa; Node.js/npm ma installation; local vectors hia `cd embed && npm install --ignore-scripts`.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- `parameters` / `output.schema` wɔ ctx.tools.register yɛ JSON Schema (array `required: [...]`).
- Wonya nkrataa ne ɛho nsɛnkyerɛne nyinaa wɔ Simplified Chinese ne English mu wɔ docs/ ne docs/ i18n/.

## Adwumayɛ ho agyinatuo ne nkontaabu

Hwɛ LICENSE wɔ akoraeɛ; wɔtintim wɔ npm sɛ dsh-context-hub.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

