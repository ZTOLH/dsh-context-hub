[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekst Hub

Üks plugin, mis kokku võtab kompaktse, mälu ja analüüs ühe DSH paketi: installeeritud ainult kord, täielik ESM JavaScript hostil, ilma eelkäivitamata, ja andmed salvestatakse looduses SQLite.

## Eesmärgid

- Mälu: kui tuleb või lõppu, võtab praegune model ühendatud mälu, mis läheb 5 kvaliteedi kriteeriumi kaudu enne SQLite andmebaasi kirjutamist
- Mälu: hibridvormi võtme + FTS5 trigrami arvutus, sõnastiku laiendusega, ulatusi ja aja kahjustusega, võimalikult kombinatsiooniga vektori analüüs; sisestatakse järgmiseks sammu täpsuseks ainult viitamiseks
- Saamise kvaliteet: context_hub_probe testib top-k tulemuse tõhusust ise loodud küsimustega; context_hub_explain annab iga elemendi arvutatud tulemuse jaoks
- Käsitluse juhtimine: sessioon/projekt/global tasemed, TTL arhivimine, kapasiteedi eemaldamine ja konflikti ülekirjutamine prevaadivad
- Kompaktsemine: kasutab originaalset DSH kompaktsemit; kompaktori kasutamisel: hub pakub summarize() funktsiooni ja salvestab kokkuvõtteid kui otsitavaid määrust
- Pärisvahetuse taastamine: otsib täieliku sessioonirekordi, sealhulgas püsitatud vahemikuid ning taastab algse teksti järjestusvahetuse, kokkuvõtte või korrutavalt laiendatud vormis
- Analüüs ja kontroll: konteksti pinnas ja kogu tokenite arv, koostis analüüs, väljastuse varustus, voolu tase, püsitatud vahemikud, viimane kompaktsemine, määruste koostis, sõnumi indeks, kogumise kõver, hoida korduvaid, kontrolli jadus ja JSON eksport
- Tugev piirang: üks kord kogutud tulemuse sisestamine on piiratud 1200 tokeni ja 4000 ms; timeout puhul ei sisesta midagi ja logitakse ainult kogumise timeout

## Kiire algus

Installeerimine (npm, väike pakett): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Või Marketplace -> Lisada indeks -> Context Hub; lähedased kataloogid ja.tgz arhiivid, mis sisaldavad sõltuvusi, on ka toetatud.
Uuendamine pärast allikas kirjutamist ilma uuesti installimata: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandid: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Nõuded

DeepSeek Harness, millel on pakettide toetus; Node.js/npm toetab installimist; loodud vektorid nõuavad `cd embed && npm install --ignore-scripts`

## Märkused

- `parameters` / `output.schema` ctx.tools.register sisu peab olema standardne JSON Schema (array `required: [...]`)
- Täielik dokumentatsioon ja speciifika on saadaval lihtsustatud keeles ja inglise keeles kataloogis docs/ ja docs/i18n/.

## Litsents ja krediidid

Vaata LICENSE repositorias; avaldatud npm-s kui dsh-context-hub.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

