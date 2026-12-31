[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Kontekst

Üks plugin, mis ühendab tiheduse, mälu ja teadmisi ühes DSH-pakendis: üks installimine, puhas ESM JavaScript hostis ilma ehitusastmega ja andmed salvestatud kohalikus SQLites.

## Eesmärgid

- Mälu: käiku/lõppu, praegune mudel ekstraheerib struktureeritud mälestused, mis läbida 5 kvaliteedi kriteeriumid enne kirjutatakse SQLite
- Tuleb meelde tuletada: hübriidsõna + FTS5 trigrammi hindamine koos sünonüümse laiendusega, ulatuse kaalutamisega ja aja langusega, valikuliselt kombineerituna vektorilise sarnasusega; lisatakse järgmisesse etappi ainult viiteina
- Tagasinõudmise kvaliteet: context_hub_probe testid top-k vastuste määr ise genereeritud päringutega; context_hub _ explain annab punktide jaotuse üksiku kohta
- Juhtimine: istung/projekt/global-tasemed, TTL arhiveerimine, võimsuse väljatõstmine ja konfliktide kõrvaldamine
- Kokkupakkumine: taaskasutab kodust DSH-kokkupakkumist; koos kompaktijaga: hub see pakib kokkuvõtteid ja säilitab kokkuvõtted otsitavate mälestuste kujul
- Paigaldatud vahemiku taastamine: otsib kogu istungjärgu, sealhulgas paigaldatud vahemaad, ja taastab algse teksti järjestikuse vahemiku, kokkuvõtte või pöördliku väljakujunemise järgi
- Uuringud ja auditeerimine: kontekstpindala ja kogutokenid, koostise jaotus, väljundreserv, veemärk, korrutatud vahemikud, hiljutine tihendamine, mälu koosseis, sõnumite indeks, kulukõver, pehme kustutus, auditeerimise ahela ja JSONi eksport
- Kõva eelarve: ühekordne tagasinõudmine on piiratud 1200 tokeniga ja 4000 ms; aegumise ajal ei tehta midagi ja ainult tagasinõude aegumine registreeritakse

## Kiire algus

Installeerimine (npm, õhukese komplektiga): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Või Marketplace -> Add Index -> Context Hub kaudu; ka kohalikud kataloogid ja.tgz arhiivid koos sõltuvustega on toetavad.
Loadige pärast allika redigeerimist uuesti installimata: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Käsk: ZTP0, ZTP1, ZTP2, ZTP3.

## Nõuded

DeepSeek Harness koos paketi toetusega; Node.js/npm paigaldamiseks; kohalike vektorite jaoks on vajalik `cd embed && npm install --ignore-scripts`.

## Märkused

- `parameters` / `output.schema` ctx.tools.registris peab olema standardne JSON- skeem (array `required: [...]`).
- Täielik dokumentatsioon ja spetsifikatsioon on saadaval lihtsustatud hiina ja inglise keeles alldocs/ ja docs/ i18n/.

## Litsents ja krediidid

Vt LICENSE registris; avaldatud npm-is kui dsh-context-hub.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

