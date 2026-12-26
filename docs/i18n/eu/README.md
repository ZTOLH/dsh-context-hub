[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Kontestuaren hub

Plugin bat, konpaktua, memoria eta ikuspuntuak biltzen dituena DSH-ko multzo bakar batean: behin instalatu, ESM JavaScript garbia ostalaritzan eraikitzeko urratsik gabe, eta datuak SQLite tokikoan gordetzen dira.

## Berezitasunak

- Memoria: txanda/amaierakoan, egungo eredua 5 kalitate irizpide gainditzen dituzten memoria egituratutakoak ateratzen ditu SQLite-ri idatzita egon aurretik
- Gogoratu: hitza hibridoa + FTS5 trigramaren puntuazioa, hedapen sinonimarekin, esparru-pisuarekin eta denbora-desagertzearekin, aukeran bektore antzekotasunarekin konbinatuta; hurrengo urratsera erreferentzia gisa soilik injektatzen da
- Bilaketa kalitatea: context_hub_probe-k auto sortutako galderekin gehien jotzen dituen tasak probatzen ditu; context_hub-ek azalpenak puntu bakoitzeko puntuazioaren zatituak ematen ditu
- Gobernuak: saio/proiektuak/maila globalak, TTL-en artxibatzea, gaitasuna kentzea eta gatazkak konpontzea
- Kompakzioa: DSH konpakzio natiboa birrabiatzen du; kompaktagailuarekin: hub-a biltzen du laburpena ((() eta laburpenak bila daitezkeen oroitzapenak bezala gordetzen ditu
- Eremu tolesdura-berreskuratzea: saioaren eguneroko osoa bilatzen du, eremu tolesdurak barne, eta jatorrizko testua berreskuratzen du segidan, laburbilduz edo atzera egin daitekeen zabalkunde bidez
- Informazioa eta ikuskatzea: testuinguruaren azalera eta token guztiak, konposizioaren zatitzea, irteerako erreserba, ur-markak, eremu tolesgarriak, azkeneko konpaktua, memoria osatzea, mezuen indizea, kostuen kurba, ezabatu biguna, audituko katea eta JSON esportazioa
- Aurrekontu gogorra: atzera-aldaketa injekzio bakar bat 1200 token eta 4000 ms-ean mugazturik dago; denbora-pasa batean ez da ezer injektatzen eta atzera-aldi bakarra erregistratzen da

## Azkar hasi

Instalazioa (npm, pakete mehe bat): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Edo Marketplace -> Add Index -> Context Hub bidez; tokiko galderak eta.tgz artxiboak ere babesten dira.
Berriro kargatzea editatutakoan berriz instalatu gabe: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
`/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z aginduak.

## Beharrezkoak

DeepSeek Harness multzoaren laguntzaz; Node.js/npm instalazioetarako; tokiko vektorrek `cd embed && npm install --ignore-scripts` behar dute.

## Oharrak

- `parameters` / `output.schema` ctx.tools.register-eko json-eskemak (array `required: [...]`) estandarra izan behar du.
- Dokumentazio eta espezifikazio osoa txinatar sinplifikatuetan eta ingelesez daude eskuragarri docs/ eta docs/i18n/ izenburupean.

## Lizentzia eta kredituak

Ikus LICENSE errepositarioan; npm-en argitaratua dsh-context-hub gisa.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

