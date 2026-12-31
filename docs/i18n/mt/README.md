[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Kontest Hub

Plugin wieħed li jġib il-kompakkjar, il-memorja u l-għarfien flimkien f'bundel DSH wieħed: tinstalla darba, ESM JavaScript pur fuq l-ospitant mingħajr stadju ta 'bini, u dejta maħżuna fl-SQLite lokali.

## Karatteristiċi

- Memorja: fil-bidu/tmiem, il-mudell kurrenti jġib memorji strutturati li jgħaddu minn 5 kriterji ta' kwalità qabel ma jiġu miktuba f'SQLite
- Tiftakar: kelma prinċipali ibrida + FTS5 trigrammar punteġġjar b'espansjoni sinonima, peżar tal-iskop u tnaqqis fil-ħin, possibbilment ikkombinat ma 'similarità vettorjali; injettat fl-istadju li jmiss bħala referenza biss
- Il-kwalità tat-tfittxija: it-testijiet tal-context_hub_probe tar-rata ta ' suċċess top-k b'mistoqsijiet iġġenerati minnhom infushom; il-contex_hub_explain jagħti tqassim tal-punteġġi għal kull oġġett
- Governanza: livelli ta' sessjoni/proġett/globali, arkivjar tat-TLT, ħruġ tal-kapaċità u sostituzzjoni ta' kunflitti
- Kompakkjar: jerġa' juża l-kompakkjar DSH nattiv; b'kompattur: hub huwa jiġbor fil-qosor u jaħżen sommarji bħala memorji li jistgħu jiġu mfittxija
- Ir-restawr tal-firxa mitwija: ifittex il-ġurnal tas-sessjoni sħiħ inkluż firxiet mitwija, u jirrestawra t-test oriġinali b'firxa ta ' sekwenza, sommarju jew tinfetaħ riversibbli
- Id-dejta u l-awditjar: il-wiċċ tal-kuntest u t-tokens totali, it-tqassim tal-kompożizzjoni, ir-riżerva tal-output, il-watermark, il-firxiet mitwijin, il-kompakkjar reċenti, il-komponent tal-memorja, l-indiċi tal-messaġġ, il-kurva tal-ispiża, it-tħassir b'mod soft, il-katina ta' awditjar u l-esportazzjoni JSON
- Baġit iebes: injezzjoni waħda ta' rikonċiljazzjoni hija limitata għal 1200 token u 4000 ms; fuq il-ħin ta' waqfien xejn ma jiġi injettat u l-ħin tal-waqfien biss huwa rreġistrat

## Bidu malajr

Installazzjoni (npm, pakkett irqiq): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Jew permezz ta' Marketplace -> Żid l-Indiċi -> Context Hub; id-direttorji lokali u l-arkivji.tgz b'dipendenzi huma wkoll appoġġjati.
Ħaddem mill-ġdid wara li timmodifika s-sors mingħajr ma tinstalla mill-ġdid: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kumandi: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Rekwiżiti

DeepSeek Harness b'appoġġ għall-pakketti; Node.js/npm għall-installazzjoni; il-vetturi lokali jeħtieġu `cd embed && npm install --ignore-scripts`.

## Noti

- `parameters` / `output.schema` f' ctx.tools.register għandu jkun standard JSON Schema (array `required: [...]`).
- Id- dokumentazzjoni u l- speċifikazzjonijiet sħaħ huma disponibbli fiċ- Ċiniż Simplifikat u bl- Ingliż taħt docs/ u docs/ i18n/.

## Il-liċenzja u l-krediti

Ara LICENSE fir-repożitorju; ippubblikat fuq npm bħala dsh-context-hub.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

