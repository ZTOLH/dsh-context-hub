[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Unu plugin chi regollat sa compacsione, sa memòria e sas connoschèntzias in unu solu bundle DSH: installare una borta, JavaScript ESM puro in s'ospedadore sena passu de costrutzione, e datos immagazzinados in SQLite locale.

## Caraterìsticas

- Memòria: in su turnu/finidu, su modellu atuale estraet memòrias istruturadas chi passant 5 critèrios de calidade prima de èssere iscritas a SQLite
- Recall: paràula tzivile ìbrida + puntuazione de trigramma FTS5 cun ispansione sinònima, pesamentu de su campu e decadèntzia temporale, in cumbinazione optionalmente cun sìmileidade vetorale; injectada in sa passu agiudu comente riferimentu solu
- Calidade de recuperatzione: context_hub_probe testes top-k hit rate cun consultas generadas in manera automàtica; context_hub _ explain dadu scores per item
- Governance: sessione/proietzione/tieros globales, archivamentu TTL, evacuatzione de sas capatzidades e subbitziamentu de sos cunflitos
- Compazione: impreat a ùrtimu sa compazione natzionale DSH; cun compactor: hub est inballende resumare() e immagazzinat resumos comente memòrias chircadas
- Restaurazione de intervallu arrotzu: chircat su log de sa sessione cumpleta, incluidos intervalles arrotzosos, e restaurat su testu originale pro intervallu seguidu, resumadu o reversìbile s'isvilupu
- Insighèntzias e audit: superfìtzie de cuntestu e tokens totals, decompositzione de sa cumpositzione, riserva de output, marca d'abba, intervalos doblados, compactatzione recente, compositzione de memòria, indice de messàgiu, curva de custos, cancellazione suave, cadena de audit e esportatzione JSON
- Su budget duru: una iniezione de raportu unu sola est limitada a 1200 tokens e 4000 ms; in su timeout nudda est iniectadu e solu su recall-timeout est registradu

## Comintzu de s'isperimentu

Installazione (npm, bundle slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O pro mèdiu de Marketplace -> Add Index -> Context Hub; sunt fintzas suportados diretorios locales e archìvios.tgz cun dipendèntzias.
Rincàrrighe a pustis de sa editzione fonte sena re-installare: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comandos: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Requisitos

DeepSeek Harness cun suportu de bundle; Node.js/npm pro s'installazione; vetores locales rechen `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` in ctx.tools.register depet èssere JSON Standard Schema (array `required: [...]`).
- Sa documentatzione e sas ispetzificatziones cumpletas sunt disponìbiles in su tzinesu simplificadu e in s'inglesu in doc/ e docs/i18n/.

## Licèntzia e creditos

Vede LICENSE in su repositoriu; publicadu in npm comente dsh-context-hub.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

