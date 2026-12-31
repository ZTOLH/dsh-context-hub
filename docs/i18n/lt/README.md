[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub – kontekstinis centras

Vienas papildinys, sujungiantis sutankinimą, atmintį ir įžvalgas į vieną DSH paketą: vieną kartą įdiekite, grynas ESM JavaScript pagrindiniame kompiuteryje be jokio kūrimo žingsnio ir duomenys saugomi vietinėje SQLite.

## Įvairūs požymiai

- Atmintis: posūkyje / pabaigoje dabartinis modelis ištraukia struktūrines atmintis, kurios atitinka 5 kokybės kriterijus prieš įrašant į SQLite
- Prisiminkite: hibridinis raktinis žodis + FTS5 trigramų įvertinimas su sinonimų išplėtimu, apimties svoriu ir laiko mažėjimu, pasirinktinai derinant su vektoriaus panašumu; įšvirkščiama į kitą veiksmą tik kaip nuoroda
- Paieškos kokybė: Context_hub_probe tikrina aukščiausią k pataikymo rodiklį su savaiminėmis užklausomis; Context_hub_explain pateikia balų suskirstymą pagal prekę
- Valdymas: seanso / projekto / pasaulinės pakopos, TTL archyvavimas, pajėgumų iškeldinimas ir konfliktų pakeitimas
- Compaction: reuses native DSH compaction; su tankintuvu: koncentratorius jis apvynioja summaryse() ir išsaugo santraukas kaip atmintį, kurioje galima ieškoti
- Sulenkto diapazono atkūrimas: ieško visame seanso žurnale, įskaitant sulankstytus diapazonus, ir atkuria pradinį tekstą pagal sekų diapazoną, santrauką arba grįžtamąjį išskleidimą
- Įžvalgos ir auditas: konteksto paviršiaus ir bendros prieigos raktai, sudėties suskirstymas, išvesties rezervas, vandens ženklas, sulankstyti diapazonai, naujausias sutankinimas, atminties sudėtis, pranešimų indeksas, išlaidų kreivė, minkštas ištrynimas, audito grandinė ir JSON eksportas
- Sunkus biudžetas: vieno atšaukimo įpurškimo riba yra 1200 žetonų ir 4000 ms; pasibaigus skirtajam laikui, nieko neįšvirkščiama ir registruojamas tik atšaukimo skirtasis laikas

## Greitas pradžia

Įdiegti (npm, plonas paketas): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Or via Marketplace -> Add Index -> Context Hub; Taip pat palaikomi vietiniai katalogai ir.tgz archyvai su priklausomybėmis.
Įkelkite iš naujo po redagavimo šaltinio iš naujo neįdiegę: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandos: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Reikalavimas

DeepSeek diržai su ryšulio atrama; Node.js/npm diegimui; vietiniams vektoriams reikia `cd embed && npm install --ignore-scripts`.

## Pastabos

- `parameters` / `output.schema` ctx.tools.register turi būti standartinė JSON schema (`required: [...]` masyvas).
- Visą dokumentaciją ir specifikacijas galima rasti supaprastinta kinų ir anglų kalbomis docs/ ir docs/i18n/.

## Licencijos ir kreditai

Žr. saugykloje LICENCIJA; paskelbta npm kaip dsh-context-hub.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

