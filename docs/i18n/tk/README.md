[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Kontekst merkezi

Deke-täk DSH bukjasynda dykyzlygy, ýady we düşünjeleri birleşdirýän bir plugin: bir gezek guruň, hiç hili ädim ädilmedik arassa ESM JavaScript we ýerli SQLite-de saklanýan maglumatlar.

## Öňki aýratynlyklar

- Oryat: öz gezeginde / ahyrynda, häzirki model SQLite ýazylmazdan ozal 5 hil ölçeginden geçýän gurluşly ýatlamalary çykarýar
- Rememberatda saklaň: sinonimi giňeltmek, göwrümiň agramy we wagtyň ýitmegi bilen gibrid açar söz + FTS5 trigram skor, islege görä wektor meňzeşligi bilen birleşdirilýär; indiki ädimde diňe salgylanma hökmünde sanjym edildi
- Gözlegiň hili: kontekst_hub_probe, özbaşdak döredilen talaplar bilen iň ýokary k urgy derejesini barlaýar; kontekst_hub_explain her elemente bal bölünişini berýär
- Dolandyryş: sessiýa / taslama / global derejeler, TTL arhiwi, mümkinçilikleri göçürmek we dawa-jenjel ýok
- Gysyş: ýerli DSH gysyşyny gaýtadan ulanýar; kompaktor bilen: jemlenen jemleýji () jemleýär we gysgaça mazmuny gözlenýän ýatlar hökmünde saklaýar
- Eplenen aralygy dikeltmek: eplenen aralyklary goşmak bilen doly sessiýa gündeligini gözleýär we asyl teksti seq diapazony, gysgaça mazmuny ýa-da tersine üýtgedip bolýar.
- Düşünjeler we audit: kontekstiň üstü we jemi bellikler, kompozisiýanyň bölünişi, çykyş ätiýaçlygy, suw belligi, eplenen aralyklar, soňky gysyş, ýadyň düzümi, habar görkezijisi, çykdajy egri, ýumşak öçürmek, gözegçilik zynjyry we JSON eksporty
- Gaty býudjet: bir gezek yzyna çagyryş sanjymy 1200 belgi we 4000 ms; wagty gutaranda hiç zat sanjym edilmeýär we diňe yzyna gaýtarmak wagty ýazylýar

## Tizden başlamak

Gurmak (npm, inçe bukja): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Marketa-da Marketplace arkaly -> Indeks goşuň -> Kontekst merkezi; baglylyklary bolan ýerli kataloglar we.tgz arhiwleri hem goldanýar.
Gaýtadan gurmazdan çeşmäni redaktirländen soň täzeden ýükläň: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Buýruklar: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Çykgytlar

Toplama goldawy bilen “DeepSeek Harness”; Gurmak üçin Node.js / npm; ýerli wektorlar `cd embed && npm install --ignore-scripts` talap edýär.

## Ýapyklamalar

- Ctx.tools.register-de `parameters` / `output.schema` adaty JSON shemasy bolmaly (`required: [...]` massiw).
- Doly resminamalar we spesifikasiýalar sadalaşdyrylan hytaý we iňlis dillerinde docs / and docs / i18n /.

## Lisans we kreditler

Ammarda LICENSE serediň; npm-de dsh-context-hub hökmünde çap edildi.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

