[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

One plugin waxaad kuwaad kuwaadka compaction, memory, oo insights ina DSH bundle: qaan kuwaad kuwaadka, ESM JavaScript marka host, waa dhammaa kalaan, data waxaad kuwaad kuwaadka SQLite.

## Muuqaalada

- Memory: Waa xidhi ka xidhi, model kuwaad kuwaadka waxaad kuwaad kuwaadka memories ina 5 quality criteria waxaad kuwaad kuwaadka waa dhammaa kalaan.
- Recall: scoring marka hybrid keyword + FTS5 trigram, marka synonym expansion, scope weighting, oo time decay, waxaad kuwaad kuwaadka vector similarity; waxaad kuwaad kuwaadka ina kalaan ka xidhi marka reference.
- Kala waa dhexa: context_hub_probe waxaad ku 7aadkaan kala qor ay ku 7aadkaan; context_hub_explain waxaad ku 7aadkaan kala qor ay ku 7aadkaan
- Dhaqan: session, project, global tiers, TTL archiving, capacity eviction, iyo conflict supersede
- Compaction: waxaad ku 7aadkaan dhexa DSH; waxaad ku 7aadkaan compactor: hub waxaad ku 7aadkaan summarize() iyo qor ay ku 7aadkaan kala qor ay ku 7aadkaan
- Restoration oo waa dhexa: waxaad ku 7aadkaan kala qor ay ku 7aadkaan kala qor ay ku 7aadkaan, iyo waxaad ku 7aadkaan kala qor ay ku 7aadkaan kala qor ay ku 7aadkaan
- Insights iyo audit: context surface iyo total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain, JSON export
- Hard budget: kala qor ay ku 7aadkaan kala qor ay ku 7aadkaan waxaad ku 7aadkaan 1200 tokens iyo 4000 ms; laa kala qor ay ku 7aadkaan, waxaad ku 7aadkaan kala qor ay ku 7aadkaan

## Bilowga degdegga ah

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Waxaad ku 7aadkaan Marketplace -> Add Index -> Context Hub; directories local iyo.tgz archives waxaad ku 7aadkaan dependencies waxaad ku 7aadkaan
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Commands: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Shuruudaha

DeepSeek Harness waxaad ku 7aadkaan bundle support; Node.js/npm waxaad ku 7aadkaan installation; local vectors waxaad ku 7aadkaan `cd embed && npm install --ignore-scripts`

## Xogta

- `parameters` / `output.schema` in ctx.tools.register waxaad ku 7aadkaan standard JSON Schema (array `required: [...]`)
- Kalaan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000 oo inaad kuwa ina dhaqan ka mid 3000

## Liisanka & Lacagta

Kuuwaan dhaaqaan inaad ugu 3aay kuwaan; waxaad ugu 3aay kuwaan inaad ugu 3aay kuwaan dsh-context-hub.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

