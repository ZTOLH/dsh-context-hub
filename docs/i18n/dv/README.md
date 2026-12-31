[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

One plugin iyo kudhoo kandhoo compaction, memory, ugu 3aamanaa ina DSH bundle: install iha, pure ESM JavaScript ina host, kudhoo build, ugu data ina local SQLite.

## ސިފަތައް

- Meejum: 3000 3000, modeli kārī kārī 5 qalām 3000 3000 kārī kārī 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000 3000
- އުރާއް: ހުއުން އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އުން އުރާއް އ
- އުން އިން: context_hub_probe މާއްގެ އުން އިން އުން މަން މުން އުން އުން މަން; context_hub_explain އިން އުން އުން އުން މަން މުން އުން އުން މަން
- އިއް އުން: session/project/global އިއް, TTL އިއް, capacity eviction އިއް, conflict supersede އިއް
- Compaction: native DSH compaction އިއް; compactor އިއް, hub އިއް, summarize() އިއް, summaries އިއް, searchable memories އިއް
- Folded-range restoration: full session log އިއް, folded ranges އިއް, original text އިއް, seq range, summary, reversible unfold އިއް
- Insights and audit: context surface, total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain, JSON export
- Hard budget: single recall injection 1200 tokens އިއް, 4000 ms އިއް; timeout އިއް, nothing injected, only recall-timeout logged

## އަވަސް ފެށުން

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Or via Marketplace -> Add Index -> Context Hub; local directories and.tgz archives with dependencies are also supported.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Commands: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## ބޭނުންތެރިކަން

DeepSeek Harness with bundle support; Node.js/npm for installation; local vectors require `cd embed && npm install --ignore-scripts`

## ލިއުންތައް

- `parameters` / `output.schema` in ctx.tools.register must be standard JSON Schema (array `required: [...]`)
- Dhaanuwaanu izzu 30000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

## ހުއްދައާއި، ޘަވާބު

އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރާއް އުރ

---

އިތުރު މަޢުލޫމާތު، ސްކްރީންޝޮޓްތަކާއި ފުރިހަމަ ލިޔުންތައް ހޯދުމަށް، މިފޮތް ބައްލަވާށެވެ [ސީދާކޮށް ލިޔެވިފައިވާ ޗައިނާގެ README](../../../README.md)

