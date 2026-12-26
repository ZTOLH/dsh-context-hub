[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Ekta plugin: compaction, memory aru insight ekta DSH bundle-ot: ekbar install, host-ot pure ESM JavaScript, build na chai, data local SQLite-ot thake.

## Khas-khas

- Memory: turn/end-ot active model structured memory tule, 5 ta quality gate par korle SQLite-ot likhe
- Recall: keyword + FTS5 trigram mix kora score score, synonym expansion, scope weight aru time decay, optional vector cosine; next step-ot 「shudhu reference」 hishebe jog hoy
- Retrieval quality: context_hub_probe nijer query diya top-k hit rate jachai; context_hub_explain proti item score dekha
- Governance: session/project/global layer, TTL archive, capacity eviction aru conflict supersede
- Compaction: DSH native compaction, compactor: hub hole summarize() wrap kore aru summary kind=summary hishebe searchable kore
- Folded-range restoration: pura session log (folded range shoho) porhe seq range, summary ba reversible unfold diya asol text firi ane
- Insight aru audit: context surface / total token, composition, output reserve, watermark, folded range, shes compaction, memory composition, message index, cost curve, soft delete, audit chain aru JSON export
- Hard budget: ekbar recall 1200 token aru 4000 ms limit; time out hole kichu inject na, shudhu recall-timeout likha

## Honta Shuru

Install (npm slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ba Marketplace → Add Index → Context Hub; local directory ba dependency-shoho.tgz-o chole.
Source badolar por abar install na kori reload: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Command: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Chai-ba

Bundle support kora DeepSeek Harness; install Node.js/npm; local vector faala `cd embed && npm install --ignore-scripts`.

## Khet-khet

- `ctx.tools.register`-ot `parameters` / `output.schema` standard JSON Schema hoite hobe (`required: [...]` array).
- Pura documentation aru spec docs/ aru docs/i18n/ faala Sohoj Chinia aru English-ot achen.

## Laisens aru Dhonnobad

Repo-r LICENSE dekhaun; npm-ot dsh-context-hub namo publish.

---

Beshi bisari, chobi aru pura likhia faala, dekha: [Pura Sohoj Chinia README](../../../README.md)

