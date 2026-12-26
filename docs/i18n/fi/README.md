[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekstikeskus

Yksi liitännäinen, joka yhdistää kontekstin tiivistyksen, muistin ja oivallukset yhteen pakettiin DeepSeek Harnessille (DSH): kertainstallaatio, puhdas ESM-JavaScript isäntäpuolella ilman käännöstä, tiedot paikallisessa SQLite:ssä.

## Pääominaisuudet

- Muisti: turn/end-vaiheessa nykyinen malli poimii jäsennellyt muistot, jotka läpikäyvät 5 laatuvaatimusta ennen SQLite-tallennusta
- Haku: hybridipisteyttäminen avainsanat + FTS5 trigram synonyymilaajennuksella, aluepainoilla ja ajallisella vaimennuksella, valinnaisesti vektorisamankaltaisuudella; syötetään seuraavaan askeleeseen merkittynä 'vain viittaukseksi'
- Tiivistys: käyttää DSH:n natiivia kompaktiointia; compactor: hub kääriin summarize() ja tallentaa yhteenvedot haettaviksi muistoiksi
- Palautus: hae koko lokista myös tiivistetyt osuudet mukaan, palauta seq-välillä, yhteenvedolla tai käännettävällä unfoldilla N askeleen verran
- Oivallukset ja tarkastus: tokenikulutus, vesimerkki, muistin koostumus, pehmeä poisto, tarkastusketju, JSON-vienti, suhdegraafi ja viestihakemisto
- Tiukka budjetti: rajoitus 1200 tokenia ja 4000 ms per haku; 7-kielinen paneeli välittömällä vaihdolla

## Pikakäynnistys

Asennus (npm, slim-paketti): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Tai Marketplace → Add Index → Context Hub; tukee myös paikallista kansiota tai .tgz-tiedostoa riippuvuuksineen.
Uudelleenlataus lähdekoodin muokkauksen jälkeen ilman uudelleenasennusta: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komennot: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Järjestelmävaatimukset

DeepSeek Harness, joka tukee paketteja; Node.js/npm asennukseen; paikalliset vektorit vaativat `cd embed && npm install --ignore-scripts`.

## Huomautukset

- `parameters` / `output.schema` kohteessa ctx.tools.register tulee olla standardi JSON Schema (`required: [...]` -taulukko).
- Täydelliset ohjeet ja määrittelyt ovat kiinaksi ja englanniksi kansioissa docs/ ja docs/i18n/.

## Lisenssi ja kiitokset

Katso LICENSE repositoriossa; julkaistu npm:ssä nimellä dsh-context-hub.

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](../../../README.md)

