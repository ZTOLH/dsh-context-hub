[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Vienas plugin, kuris sujungia kompaktą, atmintį ir įžvalgus vienoje DSH pakuočiuose: vieną kartą įdiegti, švarią ESM JavaScript tinklalapyje be statymo žingsnio ir vietos SQLite saugomi duomenys.

## Įvairūs požymiai

- Atminties: dabartinis modelis ištraukia struktūrizuotas atmintį, kuris praeina 5 kokybės kriterijus prieš jį įrašydamas į SQLite
- Atminkite: hibridinis raktinis žodis + FTS5 trigramų įvertinimas su sinonimu išplėtimui, apimties svorio ir laiko sumažėjimu, pasirinktinai kartu su vektorių panašumu; įstrigtas į kitą žingsnį tik kaip nuorodą
- Atkūrimo kokybė: context_hub_probe testa aukščiausio lygio užklausų skaičių su savarankiškai sukurtais klausimais; context_hub _ explain duoda punktų rezultatų suskirstymą vienam punktui
- Valdymo sritis: sesijos/projektai/pasaulio lygiai, TTL archyvavimas, pajėgumų iškraipymas ir konfliktų perkirimas
- Kompacija: naudojasi gimtiniu DSH kompacija; su kompaktoriumi: centras jis apsiverčia apibendrinimas() ir saugoma santraukinius kaip paieškos atminties
- Paskutinės ribos atkurimas: ieško visą sesijos žurnalo, įskaitant paskutiną ribą ir atkurioja originalią tekstą pagal sekcijos ribą, santrauką ar grįžtamąjį iškrovimą
- Žvilgsniai ir auditą: konteksto paviršius ir visiški žvilgsniai, sudėties suskirstymas, išėjimo rezervas, vandens ženklas, sudėtingi intervalai, naujausia kompaktavimas, atminties sudėtis, pranešimų indeksas, sąnaudų kreivė, minkštas pašalinimas, audito grandinė ir JSON eksportas
- Sunkus biudžetas: vienas atšaukimo injekcija yra apribota 1200 žetonų ir 4000 ms; per laiko trukmę niekas nėra įšvirkšta, o tik atsiskaitymas užregistruojamas

## Greitas pradžia

Įmontuoti (npm, smulkų paketas): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Arba per "Marketplace -> Add Index -> Context Hub"; taip pat remiami vietos direktorijos ir.tgz archyvai su priklausomybėmis.
Atsisiųsti po redaguojančių duomenų šaltinis be perstatymo: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandai: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`.

## Reikalavimas

DeepSeek Harness su paketų palaikymo sistema; Node.js/npm įrengimui; vietiniams vektoriams reikia `cd embed && npm install --ignore-scripts`.

## Pastabos

- `parameters` / `output.schema` ctx.tools.register turi būti standartinė JSON schema (sistemas `required: [...]`).
- Visos dokumentacijos ir specifikacijos yra prieinamos paprasčiausias kinų kalba ir anglų kalba, nurodant dokumentus/ ir dokumentus/i18n/.

## Licencijos ir kreditai

Žr. LICENSE saugykloje; paskelbtas npm kaip dsh-context-hub.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

