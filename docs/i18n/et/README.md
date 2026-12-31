[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — kontekstikeskus

Üks pistikprogramm, mis koondab tihendamise, mälu ja ülevaated ühte DSH-paketti: installige üks kord, puhas ESM JavaScript hostis ilma koostamisetappideta ja andmed salvestatakse kohalikku SQLite'i.

## Eesmärgid

- Mälu: pöördel/lõpus ekstraheerib praegune mudel struktureeritud mälud, mis läbivad enne SQLite'i kirjutamist 5 kvaliteedikriteeriumi
- Tuletame meelde: hübriidmärksõna + FTS5 trigrammi hindamine koos sünonüümi laiendamise, ulatuse kaalumise ja aja vähenemisega, valikuliselt kombineerituna vektori sarnasusega; süstitakse järgmisesse etappi ainult võrdlusalusena
- Retrieval quality: context_hub_probe tests top-k hit rate with self-generated queries; context_hub_explain gives per-item score breakdowns
- Governance: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
- Tihendamine: taaskasutab loomulikku DSH tihendamist; koos tihendajaga: hub see mähib summarise() ja salvestab kokkuvõtted otsitavate mäludena
- Volditud vahemiku taastamine: otsib kogu seansi logist, sealhulgas volditud vahemikud, ja taastab algteksti järjevahemiku, kokkuvõtte või pööratava lahtivoldimise järgi
- Ülevaade ja audit: kontekstipind ja kogumärgid, koostise jaotus, väljundreserv, vesimärk, volditud vahemikud, hiljutine tihendamine, mälu koostis, sõnumiindeks, kulukõver, pehme kustutamine, auditi ahel ja JSON-i eksport
- Hard budget: a single recall injection is capped at 1200 tokens and 4000 ms; on timeout nothing is injected and only recall-timeout is logged

## Kiire algus

Install (npm, õhuke komplekt): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Või läbi Marketplace -> Add Index -> Context Hub; local directories and.tgz archives with dependencies are also supported.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Käsud: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Nõuded

DeepSeek rakmed koos kimbu toega; Node.js/npm installimiseks; kohalikud vektorid nõuavad `cd embed && npm install --ignore-scripts`.

## Märkused

- `parameters` / `output.schema` failis ctx.tools.register peab olema standardne JSON-skeem (massiiv `required: [...]`).
- Täielik dokumentatsioon ja spetsifikatsioonid on saadaval lihtsustatud hiina ja inglise keeles jaotistes docs/ ja docs/i18n/.

## Litsents ja krediidid

Vaata repositooriumist LITSENTS; avaldatud saidil npm kui dsh-context-hub.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

