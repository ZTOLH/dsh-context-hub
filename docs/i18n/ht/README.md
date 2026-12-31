[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hub Kontekst

Un plugin ki genyen kompresyon, memoire ak refleksyon tout moun nan un bann DSH: instale yon fo, JavaScript pur ESM sou host ak sans etap konstru, ak donn pou genyen nan SQLite lokal

## Karakteristik

- Memoire: a lè tour oswa fin, model aktuel ekstrèye memoire struktè, ki genyen 5 kriteriyon kualite avan genyen nan SQLite
- Rekòl: ekspansyon klè koupli + pèmèt trigram FTS5 ak ekspansyon sinonim, pondere eske ak dekay temp, seyans kombiné ak similitud vektor; injekte nan etap sèl pou referans moun genyen
- Kalite fèt: context_hub_probe teste ta kote ak kote genyen ak kote genyen; context_hub_explain pral genyen pèmèt kote ak kote genyen
- Gouvman: nivo session/projet/global, archivaj TTL, evikyon kapasite ak konflik genyen
- Compaction: genyen genyen DSH; ak compactor: hub genyen genyen summarize() ak mèt sou kote genyen kote genyen
- Restauration fòs rang: chache tout log session, mèt fòs rang ak restablis tekst original ak rang seq, resume ak dekòl genyen
- Pèmèt ak audit: sòt kontekst ak tok, dekompozisyon, rezerv output, watermark, fòs rang, kompaktasyon, kompozisyon mèt, index mesaj, kourbe kote, soft delete, chain audit ak eksport JSON
- Budget hard: un injeksyon kote genyen kap 1200 tok ak 4000 ms; si pas kote genyen, genyen genyen kote genyen genyen

## Kòmanse rapid

Instale (npm, bundle slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oswa via Marketplace -> Add Index -> Context Hub; direkòl lokal ak arkev.tgz ak dependen genyen genyen
Rechargè apre modifikasyon sòt kote genyen: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komand: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Rechèch

DeepSeek Harness ak destwòl; Node.js/npm pou instale; vektè lokal kapab `cd embed && npm install --ignore-scripts`

## Nòt

- `parameters` / `output.schema` nan ctx.tools.register dwe genyen standar JSON Schema (array `required: [...]`)
- Dokimenasyon ak spesifikasyon tout moun yo te genyen nan Chino Simplifye ak Angliz lan sou docs/ ak docs/i18n/.

## Lisans & Kredi

Pèmèt li nan reyòt; publik lan sou npm komo dsh-context-hub.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

