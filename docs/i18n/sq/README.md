[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Qendra e kontekstit

Një shtojcë që bashkon kompaktimin, kujtesën dhe njohuritë së bashku në një paketë të vetme DSH: instalojeni një herë, JavaScript e pastër ESM në host pa hapa ndërtimi dhe të dhëna të ruajtura në SQLite lokale.

## Karakteristikat

- Kujtesa: në kthesë/fund, modeli aktual nxjerr kujtime të strukturuara që kalojnë 5 kritere cilësie përpara se të shkruhen në SQLite
- Kujtoni: fjalën kyçe hibride + pikëzimi i trigramit FTS5 me zgjerimin e sinonimit, peshën e fushës dhe zvogëlimin e kohës, të kombinuara opsionalisht me ngjashmëri vektoriale; injektuar në hapin tjetër vetëm si referencë
- Cilësia e rikthimit: kontekst_hub_probe teston shkallën e goditjeve më të mira me pyetje të krijuara vetë; context_hub_explain jep ndarje të rezultateve për çdo artikull
- Qeverisja: nivelet e sesionit/projektit/global, arkivimi i TTL, largimi i kapaciteteve dhe konflikti zëvendësohen
- Ngjeshja: ripërdor ngjeshjen amtare të DSH; me kompaktor: hub ajo mbështjell summarize() dhe ruan përmbledhjet si kujtime të kërkueshme
- Rivendosja e diapazonit të palosur: kërkon regjistrin e plotë të sesioneve duke përfshirë intervalet e palosur dhe rikthen tekstin origjinal sipas diapazonit vijues, përmbledhjes ose shpalosjes së kthyeshme
- Vështrime dhe auditimi: sipërfaqja e kontekstit dhe shenjat totale, ndarja e përbërjes, rezerva e daljes, filigrani, diapazoni i palosur, ngjeshja e fundit, përbërja e memories, indeksi i mesazheve, kurba e kostos, fshirja e butë, zinxhiri i auditimit dhe eksporti JSON
- Buxheti i vështirë: një injeksion i vetëm rikujtues është i kufizuar në 1200 token dhe 4000 ms; në kohëzgjatje nuk injektohet asgjë dhe regjistrohet vetëm koha e rikthimit

## Filloni shpejt

Instalimi (npm, paketë e hollë): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ose nëpërmjet Marketplace -> Shto Indeks -> Kontekst Hub; Drejtoritë lokale dhe arkivat.tgz me varësi janë gjithashtu të mbështetura.
Rifreskoni pas redaktimit të burimit pa riinstaluar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandat: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Kërkesat

DeepSeek Parzmore me mbështetje për paketën; Node.js/npm për instalim; vektorët lokalë kërkojnë `cd embed && npm install --ignore-scripts`.

## Notat

- `parameters` / `output.schema` në ctx.tools.register duhet të jetë Skema standarde JSON (array `required: [...]`).
- Dokumentacioni dhe specifikimet e plota janë në dispozicion në Kinezisht dhe Anglisht të thjeshtuar nën docs/ dhe docs/i18n/.

## Licenca & Kredite

Shih LICENCE në depo; botuar në npm si dsh-context-hub.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

