[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Tlamimiliztli Tlālācameliztli

Ce plugin: compaction, tlamimiliztli auh tlamatiliztli ce DSH bundle tlālticpac: ce tlahtlāliztli, host pure ESM JavaScript, build ayac, data local SQLite tlālticpac.

## Tlālācictlōz

- Tlamimiliztli: turn/end active model structured tlamimiliztli tlāltiliztli, macuilli tlamācehuiliztli tlacēliliztli, SQLite tlālticpac tlaquiliztli
- Tlatlāculhuiliztli: keyword + FTS5 trigram tlapōhualiztli, synonym tlapīpitzaliztli, scope weight auh tlācatlāliztli tlahtlāz, vector cosine tlacēliliztli; next step-ot 「only reference」 tlatlāliztli
- Tlatlāculhuiliztli tlamācehuiliztli: context_hub_probe top-k tlatlāchīhuiliztli; context_hub_explain tlapōhualiztli
- Tlatlālcāliztli: session/project/global, TTL, capacity, conflict supersede
- Compaction: DSH native compaction, compactor: hub summarize() tlapīpitzili, summary kind=summary tlatlāzquili
- Folded-range tlatlācēniliztli: pura session log, seq, summary ba unfold tlālticpac asol tlahtōlli tlācēni
- Tlamatiliztli auh audit: context surface / total token, composition, output reserve, watermark, folded range, tlahtlapcopa compaction, memory, message index, cost curve, soft delete, audit chain auh JSON export
- Tlapīpitzaliztli: 1200 token auh 4000 ms; timeout tlālticpac ayac tlatlāliztli, only recall-timeout tlaquiliztli

## Tlapēhualiztli Tlahuīc

Install (npm slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ba Marketplace → Add Index → Context Hub; local directory ba.tgz tlamācehuiliztli.
Source tlapatlāliztli tlālticpac reload: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Tlanahuatiltli: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Tlanēquiliztli

Bundle tlanēqui DeepSeek Harness; install Node.js/npm; local vector `cd embed && npm install --ignore-scripts`.

## Tlālācictlāliztli

- `ctx.tools.register` `parameters` / `output.schema` standard JSON Schema (`required: [...]`) yezquili.
- Mōztlapōhualiztli docs/ auh docs/i18n/ Chīnamēca auh English tlālticpac.

## Tlācēliliztli auh Tlāzcāliztli

LICENSE amatl xictlachiya; npm dsh-context-hub tlatlāzquiliztli.

---

Tlāhuel tlamatiliztli, tlapictli auh mōztlapōhuiliztli, xictlachiya: [Mērōtlāca Chīnamēca README](../../../README.md)

