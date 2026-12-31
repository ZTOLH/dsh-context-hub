[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Unu plugin chi ponet sa cumpatatzione, sa memòria e sas connoschèntzias paris in unu sìngulu bundle DSH: installare una borta, JavaScript ESM puru in s'ospìtziu sena passu de costrutzione, e datos ammentados in SQLite locale.

## Caraterìsticas

- Memòria: a sa torrada/finale, su mollu atuale estrat sas memòrias istruturadas chi passat 5 critèrios de calidade in antis de èssere iscritas a SQLite
- Ammentade: paràula-clau ibrida + puntuazione de su trigramma FTS5 cun espansione sinònima, ponderatzione de s'àmbitu e decadimentu temporale, cumbinada in manera opzionale cun simigiàntzia vetoriale; inserta in sa fase imbeniente a manera de riferimentu isceti
- Calitade de recùperu: test context_hub_probe tassu de acatamentu top-k cun chircas generadas a manera autònoma; context_hub _ explain donat ispartziduras de puntuazione pro ogni elementu
- Governu: sessione/progetu/nivellu globale, archìviu TTL, isvilupu de sa capatzidade e sutzessu de cunflitu
- Compaxioni: torrat a impreai sa compaxioni nativa de su DSH; cun su compaxadoru: s'arcu abballat su resumu e immagazinat is resumus che memòrias chi si podint chircai
- Restauratzione de s'intervallu plegadu: chircat in su registru de sa sessione cumpleta, includende sos intervalles plegados, e torrat a su testu originale cun s'intervallus seq, su resumu o s'isvilupu reversibile
- Insights and audit: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Hard budget: un'injezione sola de recall est limitada a 1200 token e 4000 ms; in su timeout non s'injetat nudda e solu su recall-timeout est registradu

## Comintzu de s'isperimentu

Installare (npm, pachete minore): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O pro mèdiu de Marketplace -> Add Index -> Context Hub; sos diretòrios locales e archìvios.tgz cun dipendèntzias sunt fintzas suportados.
Carrigare de nou a pustis de àere modificadu sa fonte sena torrare a installare: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Cumandos: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Requisitos

DeepSeek Harness cun su suportu de bundle; Node.js/npm pro s'installatzione; sos vetores locales rechedent `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` in ctx.tools.register depet èssere unu schema JSON istandard (array `required: [...]`).
- Sa documentatzione cumpleta e sas ispetzìficas sunt disponìbiles in tzinesu simplificadu e in inglesu a suta de docs/ e docs/ i18n/.

## Licèntzia e creditos

Vede LICENSE in su repositoriu; publicadu in npm comente dsh-context-hub.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

