[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Një shtojcë që sjell kompaktimin, kujtesën dhe njohurinë së bashku në një paketë të vetme DSH: instalojë një herë, JavaScript i pastër ESM në host pa asnjë hap ndërtimi, dhe të dhënat e ruajtur në SQLite lokale.

## Karakteristikat

- Memoria: në kthesë/fund, modeli aktual nxjerr kujtime të strukturuara që kalojnë 5 kriteret e cilësisë para se të shkruhen në SQLite
- Përkujto: fjalë kyçe hibride + FTS5 trigram score me zgjerim sinonim, pesimin e fushës dhe rënien e kohës, opsionelisht të kombinuar me ngjashmëri vektorike; injektuar në hapin tjetër vetëm si referencë
- Cilësia e marrjes: context_hub_probe tesht top-k hit rate me pyetjet e vetë gjeneruara; context_hub _ explain jep shpërbërje të rezultatit për element
- Qeverisja: sesione/projekti/nive globale, arkivizimi i TTL-së, zhvendosja e kapaciteteve dhe zëvendësimi i konflikteve
- Kompaktimi: ripërdor kompaktimin e DSH-së natiale; me kompaktor: hub ai mbulon përmbledhje() dhe ruh përmbledhje si kujtime të kërkueshme
- Rritja e rrezeve të përbërë: kërkon regjistrimin e tërë të sesionit duke përfshirë rrezet e përbërë dhe rikonstrua tekstin origjinal nga rreza, përmbledhje ose zbritje reversibël
- Shkenca dhe auditi: sipërfaqe kontekstuale dhe tokens totale, shpërbërje e përbërjes, rezervi i prodhimit, markë uji, rrethe të përmbysura, kompaktim i fundit, përbërje e memories, indeks i mesazhit, kurba e kostës, shkarkimi i butë, zinxhir i auditimit dhe eksport i JSON
- Budgjetë e vështirë: një injeksion i vetëm i tërheqjes është i kufizuar në 1200 token dhe 4000 ms; në kohë të mbyllur asgjë nuk injizohet dhe regjistrohet vetëm koha e tërheqjes

## Filloni shpejt

Instalimi (npm, paketë e hollë): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ose përmes Marketplace -> Add Index -> Context Hub; adresat lokale dhe arkivat.tgz me varësi gjithashtu mbështeten.
Reload pas redaktimit burim pa ri-instalacion: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandimet: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Kërkesat

DeepSeek Harness me mbështetje të bundive; Node.js/npm për instalim; vektorët lokalë kërkojnë `cd embed && npm install --ignore-scripts`.

## Notat

- `parameters` / `output.schema` në ctx.tools.register duhet të jetë Shema standarde JSON (array `required: [...]`).
- Dokumentacioni i plotë dhe specifikimet janë në dispozicion në gjuhën kineze e thjeshtë dhe anglisht në dokumentet / dhe docs/i18n/.

## Licenca & Kredite

Shih LICENSE në repositori; botuar në npm si dsh-context-hub.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

