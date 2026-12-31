[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Jedan dodatak koji donosi kompakciju, memoriju i uvide zajedno u jednom DSH paketu: instalirati jednom, čisti ESM JavaScript na domaćinu bez koraka izgradnje, a podaci pohranjeni u lokalnom SQLite.

## Označenja

- Memorija: na kraju, trenutni model izvlači strukturirane memorije koje prolaze 5 kriterija kvalitete prije nego što se napišu u SQLite
- Sjećanje: hibridna ključna riječ + FTS5 trigramska ocjena s sinonimskim proširenjem, ponderiranjem opsega i vremenskim raspadom, po izboru u kombinaciji s vektorskom sličnošću; uneta je u sljedeći korak samo kao referenca
- Kvaliteta pretraživanja: context_hub_probe testira top-k stopu uspjeha s samostalno generiranim upitima; context_Hub_explain daje razvrstavanje bodova po elementima
- Upravljanje: sesija/projekat/globalni nivoi, arhiviranje TTL-a, uklanjanje kapaciteta i zamjena sukoba
- Kompakcija: ponovno koristi izvornu DSH kompakciju; s kompaktorom: čvorište zavije sažeti i pohranjuje sažetke kao pretraživačke uspomene
- Obnavljanje sa sklopljenim rasponom: pretražuje cijeli dnevnik sesije, uključujući sklopljene rasporede, i vraća izvorni tekst po slijednom rasponu, sažetku ili reverzibilnom odlaganju
- Izvješća i revizija: kontekst površine i ukupni tokeni, razvrstavanje sastava, izlazna rezerva, vodeni žig, preklopljeni opsegovi, nedavna kompakcija, sastav memorije, indeks poruka, krivulja troškova, mekano brisanje, lanac revizije i izvoz JSON-a
- Tvrdi proračun: jedna injekcija povlačenja ograničena je na 1200 tokena i 4000 ms; pri prekidu trajanja ništa se ne ubrizgava, a samo se prijavljuje prekid trajanja

## Brz početak

Upućivanje (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ili putem Marketplace -> Add Index -> Context Hub; podržani su i lokalni direktoriji i.tgz arhive s ovisnostima.
Ponovno učitavanje nakon uređivanja izvora bez ponovno instaliranja: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Zapovijedi: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Zahtjevi

DeepSeek Harness s podrškom za pakete; Node.js/npm za instalaciju; lokalni vektori zahtijevaju `cd embed && npm install --ignore-scripts`.

## Unimka

- `parameters` / `output.schema` u ctx.tools.register mora biti standardna JSON shema (slika `required: [...]`).
- Potpuna dokumentacija i specifikacije dostupni su na pojednostavljenom kineskom i engleskom jeziku pod docs/ i docs/i18n/.

## Licencje i krediti

Vidi LICENCE u repozitoriju; objavljeno na npm kao dsh-context-hub.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

