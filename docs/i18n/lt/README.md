[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekstinis hubas

vienas pluginas, kuris sujungia kompaktumą, atmintį ir analizę vienoje DSH paketėje: instaluojama kartą, 100% ESM JavaScript namų kompiuteryje be konstravimo žingsnio, duomenys saugomi vietinėje SQLite

## Įvairūs požymiai

- Atmintis: kiekvieną keitimą ar pabaigą, dabartinis modelis ištraukia struktūrą atmintį, kuris pasieka 5 kokybės kriterijus, prieš būdama įrašytas į SQLite
- Atmintis: hibridinis klaviatūros žodžių ir FTS5 trigramų taikymas su sinonimų plėtimu, sritis keliu ir laiko kritika, priskirta vektoriniam panašumui; įkeltas į kitą žingsnį kaip tikslinio atsakymo tikslas
- Gauti kokybė: context_hub_probe testuoja top-k atitikimų kiekį su savo generuotais klausimais; context_hub_explain duoda elementų lygių skaičiavimo analizę
- Valdymas: sesijos, projektų ir globalių lygmenų, TTL archyvavimo, kapaciteto išmetimo ir konflikto perduodimo prioritetas
- Sukauptinimas: naudoja natūrinį DSH sukauptinimą; su compaktoriumi: hub apsisaugo summarize() ir saugo išvadas kaip ieškomoji atmintis
- Skleidžiamos diapazono atkūrimas: ieško viso sesijos žurnalo, įskaitant skleidžiamus diapazonus, ir atkuria originalų tekstą pagal sekos diapazoną, išvadą arba priešingą atkurtį
- Išvados ir auditas: kontekstinės paviršiaus ir viso žymėjimo kiekis, sudėtis, išvesties rezervas, vandens ženklas, skleidžiamos diapazonų, naujausios sukauptinimo, atminties sudėtis, žinyno indeksas, kainos krūvas, švelnus ištrinimas, auditinė grandinė ir JSON eksportas
- Tvirtas apribojimas: vieno atsakymo įtraukimo apribojimas yra 1200 žodžių ir 4000 ms; jei praeina laiką, nieko neįtraukia ir nurodoma tik atsakymo laiko klaida

## Greitas pradžia

Instalacija (npm, mažas paketas): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Arba per Marketplace -> Pridėti indeksą -> Context Hub; lokalūs katalogai ir.tgz archyvai su priklausomais komponentais taip pat yra palaikomi.
Atnaujinama po šaltinio redagavimo be atnaujinimo: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandos: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Reikalavimas

DeepSeek Harness su paketais; Node.js/npm naudojama instalacijai; lokalūs vektoriai reikalauja `cd embed && npm install --ignore-scripts`

## Pastabos

- `parameters` / `output.schema` ctx.tools.register turi būti standartinė JSON schemos (masyvas `required: [...]`)
- Pilna dokumentacija ir specifikacijos yra pateikta valstybinėje žodžių ir anglų kalbų šalyje docs/ ir docs/i18n/ kataloguose.

## Licencijos ir kreditai

Šią licenciją galima rasti repositorijoje; publikuota npm kaip dsh-context-hub.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

