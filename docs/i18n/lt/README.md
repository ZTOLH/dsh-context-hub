[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Konteksto centras

Vienas įskiepis, kuris sujungia kompaktiškumą, atmintį ir įžvalgas viename DSH pakuotėje: įdiegti vieną kartą, grynas ESM JavaScript ant šeimininko be kūrimo žingsnio ir duomenys saugomi vietiniame SQLite.

## Įvairūs požymiai

- Atmintis: pavertimo / pabaigos metu dabartinis modelis išgauna struktūrizuotas atmintines, kurios atitinka 5 kokybės kriterijus prieš įrašant į SQLite
- Atminkite: hibridinis raktinis žodis + FTS5 trigramos įvertinimas su sinoniminiais išplėtimais, taikymo srities svoriu ir laiko mažėjimu, pasirinktinai kartu su vektorių panašumu; įvedamas į kitą etapą tik kaip nuoroda
- Atkūrimo kokybė: "context_hub_probe" bandymai, aukščiausias k atitikties rodiklis su savarankiškai generuotomis užklausos; "contex_hub_explain" pateikia balų suskirstymą pagal elementus
- Valdymas: sesijos/projekto/pasaulinės pakopos, TTL archyvavimas, pajėgumų išstojimas ir konfliktų pakeitimas
- Kompaktizavimas: pakartotinai naudoja natyvinį DSH kompaktavimą; su kompaktoriumi: centras apvynioja apibendrinimą ir saugo santraukas kaip ieškomus atminimus
- Perlenktų diapazonų atkūrimas: ieško viso sesijos žurnalo, įskaitant perlenktus diapazonus, ir atkuria pradinį tekstą pagal sekminių diapazoną, santrauką ar atvirkštinį išpletimą
- Įžvalgos ir auditas: konteksto paviršiai ir bendri žetonai, sudėties suskirstymas, išėjimo rezervas, vandens ženklas, sulankstytos diapazonos, naujausia kompaktizacija, atminties sudėtis, pranešimų indeksas, sąnaudų kreivė, švelnus pašalinimas, audito grandinė ir JSON eksportas
- Kietas biudžetas: vienkartinė atkūrimo injekcija yra apribota iki 1200 žetonų ir 4000 ms; per laiko tarpsnį niekas nėra įvedamas, o tik atkūrimas yra registruojamas

## Greitas pradžia

Įdiegti (npm, plonas paketas): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Arba Marketplace -> Add Index -> Context Hub; taip pat palaikomi vietiniai katalogai ir.tgz archyvai su priklausomybėmis.
Pakartotinis įkrovimas po šaltinio redagavimo be naujo diegimo: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandos: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Reikalavimas

"DeepSeek Harness" su paketo palaikymu; "Node.js/npm" diegimui; vietiniams vektoriams reikalingas `cd embed && npm install --ignore-scripts`.

## Pastabos

- `parameters` / `output.schema` ctx.tools.register turi būti standartinė JSON schema (matrica `required: [...]`).
- Visi dokumentai ir specifikacijos yra prieinami supaprastinta kinų ir anglų kalbomis docs/ ir docs/ i18n/.

## Licencijos ir kreditai

Licencijos saugykloje; paskelbta npm kaip dsh-context-hub.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

