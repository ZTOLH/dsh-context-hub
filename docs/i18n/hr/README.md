[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Jedan plugin koji povezuje kompaktnost, pamćenje i uvide u jednom DSH paketu: jednom instalirati, čist ESM JavaScript na hostu bez koraca izgradnje i podaci pohranjeni u lokalnom SQLite.

## Označenja

- Pamćenje: na kraju/krajem trenutnog modela izvlače strukturirane pamćenja koje prolaze 5 kvalitetskih kriterija prije nego što budu napisane SQLite
- Podsjetimo: hibridna ključna riječ + FTS5 trigramska ocjena s sinonimom proširenja, težine obima i vremenskog propadanja, opcijno kombinirana s vektorskom sličnostjo; ubrizgava se u sljedeći korak samo kao referent
- Kvalitet prikupljanja: context_hub_probe testira vrhunski k hit stopa s samostalno generiranim upitima; context_hub _ explain daje razdvajanje bodova po elementu
- U skladu s člankom 1. stavkom 3. točka 4.
- Kompacija: ponovno koristi izvornu DSH kompakciju; sa kompaktorom: čvorom obukao je podsumice() i pohranjuje povzetek kao tražljive uspomene
- Obnova složenog raspona: pretražuje cijeli dnevnik sesije uključujući složene rasponove i vraća izvorni tekst po razponu, podsumici ili reverzibilnom odvijaju
- Uvod i revizija: kontekstna površina i ukupni tokeni, razgradnja sastava, rezerva izlaza, vodena oznaka, sklopljeni rasponovi, nedavno spajanje, sastav memorije, indeks poruke, krivu troškova, soft delete, audit lanca i izvoz JSON-a
- Uloženi proračun: jedna injekcija povlačenja je ograničena na 1200 tokena i 4000 ms; u vremenskoj prekidnici ništa se ne uvlači, a registrirana je samo upotreba vremena povlačenja

## Brz početak

Ugrađen (npm, tanki paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ili putem Marketplace -> Add Index -> Context Hub; lokalni direktoriji i.tgz arhivi s zavisnostima također su podržani.
Priključivanje nakon uređivanja izvor bez ponovno instalacije: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
U skladu s člankom 4. stavkom 1. točka 3.

## Zahtjevi

DeepSeek Harness s podrškom za paket; Node.js/npm za instalaciju; lokalni vektori zahtijevaju `cd embed && npm install --ignore-scripts`.

## Unimka

- `parameters` / `output.schema` u ctx.tools.registeru mora biti standardna JSON Schema (sporuka `required: [...]`).
- Potpuna dokumentacija i specifikacije dostupne su na pojednostavljenom kineskom i engleskom jeziku pod dokumentima/ i dokumentima/i18n/.

## Licencje i krediti

U skladu s člankom 1. stavkom 3. točka 2.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

