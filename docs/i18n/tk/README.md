[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Kontexti Hub

Bir plugin kompaktlyk, ýatlatma we düşünjeleri bir DSH paketinde birleşdirýär: bir gezek gurulmak, öý eýesine bina stepsiz arassa ESM JavaScript we ýerli SQLite-de saklanan maglumatlar.

## Öňki aýratynlyklar

- Ýady: burunda / soňunda, häzirki model SQLite ýazylmazdan öň 5 sany hasyl kriteriýesini geçen gurluşykly ýadamylar çykaryp alýar
- Ýadyňyzdamy: hibrid açar söz + FTS5 trigramlary, synonim uzalmagy, älem-deňsilik we wagtly-dazalanmagy bilen deňeşdirilýän, mümkin boldugyndan vektor meňzeşligi bilen birleşdirilen; diňe bir görkezme hökmünde indiki ädimde seret
- Çykyş kalitesi: context_hub_probe özbaşdak döredilen sorawlar bilen üst-k barlama derejesini synlaýar; context_hub _ explain her bir element üçin skorlary bölýär
- Ýolbaşçylyk: sessiýa/projek/global derejeler, TTL arhiwlenmegi, kapasityň kowulmagy we çatışmalaryň ýitirilmegi
- Compaction: DSH kompaktasyny gaýta ulanýar; kompakty bilen: hub ony guýýar gysgaça ((() we gysgaçalary gözleýän ýatlamalar ýaly saklaýar
- Gümüşlenilen aralygyň gaýtarylmagy: gümşüli sessiýa günotaryny, şol sanda ýapyşlan aralyklary barlap, esasy metni serişde aralyk, gysgaça ýa-da gaýd edilýän açylmak bilen gaýtarýar
- Öwrenme we seret: kontekst ýüzi we jem tokenleri, düzüm bölegi, çykyş rezervleri, suw mertibi, ýapylýan aralyklar, soňky kompaktlyk, ýatlama kompozytsiýasy, habar indeksiniň, baha kömegi, ýönekeý silmek, seretme zähmetini we JSON esbaplaryny eksport etmek
- Gaty budjet: bir ýatyrma süpüri 1200 token we 4000 ms bilen bagly; wagtdan soň hiç zat süpürilmeýär we diňe ýatyrma süresi ýazylýar

## Tizden başlamak

Installaç (npm, ýüklü paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ýa-da Marketplace -> Add Index -> Context Hub arkaly; ýerli direktoriýeler we.tgz arhiwleri hem baglanyşyklylyklar bilen goldalýar.
Edit edeninden soň gaýd et: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Buýruklar: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`.

## Çykgytlar

DeepSeek Harness bilen bagly goldaw; Node.js/npm quraşdyrmak üçin; ýerli vektorlar `cd embed && npm install --ignore-scripts` talap edýär.

## Ýapyklamalar

- ctx.tools.registerde `parameters` / `output.schema` standart JSON Şkemasy (`required: [...]` serik) bolmaly.
- Täze maglumat we täzedenlik sadalatly çin we iňlis dilinde doks/ we doks/i18n/ diýen bölümde bar.

## Lisans we kreditler

Npm-de dsh-konteks-hub hökmünde çap edilen depgoriýadaky LISENSÝA serediň.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

