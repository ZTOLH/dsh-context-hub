[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Testuingurua Hub

Plugin batek konpaktazioa, memoria eta ikuspegiak DSH pakete bakar batean biltzen ditu: behin instalatuta, ESM JavaScript garbia ostalaritzan eraikitzeko urratsik gabe, eta datuak SQLite lokalean gordeta.

## Berezitasunak

- Memoria: bihurgunean / amaieran, egungo ereduak 5 kalitate-irizpideak gainditzen dituzten memoria estrukturatuak ateratzen ditu SQLite-ra idatzi aurretik
- Gogorarazi: hitz gako hibridoa + FTS5 trigrama puntuazioa hedapen sinonimikoarekin, esparruaren pisuarekin eta denbora-hondaketarekin, aukeran bektoreen antzekotasunarekin konbinatuta; hurrengo urratsean erreferentzia gisa bakarrik txertatzen da
- Berreskuratzearen kalitatea: testuingurua_hub_probe probak auto-sortutako kontsulta batzuekin top-k hit tasa; context_hub_explain elementu bakoitzeko puntuazioen banaketak ematen ditu
- Gobernantza: saioak/proiektuak/maila globalak, TTL artxibatzea, edukiera desegitea eta gatazkak ordezkatzea
- Konpaktuazioa: bertako DSH konpaktazioa berrerabiltzen du; konpaktagailuarekin: bilguneak laburbilduz biltzen ditu eta laburpenak bilatzeko memorian gordetzen ditu
- Gune tolesdura berreskuratzea: saioaren erregistro osoa bilatzen du, tarte tolesdunak barne, eta jatorrizko testua berreskuratzen du segida-tartearen, laburpenaren edo zabalkunde iraunkorraren arabera
- Ikuspegiak eta auditoria: testuinguruko gainazaleko eta guztirako tokenak, konposizioaren banaketa, irteerako erreserba, ur-marka, gune tolestuak, azken konpaktuazioa, memoriako konposizioa, mezuen indizea, kostuen kurba, ezabatu soila, auditoria katea eta JSON esportatzea
- Aurrekontu gogorra: berreskuratze-injekzio bakar bat 1200 token eta 4000 ms-rekin mugatzen da; timeout-ean ez da ezer injektatzen eta soilik recall-timeout erregistratzen da

## Azkar hasi

Instalatu (npm, pakete mehe bat): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Edo Marketplace -> Add Index -> Context Hub-en bidez; eskualdeko direktorioei eta.tgz artxiboei ere laguntzen zaie.
Berriz kargatu iturria editatutakoan, berrabiarazi gabe: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandoak: `/context-hub compact`, `/context-hub status`, ZPT2Z eta `/context-hub forget/supersede/audit/log/export`.

## Beharrezkoak

DeepSeek Harness paketeak onartzen dituena; Node.js/npm instalazioa egiteko; bertako bektoreek `cd embed && npm install --ignore-scripts` behar dute.

## Oharrak

- ctx.tools.register-eko `parameters` / `output.schema` JSON eskema estandarra izan behar da (`required: [...]` multzoa).
- Dokumentazio osoa eta zehaztapenak Txinera sinplifikatuan eta ingelesez daude eskura docs/ eta docs/ i18n/.

## Lizentzia eta kredituak

Ikus LIZENCIA biltegian; npm-n dsh-context-hub bezala argitaratua.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

