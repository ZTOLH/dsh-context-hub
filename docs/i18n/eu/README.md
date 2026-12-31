[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

DSH sorta bakarrean trinkotzea, memoria eta ikuspegiak batzen dituen plugin bat: instalatu behin, ESM JavaScript hutsa ostalarian eraikitze urratsik gabe eta SQLite lokalean gordetako datuak.

## Berezitasunak

- Memoria: txanda/amaieran, egungo ereduak 5 kalitate-irizpide gainditzen dituzten memoria egituratuak ateratzen ditu SQLite-ra idatzi aurretik.
- Gogoratu: gako-hitz hibridoa + FTS5 trigramen puntuazioa sinonimoen hedapenarekin, esparruaren haztapenarekin eta denboraren gainbeherarekin, aukeran antzekotasun bektorialarekin konbinatuta; hurrengo urratsean injektatzen da erreferentzia gisa soilik
- Berreskuratze kalitatea: context_hub_probe-k top-k arrakasta-tasa probatzen du norberak sortutako kontsultekin; context_hub_explain-ek elementu bakoitzeko puntuazioaren banaketa ematen du
- Gobernantza: saio/proiektu/maila globalak, TTL artxibatzea, gaitasunaren desalojoa eta gatazkak gainditzea
- Trinkazioa: jatorrizko DSH trinkotzea berrerabiltzen du; trinkotzailearekin: hub-a summarize() biltzen du eta laburpenak biltegiratu daitezkeen memoria gisa gordetzen ditu
- Tolestutako barrutiaren leheneratzea: saioen erregistro osoa bilatzen du tolestutako barrutiak barne, eta jatorrizko testua leheneratzen du sekuentzia-barrutiaren, laburpenaren edo zabaltze itzulgarriaren arabera.
- Ikuskaritza eta auditoria: testuinguruaren azalera eta token totalak, konposizioaren banaketa, irteera-erreserba, ur-marka, tolestutako barrutiak, azken trinkotzea, memoriaren konposizioa, mezuen indizea, kostu-kurba, ezabatze leuna, auditoria-katea eta JSON esportazioa
- Aurrekontu gogorra: gogoratzeko injekzio bakarra 1200 token eta 4000 ms-tan mugatzen da; denbora-mugan ez da ezer injektatzen eta gogoratzeko denbora-muga bakarrik erregistratzen da

## Azkar hasi

Instalatu (npm, slim sorta): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Edo Marketplace bidez -> Gehitu aurkibidea -> Testuinguru-zentroa; menpekotasunak dituzten tokiko direktorio eta.tgz artxiboak ere onartzen dira.
Berriro kargatu iturria editatu ondoren berriro instalatu gabe: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandoak: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Beharrezkoak

DeepSeek arnesa sorta euskarriarekin; Node.js/npm instalaziorako; tokiko bektoreek `cd embed && npm install --ignore-scripts` behar dute.

## Oharrak

- `parameters` / `output.schema` ctx.tools.register-en JSON eskema estandarra izan behar da (`required: [...]` matrizea).
- Dokumentazio osoa eta zehaztapenak txineraz eta ingelesez eskuragarri daude docs/ eta docs/i18n/ atalean.

## Lizentzia eta kredituak

Ikus LIZENTZIA biltegian; npm-n argitaratua dsh-context-hub gisa.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

