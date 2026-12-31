[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Një shtojcë që sjell kompaktim, memorie dhe njohuri së bashku në një paketë të vetme DSH: instalohet një herë, ESM JavaScript i pastër në host pa hap ndërtimi dhe të dhënat e ruajtura në SQLite lokal.

## Karakteristikat

- Kujtesa: në kthesë / fund, modeli aktual nxjerr kujtime të strukturuara që kalojnë 5 kritere cilësie para se të shkruhen në SQLite
- Kujtojmë: fjalë kyçe hibride + vlerësim i trigramit FTS5 me zgjerimin sinonim, peshimin e fushës dhe rënien kohore, të kombinuar opsionalisht me ngjashmërinë vektoriale; injektohet në hapin tjetër vetëm si referencë
- Cilësia e marrjes: testet e context_hub_probe top-k shkalla e goditjes me kërkesa të vetë-gjeneruara; context_hub _ explain jep shpërndarjet e rezultatit për një artikull
- Qeverisja: nivele sesioni/projekti/global, arkivim TTL, zhvendosje e kapaciteteve dhe zëvendësim i konfliktit
- Kompaktimi: ripërdor kompaktimin DSH amtare; me kompaktuesin: qendra e mbështjellë përmbledh dhe ruan përmbledhjet si kujtime të kërkueshme
- Rivendosja e rangut të palosur: kërkon regjistrin e plotë të sesionit duke përfshirë rangjet e palosura dhe rivendos tekstin origjinal sipas rangut seq, përmbledhjes ose shpalosjes së kthyeshme
- Vlerësimet dhe auditi: tokens sipërfaqësore dhe totale të kontekstit, ndarje e përbërjes, rezervë e prodhimit, shenjë uji, nivele të palosura, kompaktim i kohëve të fundit, përbërja e memories, indeksi i mesazheve, kurba e kostos, fshirje e butë, zinxhir auditimi dhe eksport JSON
- Buxheti i ngurtë: një injektim i vetëm i tërheqjes është i kufizuar në 1200 tokens dhe 4000 ms; në kohëzgjatje asgjë nuk injektohet dhe vetëm koha e tërheqjes regjistrohet

## Filloni shpejt

Instalimi (npm, grumbull i hollë): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ose përmes Marketplace -> Add Index -> Context Hub; katalogët lokalë dhe arkivat.tgz me varësi janë gjithashtu të mbështetura.
Rilindje pas redaktimit të burimit pa ri-instaluar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandë: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Kërkesat

DeepSeek Harness me mbështetje të paketës; Node.js/npm për instalim; vektorët lokalë kërkojnë `cd embed && npm install --ignore-scripts`.

## Notat

- `parameters` / `output.schema` në ctx.tools.register duhet të jetë standard JSON Schema (array `required: [...]`).
- Dokumentacioni i plotë dhe specifikimet janë në dispozicion në Kinezisht të thjeshtuar dhe Anglisht nën docs/ dhe docs/ i18n/.

## Licenca & Kredite

Shih LICENCE në depo; publikuar në npm si dsh-context-hub.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

