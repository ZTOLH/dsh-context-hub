[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Batzuk, kompaktazioa, memoria eta azalpenak batu zuten DSH bundlean: instalatu bat, hostean ESM JavaScripta, ez duen konpilazioa, eta datuak lokalako SQLitean gordetzen dira.

## Berezitasunak

- Memoria: zeharkada/erabiltzailearen amaiera, modeloa estrukturaltzat jotzen du, 5 kalitate egitura bidez, eta SQLitean idatzi daiteke.
- Erantzun: mota hibrida, izena + FTS5 trigramen balioa, sinonimoak zehaztuta, zeharkaduraren balioa eta denbora desegitea, ekintza batzuk, vector similarityren bidez; hurrengoko pasatzean, erreferentzia bakarrik sartzen da.
- Erabiltzailearen kualitatea: context_hub_probe zehaztutako kategoria bateko hitzeko erabilera egitea zehaztutako kategoria bateko hitzeko erabilera egitea; context_hub_explain ematen du elementu bakoitzeko balioak
- Gobernuak: sesioa, proiektua eta globala maila, TTL arketasuna, kapacitatea kendu eta konfliktoen supersede
- Komprimazioa: DSH komprimazioa erabili; kompaktorekin: huba, summarize() funtzioa erabili eta azalpenak bilaketa egiteko memoria batzuk sortzen ditu
- Zerbitzuak: oinarizko loga bilatu eta zuzeneko testua itzartu, seq rangoa, azalpena edo berriztatzeko desfakturaz
- Azalpenak eta auditua: kontzeptuaren azalpena eta total token, komposizioaren zerrenda, iragazkia, watermak, zuzeneko zeregaitzak, komprimazioa, memoria komposizioa, mesajen indizea, kostua, ezabatzeko, audit-zerbitzuak eta JSON exporta
- Bidezko balioa: erabiltzailea 1200 token eta 4000 ms batekin zehaztuta dago; ordua iritsi bada, ez da erabiltzen eta soilik erabiltzaile-iritsi logotan dago

## Azkar hasi

Instalatu (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oraingoan Marketplace -> Ezarri Index -> Context Hub; kokapen lokalak eta.tgz arketak dependentzia dituztenekin ere onartzen dira.
Erabiltzailea edizioa egiten denean, ez da beharrezkoa instalatu: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandoak: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Beharrezkoak

DeepSeek Harness, bundle-ekin; Node.js/npm instalatzeko; kokapen lokalak `cd embed && npm install --ignore-scripts` behar dituzte.

## Oharrak

- `parameters` / `output.schema` ctx.tools.register batean, JSON Schema estandarra da (array `required: [...]`).
- Denboran dokumentazioa eta espezifikazioak docs/ eta docs/i18n/ bezalakoan, sinplifikatutako sinboloa eta ingelesezkoan daude.

## Lizentzia eta kredituak

Lehenengo, LICENSEa ikusi; npm-ean dsh-context-hub izan du.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

