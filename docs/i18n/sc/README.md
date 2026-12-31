[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Context Hub

Unu plugin chi ponet a pare sa cumpatatzione, sa memòria e sas connoschèntzias in unu sìngulu bundle DSH: installare una borta, JavaScript ESM puru in s'ospitadore sena passu de costrutzione, e datos ammentados in SQLite locale.

## Caraterìsticas

- Memòria: a sa fine de su turnu, su modellu atuale estràngiat memòrias istruturadas chi superant 5 critèrios de calidade in antis de èssere iscritas a SQLite
- Ammentade: paràula de tzertificadu ibrida + puntuazione de su trigramma FTS5 cun espansiones sinònimos, ponderatzione de s'àmbitu e decadimentu in tempus, cumbinada opcionalmente cun simigiàntzia vetoriale; inserta in sa fase imbeniente a manera de riferimentu isceti
- Calidade de recùperu: test context_hub_probe tassu de acatamentu top-k cun chircas generadas a manera autònoma; context_hub _ explain dat ispartziduras de puntuazione pro ogni elementu
- Governu: sessione/progetu/nivellu globale, archìviu TTL, isvilupu de sa capatzidade e sutzessu a cunflitu
- Compatzione: impreat de nou sa compaccatzione nativa DSH; cun su cumpatadore: incrucat su resumu e ammentat sos resumos comente a ammentos chircabiles
- Restauratzione de s'intervallu plegadu: chircat in su registru de sa sessione cumpleta, includende sos intervalles plegados, e torrat a su testu originale pro sec.
- Isperimentos e audit: contextual surface e total tokens, ispartzidura de sa cumpositzione, output reserve, watermark, ranges pleddos, recent compaction, memory composition, message index, cost curve, soft delete, audit chain e JSON export
- Hard budget: una singula initziativa de recall est limitada a 1200 token e 4000 ms; in su tempus de iscadèntzia nudda est injetadu e solu su recall-timeout est registradu

## Comintzu de s'isperimentu

Installare (npm, pachete minore): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O pro mèdiu de Marketplace -> Add Index -> Context Hub; sunt suportados fintzas directòrios locales e archìvios.tgz cun dipendèntzias.
Carrigare a nou a pustis de sa currèntzia de s'òrgine sena installare: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comando `/context-hub compact` s `/context-hub status`:, `/context-hub review`, ZTF2Z `/context-hub forget/supersede/audit/log/export`, ZFT3Z.

## Requisitos

DeepSeek Harness cun su suportu de bundle; Node.js/npm pro s'installatzione; sos vetores locales rechedent `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` in ctx.tools.register depet èssere unu schema JSON istandard (array `required: [...]`).
- Sa documentatzione e sas ispetzìficas cumpletas sunt disponìbiles in tzinesu simplificadu e in inglesu a suta de docs/ e docs/ i18n/.

## Licèntzia e creditos

Vede LICENSE in su repositoriu; publicadu in npm comente dsh-context-hub.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

