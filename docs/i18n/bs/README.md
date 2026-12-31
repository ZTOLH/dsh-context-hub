[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekstni centar

Jedan dodatak koji zajedno kombinuje kompaktnost, memoriju i analizu u jednom paketu DSH: instaliraj samo jednom, čist ESM JavaScript na hostu bez koristenja build procesa, podaci se pohranjuju u lokalnom SQLite.

## Karakteristike

- Memorija: na svakom koraku ili kraju, trenutni model extrahuje strukturirane memorije koje prošle 5 kriterijuma kvaliteta pre nego što se upisaju u SQLite
- Pripomene: hibridna kombinacija ključnih reči i FTS5 trigram skoriranja sa razvojem sinonima, težinskim prilagodjenjem i vremenskom umanjenjem, opcionalno kombinovano s vektorskom sličnošću; uneseno u sledeći korak kao samo referenca
- Kvalitet dohvata: testovi context_hub_probe provjeravaju hit rate top-k s samog generisanja upita; context_hub_explain daje detaljne ocjene po stavku
- Upravljanje: razine sesije/projekta/globalne, arhivacija TTL, odbacivanje kapaciteta i konfliktna supstitucija imaju prioritet
- Skraćivanje: koristi nativno skraćivanje DSH; s kompaktorom: hub obavijeva summarize() i skladišti zbirke kao pretražive memorije
- Vraćanje zaključenih opsega: pretražuje cijeli log sesije uključujući zaključene opsege, i vraća originalni tekst prema rednom opsegu, zbirki ili obrnutom razvijanju
- Analize i audit: površina konteksta i ukupan broj tokena, raspored sastavnih elemenata, rezervacija izlaza, watermark, zaključeni opseg, posljednje skraćivanje, sastav memorije, indeks poruke, krivulja troška, odbacivanje, niz auditiranja i izvoz u JSON
- Tvrdi budžet: jedan unos spomena ograničen je na 1200 tokena i 4000 ms; ako se istekne vremenski limit, ništa nije uneseno i samo se logira timeout za pristup

## Brz početak

Instalacija (npm, smanjena paketa): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ili kroz Marketplace -> Dodaj indeks -> Context Hub; lokalne direktorije i.tgz arhive s ovisnostima su takođe podržane
Ponovno učitavanje nakon uređivanja izvora bez ponovne instalacije: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Naredbe: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Zahtjevi

DeepSeek Harness s podrškom za pakete; Node.js/npm za instalaciju; lokalni vektori zahtjevaju `cd embed && npm install --ignore-scripts`

## Uznake

- `parameters` / `output.schema` u ctx.tools.register mora biti standardni JSON Schema (niz `required: [...]`)
- Potpuna dokumentacija i specifikacije su dostupna na jednostavnom kineskom i engleskom jeziku u docs/ i docs/i18n/.

## Licencje i krediti

Pogledajte LICENSE u repozitoriju; objavljeno na npm kao dsh-context-hub.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

