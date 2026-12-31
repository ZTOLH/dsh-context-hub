[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Cov Lus Qhia

Ib qho plugin uas coj compaction, nco thiab kev nkag siab ua ke hauv ib tug DSH bundle: nruab ib zaug, dawb ESM JavaScript rau tus host nrog tsis muaj build kauj ruam, thiab cov ntaub ntawv khaws cia nyob rau hauv lub SQLite.

## Cov yam ntxwv

- Memory: thaum lub sij hawm / kawg, cov tam sim no qauv extracts structured nco uas dhau 5 tus nqi zoo ua ntej yuav raug sau rau hauv SQLite
- Recall: hybrid keyword + FTS5 trigram scoring nrog synonym expansion, scope weighting thiab time decay, optionally combined with vector similarity; injected into the next step as reference only
- Kev rov qab tau zoo: context_hub_probe kuaj top-k hit nqi nrog tus kheej tsim cov lus nug; context_Hub_explain muab per-item score breakdowns
- Kev tswj hwm: session / project / global tiers, TTL kev khaws cia, peev xwm tshem tawm thiab sib ntaus hloov
- Compression: reuses native DSH compaction; with compactor: hub it wraps summarize() and stores summaries as searchable memories
- Folded-range restoration: nrhiav tag nrho lub sij hawm session log suav nrog folded ranges, thiab restores cov ntawv sau los ntawm seq dav hlau, summary lossis reversible unfold
- Kev nkag siab thiab kev soj ntsuam: cov ntsiab lus ntawm qhov chaw thiab tag nrho cov tokens, kev sib koom ua ke, kev khaws cia, watermark, folded ranges, compaction tam sim no, lub cim xeeb tsim, ntawv teev npe ntawm cov lus qhia, tus nqi curve, soft delete, audit chain thiab JSON export
- Hard nyiaj txiag: ib tug recall injection yog capped ntawm 1200 tokens thiab 4000 ms; thaum lub sij hawm tsis muaj dab tsi yog injected thiab tsuas yog recall-timeout yog logged

## Ntxiv mus

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Los yog los ntawm Marketplace -> Ntxiv Index -> Context Hub; cov chaw nyob hauv zos thiab.tgz cov ntaub ntawv khaws cia nrog kev sib raug zoo kuj tseem tau txhawb nqa.
Reload tom qab editing source tsis tau reinstall: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Cov `/context-hub compact` `/context-hub status` lu `/context-hub review` s qh `/context-hub forget/supersede/audit/log/export` ia:,,

## Cov kev xav tau

DeepSeek Harness nrog bundle txhawb nqa; Node.js / npm rau kev teeb tsa; local vector yuav tsum `cd embed && npm install --ignore-scripts`.

## Nqe

- `parameters` / `output.schema` hauv ctx.tools.register yuav tsum yog tus qauv JSON Schema (array `required: [...]`).
- Cov ntaub ntawv thiab cov kev cai ua tiav muaj nyob hauv lus Askiv thiab Lus Fab Kis ntawm docs/ thiab docs / i18n /.

## Daim ntawv tso cai & Credits

Saib LICENSE hauv lub chaw khaws ntaub ntawv; tshaj tawm rau npm li dsh-context-hub.

---

Rau ntau yam ntxiv, screenshots thiab tag nrho cov ntaub ntawv, saib [Full Simplified Chinese README](../../../README.md)

