[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · **Suomi** · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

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

