[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hubi i Kontekstit

Një plugin që kombinon kompresionin, memorin dhe analizën në një paket DSH: instalohet njëherë, JavaScript i përfshirë i përgjithshëm (ESM) në host, pa fushë të konstruara, dhe të dhënat ruhen në SQLite lokal.

## Karakteristikat

- Memoria: në kthimin e rrethimit ose në fund, modeli aktual ekstrondon memorin strukturuar që kalon 5 kriteria të qëllimit para se të shkruhet në SQLite
- Përfshirja: vlerësim i kombinuar me fusha të ketës + FTS5 trigram, me ekspandim i sinonimave, vlerësim i rrethimit dhe degjësimi i kohës, opcionalisht kombinuar me shpëtimin e vektoreve; injektuar në hapin e pasë si referenca vetëm
- Kualiteti i rritjes: testet e context_hub_probe janë për shkrimin e rritjes së top-k me pyetje që janë të krijuara nga sistemi; context_hub_explain ofron analizën e vlerave për secilin element
- Gjykimi: nivelët e sesionit, projektit dhe globalit, arxivimi i TTL, eliminimi i kapacitetit dhe konflikti janë më të rëndësishëm
- Kompresioni: përdor kompresionin native DSH; me kompaktor: hubi mbulon funksionin summarize() dhe ruajt shumicat si memorie që janë të gjetura
- Restituesia e rritjes së rrethave: bëhet kërkesa në logun e plotë të sesionit, përfshirë rrethat e zvogësura, dhe restaurohet teksti i origjinalë me rritje të sekuencës, shumicë ose rritje e kthyer
- Përshtatja dhe audit: shtegu i kontektit, tokenë të totale, analiza e kompozitës, rezervimi i outputit, watermark, rrethat e zvogësura, kompresioni i fundit, kompozita e memorës, indeksi i mesazhit, funksioni i kostës, fusha e fshirjes, lanë e auditit dhe eksporti i JSON-it
- Budgeti i mëdhenj: një injektim i rritjes është limituar në 1200 token dhe 4000 ms; në rastin e kthimit nuk do të injektohet asgjë dhe do të registroni vetëm kthimin e rritjes

## Filloni shpejt

Instalim (npm, paketë e shkurtë): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ose në Marketplace -> Shto Indeks -> Context Hub; mënyrat e dhëna lokale dhe arkivat.tgz me dependencat janë edhe të përdorura.
Reload po editoj në origjinë pa rëndësje të instalimit: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandat: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Kërkesat

DeepSeek Harness me mbështetje të paketës; Node.js/npm për instalim; vektorë lokale kërkojnë `cd embed && npm install --ignore-scripts`

## Notat

- `parameters` / `output.schema` në ctx.tools.register duhet të jenë shkencë e standarde (array `required: [...]`)
- Dokumentacioni i plotë dhe specifikatat janë në Shqip dhe Anglisht në docs/ dhe docs/i18n/.

## Licenca & Kredite

Shiko LICENSE në repositorinë; publikuar në npm si dsh-context-hub.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

