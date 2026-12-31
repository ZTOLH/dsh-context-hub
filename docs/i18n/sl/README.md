[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Ena vtičnica, ki združuje kompaktnost, spomin in vpoglede v en paket DSH: enkrat namestite, čist ESM JavaScript na gostitelju brez gradnje in podatki shranjeni v lokalnem SQLite.

## Značilnosti

- Pomnilnik: v obračunu/koncu trenutni model izvleče strukturirane spomine, ki preidejo 5 kakovostnih meril pred pisanjem v SQLite
- Podjetje, ki je v skladu s členom 4 (2) (a) Uredbe (EU) št. 1308/2013, je lahko na podlagi tega določila izroči od:
- Kvaliteta pridobivanja: testiranje konteksta_hub_probe z samostojnimi vprašanji; v kontekstu_hub_explain je prikazano razčlenitev ocene na postavko
- Upravljanje: zasedanje/projekt/globalne ravni, arhiviranje TTL, iztrebljanje zmogljivosti in nadomestitev konfliktov
- Kompakcija: ponovno uporablja domačo kompakcijo DSH; z kompaktorjem: središčem zavija povzetek() in shrani povzetke kot iskanje spominov
- Obnova z zloženo razdaljo: iskanje celotnega dnevnika zasedanja, vključno s zloženi razdelji, in obnova izvirnega besedila po razdelku, povzetek ali reverzibilni odkritje
- Vpogled in revizija: kontekstna površina in skupni tokeni, razgradnja sestave, rezerva izhoda, vodena oznaka, zloženi obseg, nedavna kompakcija, skladba pomnilnika, indeks sporočil, krivulja stroškov, mehka izbris, veriga revizije in izvoz JSON
- Trdi proračun: en sam vzmetni vbrizgaj je omejen na 1200 žetonov in 4000 ms; pri preostalih urah se nič ne injicirata in se zapisuje samo izpitno časovno izbruh

## Hitro začetek

Vstavitev (npm, šibka paketa): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ali preko Marketplace -> Add Index -> Context Hub; podpirajo se tudi lokalni direktoriji in.tgz arhivi z odvisnostmi.
Ponovno naloženje po urejanju vir brez ponovne namestitve: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Zapovedi: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`.

## Zahteve

DeepSeek Harness z podporo paketov; Node.js/npm za namestitev; lokalni vektorji zahtevajo `cd embed && npm install --ignore-scripts`.

## Opombe

- `parameters` / `output.schema` v ctx.tools.registerju mora biti standardna shema JSON (razpored `required: [...]`).
- Popoln dokument in specifikacije so na voljo v preprostem kitajskem in angleškem jeziku pod dokumentom/ in dokumentom/i18n/.

## Licenca in krediti

Glej LICENSE v repozitoriju; objavljeno na npm kot dsh-context-hub.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

