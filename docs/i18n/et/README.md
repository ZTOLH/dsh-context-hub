[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Üks plugin, mis ühendab kompakteerimist, mälu ja teadmisi ühes DSH pakendis: paigaldage kord, puhas ESM JavaScript võõrvalehele ilma ehitusjärgeta ning andmed paiknevas SQLites.

## Eesmärgid

- Mälu: praegune mudel võtab käivituses/ lõpus välja struktureeritud mälestused, mis läbivad 5 kvaliteedi kriteeriumi enne kui need kirjutatakse SQLite'ile
- Tuleb meelde: hübriidne võtmesõna + FTS5 trigrami tulemused koos sünonüümide laienemisega, ulatuse kaalumisena ja aja langemisega, valikuliselt kombineeritud vektorilise sarnasusega; süstitatud järgmisesse sammule ainult viiteina
- Tagastamise kvaliteet: context_hub_probe testib top-k hit-kogust ise tekitatud päringutega; context_hub _explain annab punktide kohta tulemuste jaotuse
- Juhtimine: istung/projektid/ülemaailmne tasand, TTL arhiivimine, võimsuse väljaviimine ja konfliktide asendamine
- Kompaktsioon: kasutab uuesti native DSH kompaktsiooni; kompaktoriga: hub, see pakub kokkuvõtte() ja ladustab kokkuvõtteid otsitavate mälestuste moodi
- Pikkva valiku taastamine: otsib kogu istungilogi, sealhulgas kaetud valikuid, ja taastab originaaltekstist seküülvaliku valiku, kokkuvõtte või pööratava avamise järgi
- Vaatmised ja auditi: kontekstisisu ja kogutoodete ülesehitus, koostise jaotamine, väljundreserv, veemärk, kaetud vahemikud, hiljutine kompakteerimine, mälu koosseisus, sõnumite indeks, kulujuht, pehme kustutamine, auditi keet ja JSON eksportimine
- Kurat eelarve: üks kordne tagasivõtmine on piiratud 1200 ja 4000 ms; aegupingutel ei süsteta midagi ja registreeritakse ainult tagasivõtmise aegupingut

## Kiire algus

Install (npm, õrn pakk): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Või Marketplace -> Add Index -> Context Hub; kohalikud direktoriumid ja.tgz arhiivid sõltuvustega on ka toetavad.
Kinnitusjärgsed ümberlaadimine ilma taasse paigaldamata: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Juhised: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Nõuded

DeepSeek Harness koos pakendi toetusega; Node.js/npm paigaldamiseks; kohalikud vektorid vajavad `cd embed && npm install --ignore-scripts`-d.

## Märkused

- `parameters` / `output.schema` ctx.tools.registeris peab olema standard JSON Schema (sarja `required: [...]`).
- Täielik dokumentatsioon ja spetsifikatsioon on saadaval lihtsustatud hiina ja inglise keeles all doc/ ja doc/i18n/.

## Litsents ja krediidid

Vt litsents repository; avaldatud npm kui dsh-context-hub.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

