[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Jedan dodatak koji spaja kompakciju, memoriju i uvide u jedan DSH paket: instalirati jednom, čisti ESM JavaScript na domaćinu bez koraka izgradnje, i podaci pohranjeni u lokalnom SQLitu.

## Karakteristike

- Memorija: na početku/kraju, trenutni model izvlači strukturirane memorije koje prolaze 5 kriterijuma kvaliteta pre nego što budu napisane u SQLite
- Podsećanje: hibridna ključna riječ + FTS5 trigramska ocjena s sinonimnim proširenjem, ponderiranjem opsega i vremenskim raspadom, po izboru u kombinaciji sa vektorskom sličnošću; uneta je u sljedeći korak samo kao referenca
- Kvalitet pretraživanja: context_hub_probe testovi top-k hit stopa sa samostalno generisanim upitima; context_hub _ explain daje podelu poena po stavci
- Upravljanje: sesija/projekat/globalni nivoi, arhiviranje TTL-a, iseljavanje kapaciteta i zamjena sukoba
- Kompakcija: ponovna upotreba izvorne DSH kompakcije; sa kompaktorom: čvorom se omota sumira i pohranjuje sažetke kao memorije za pretraživanje
- Obnova sa sklopljenim opsegom: pretražuje cijeli dnevnik sesije uključujući sklopljene opsega, i vraća izvorni tekst po seq opsegu, sažetku ili reverzibilnom odlaganju
- Podaci i revizija: površina konteksta i ukupni tokeni, razgradnja kompozicije, izlazna rezerva, vodeni žig, preklopljeni opsegovi, nedavna kompakcija, sastav memorije, indeks poruka, krivulja troškova, mekano brisanje, lanac revizije i izvoz JSON-a
- Tvrdi budžet: jednokratna injekcija povlačenja ograničena je na 1200 tokena i 4000 ms; pri prekidu trajanja ništa se ne ubrizgava, a samo se prijavljuje prekid trajanja

## Brz početak

Instalacija (npm, slim paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ili preko Marketplace -> Add Index -> Context Hub; lokalni direktorijumi i.tgz arhive sa zavisnostima su takođe podržani.
Ponovno učitavanje nakon uređivanja izvora bez ponovnog instaliranja: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Zapovijedi: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Zahtjevi

DeepSeek Harness sa paket podrške; Node.js/npm za instalaciju; lokalni vektori zahtijevaju `cd embed && npm install --ignore-scripts`.

## Uznake

- `parameters` / `output.schema` u ctx.tools.register mora da bude standardna JSON shema (slika `required: [...]`).
- Kompletna dokumentacija i specifikacije dostupni su na pojednostavljenom kineskom i engleskom jeziku pod docs/ i docs/i18n/.

## Licencje i krediti

Vidi LICENCE u repozitoriju; objavljeno na npm kao dsh-context-hub.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

