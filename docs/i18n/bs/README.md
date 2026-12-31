[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekstni čvor

Jedan dodatak koji spaja zbijanje, memoriju i uvid u jedan DSH paket: instalirajte jednom, čisti ESM JavaScript na hostu bez koraka izgradnje i podatke pohranjene u lokalnom SQLite-u.

## Karakteristike

- Memorija: na kraju/kraju, trenutni model izvlači strukturirane memorije koje prolaze 5 kriterija kvalitete prije nego što se upisuju u SQLite
- Podsjetimo: hibridna ključna riječ + FTS5 trigramsko bodovanje sa proširenjem sinonima, ponderiranjem opsega i vremenskim opadanjem, opciono u kombinaciji sa sličnošću vektora; ubrizgano u sljedeći korak samo kao referenca
- Kvalitet preuzimanja: context_hub_probe testira top-k stopu pogodaka sa upitima koji su sami generirali; context_hub_explain daje raščlanjivanje rezultata po stavci
- Upravljanje: sesija/projekt/globalni nivoi, TTL arhiviranje, izbacivanje kapaciteta i sukob zamjena
- Sabijanje: ponovo koristi izvorno DSH sabijanje; sa kompaktorom: čvorište obavija summarize() i pohranjuje sažetke kao memorije za pretraživanje
- Obnavljanje presavijenog raspona: pretražuje cijeli dnevnik sesije uključujući presavijene opsege i vraća originalni tekst prema rasponu sekvenci, sažetku ili reverzibilnom odvijanju
- Uvidi i revizija: površina konteksta i ukupni tokeni, raščlanjivanje kompozicije, rezerva izlaza, vodeni žig, presavijeni rasponi, nedavno sažimanje, sastav memorije, indeks poruke, krivulja troškova, meko brisanje, lanac revizije i JSON izvoz
- Teški budžet: pojedinačna injekcija opoziva je ograničena na 1200 tokena i 4000 ms; na vremensko ograničenje ništa se ne ubrizgava i evidentira se samo vremensko ograničenje ponovnog poziva

## Brz početak

Instaliraj (npm, tanki paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ili preko Marketplace -> Dodaj indeks -> Kontekst Hub; Podržani su i lokalni direktoriji i.tgz arhive sa zavisnostima.
Ponovo učitaj nakon uređivanja izvora bez ponovne instalacije: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Naredbe: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Zahtjevi

DeepSeek uprtač sa podrškom za snop; Node.js/npm za instalaciju; lokalni vektori zahtijevaju `cd embed && npm install --ignore-scripts`.

## Uznake

- `parameters` / `output.schema` u ctx.tools.register mora biti standardna JSON shema (niz `required: [...]`).
- Kompletna dokumentacija i specifikacije dostupni su na pojednostavljenom kineskom i engleskom pod docs/ i docs/i18n/.

## Licencje i krediti

Vidi LICENCU u spremištu; objavljeno na npm-u kao dsh-context-hub.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

