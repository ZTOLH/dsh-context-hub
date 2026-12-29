[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekstni centar

Jedan dodatak koji zajedno kombinira kompakciju, memoriju i analize u jednom paketu DSH: instaliraj samo jednom, čist ESM JavaScript na hostu bez koraka izrade, podaci se sprema u lokalnom SQLite.

## Označenja

- Memorija: na svakom koraku ili kraju, trenutni model extrahuje strukturirane memorije koje prolaze 5 kriterijuma kvalitete prije nego što se snimaju u SQLite
- Pripomjena: hibridna kombinacija ključnih riječi i FTS5 trigram skoriranja s proširenjem sinonima, težinskim omjerom i vremenskom umanjenjem, opcionalno kombinirana s vektorskom sličnošću; unesena u sljedeći korak kao samo referenca
- Kvalitet preuzimanja: context_hub_probe testira hit rate top-k s samog generiranog upita; context_hub_explain daje detaljne razlike po stavku
- Obrada: nivoi sesije/projekta/globalnih, arhivacija TTL, odbacivanje kapaciteta i suprotnost prevlače
- Skraćivanje: koristi nativno skraćivanje DSH; s kompaktorom: hub obavija summarize() i sprema zbirke kao pretražive spremište
- Vraćanje podataka iz zaključanih opsega: pretražuje cijeli log sesije uključujući zaključane opsege, a vraća originalni tekst prema rednom opsegu, zbirci ili obrnutom razvijenju
- Analize i audit: površina konteksta i ukupni tokeni, razgradnja sastava, rezervacija izlaza, vodnik, zaključani opisi, posljednje skraćivanje, sastav spremišta, indeks poruke, krivulja troškova, odbacivanje, niz auditiranja i izvoz u JSON
- Tvrdi budžet: jedan unos prikaza je ograničen na 1200 tokena i 4000 ms; ako dođe do vremenskog ograničenja, ništa se ne unosi i samo se logira vremensko ograničenje za prikaz

## Brz početak

Instalacija (npm, smanjena paketa): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ili kroz Marketplace -> Dodaj indeks -> Context Hub; lokalne direktorije i.tgz arhivne datoteke s ovisnostima su također podržane
Ponovno učitavanje nakon uređivanja izvornog sadržaja bez ponovne instalacije: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Naredbe: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Zahtjevi

DeepSeek Harness s podrškom za pakete; Node.js/npm za instalaciju; lokalni vektori zahtjevaju `cd embed && npm install --ignore-scripts`

## Unimka

- `parameters` / `output.schema` u ctx.tools.register mora biti standardni JSON Schema (niz `required: [...]`)
- Potpuna dokumentacija i specifikacije su dostupna u pojednostavljenoj kineskoj i engleskoj verziji u docs/ i docs/i18n/.

## Licencje i krediti

Pogledajte LICENSE u repozitoriju; objavljeno na npm kao dsh-context-hub.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

