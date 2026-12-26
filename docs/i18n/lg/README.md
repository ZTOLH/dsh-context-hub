[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin emu ekutte obutoba, okujjukira n'okumanya awamu mu ddwaaliro limu ly'e DSH: okuteeka omulundi gumu, ESM JavaScript entuufu ku host nga tewali kibeetaagisa, n'obubaka obuli mu SQLite y'omu kitundu.

## Ebintu

- Memory: ku mutendera/enkomerero, emizannyo egyo gy'ekika kino gifulumya eby'okujjukira ebirina engeri 5 ez'obugagga nga tebannayingira mu SQLite
- Jjukira: ekigambo ekikulu eky'ekikaafiiri + FTS5 trigram scoring nga kizingiramu okugaziya, obuzitoovu bw'obuyinza n'okufiirwa ekiseera, oba nga kisobola okukozesebwa mu ngeri y'okusaanagana; gikwate mu siteegi ey'okubiri ng'ekiraga nti wabaawo akabonero.
- Obulungi bw'okuzuula: context_hub_probe ebikebera omuwendo gw'okukubisa ku ntikko n'ebibuuzo ebifulumiziddwa; context_hub _ explain ebawa obuwumbizi bwa buwumbi buli kintu
- Obukulembeze: olukiiko/olupapula/ebifo eby'ensi yonna, okukuuma TTL, okuggya obusobozi n'okuvvuunuka enkaayana
- Compaction: ekozesa ensimbi za DSH ez'omunda; nga zikolera ku compactor: hub etera okubikka okusumulula() era n'ekuŋŋaanya ebivvuunulwa ng'ebirowoozo eby'okunoonyereza
- Okuzzaawo ekitundu eky'okuwummula: okunoonyereza ku lunyiriri lw'emirimu yonna nga mw'otwalidde n'ebitundu eby'okuwummulamu, n'okuddaabiriza ekyawandiikibwa eky'olubereberye ng'ekitundu ky'ekifaananyi, eky'omugaso oba eky'okukyusaamu kifulumizibwa
- Okunoonyereza n'okukebera: enkulaakulana y'ekitundu n'obubonero bwonna, okuteeka mu nkola obubonero, obwesimbu bw'ebiwandiiko, akawunta w'amazzi, ebitundu ebyakolebwa, okukomya obudde, obw'okujjukira, omutwe gw'obubaka, ekika kya ssente, okukyusa obulungi, akakolero k'okukeberera n'okuggyawo JSON
- Ssente ez'amaanyi: okujjukiza okukimu kuliko ekkomo ku 1200 tokens ne 4000 ms; mu kiseera eky'okuwummula tewali kintu kyonna ekijjirizibwa era okujjukiza kwokka kwe kuyitibwa

## Okutandika Amangu

Okuteeka (npm, kitambi ekitonotono): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oba okuyitira mu Marketplace -> Add Index -> Context Hub; ebitabo bya local directories ne.tgz archives nga birina ebyesigamye nabyo bikwataganyizibwa.
Okuzzaawo oluvannyuma lw'okuteekawo ensibuko nga tokoma ku kuzimba: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amateeka: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Ebisaanyizo

DeepSeek Harness nga ekwatagana n'ebiwandiiko; Node.js/npm okuteekawo; abavvuunuzi b'omu kitundu beetaaga `cd embed && npm install --ignore-scripts`.

## Ebimu ku byo

- `parameters` / `output.schema` mu ctx.tools.register ateekwa okuba nga JSON Schema standard (array `required: [...]`).
- Ebitabo byonna n'ebiragiro bibeerawo mu lulimi Olukyayina olukifu era ne mu Lungereza wansi w'ebiwandiiko/ ne docs/i18n/.

## License & Credits

Laba LICENSE mu repository; ekiragiddwa ku npm nga dsh-context-hub.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

