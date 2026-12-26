[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Jedan plugin koji povezuje kompaktnost, memoriju i uvid u jedan DSH paket: jednom instalirati, čist ESM JavaScript na host bez izgradnje koraka, i podatke pohranjene u lokalnom SQLite.

## Karakteristike

- Memorija: na kraju/krajem trenutnog modela izvlače strukturirane memorije koje prolaze 5 kvalitetskih kriterijuma pre nego što budu napisane u SQLite
- Podsjetite: hibridna ključna reč + FTS5 trigramska ocena sa sinonimom proširenja, težine obima i vremenskim raspadom, opcionalno kombinovana s vektorskom sličnostjo; upijenjena u sledeći korak samo kao referenca
- Kvalitet prikupljanja: context_hub_probe testira top-k hit stopu sa samogradjenim upitima; context_hub _ explain daje razdvajanje bodova po elementu
- Uprava: sesije/projekti/globalni nivo, arhivacija TTL-a, raspuštanje kapaciteta i zamena sukoba
- Kompacija: ponovo koristi izvornu kompakciju DSH; sa kompaktorom: čvorom, obukava rezime() i skladišti rezime kao pretraživa memorija
- Obnova složenog dometa: pretraži cijeli dnevnik sesije uključujući složene domete i vraća izvorni tekst po sekvenčnom dometu, povodom ili reverzibilnom odlaganjem
- Uvidnosti i revizija: kontekstna površina i ukupni tokeni, razgradnja kompozicije, rezerva za izlazak, vodena oznaka, sklopljeni rasponovi, nedavno kompakcija, sastav memorije, indeks poruke, krivu troškova, soft delete, verifikacijski lanc i izvoz JSON
- Neobični budžet: jedna injekcija povlačenja je ograničena na 1200 tokena i 4000 ms; u vremenskoj prekidnici ništa se ne uvlači, a samo se upisuje vrijeme povlačenja

## Brz početak

Instalacija (npm, šljaka): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ili preko Marketplace -> Add Index -> Context Hub; lokalni direktoriji i.tgz arhivi sa zavisnostima su također podržani.
Prenošenje nakon uređivanja izvor bez ponovnog instaliranja: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandovi: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Zahtjevi

DeepSeek Harness sa podrškom za paket; Node.js/npm za instalaciju; lokalni vektori zahtevaju `cd embed && npm install --ignore-scripts`.

## Uznake

- `parameters` / `output.schema` u ctx.tools.registeru mora biti standardna JSON Schema (sporuka `required: [...]`).
- Kompletna dokumentacija i specifikacije dostupne su na pojednostavljenom kineskom i engleskom jeziku pod dokument/ i dokument/i18n/.

## Licencje i krediti

Pogledajte LICENSE u repozitoriju; objavljen na npm kao dsh-context-hub.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

