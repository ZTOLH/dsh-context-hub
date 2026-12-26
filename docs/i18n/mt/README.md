[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin wieħed li jgħaqqad il-kompazzjoni, il-memorja u l-fehmiet flimkien f'bundlu DSH wieħed: installa darba, JavaScript pur ESM fuq l-host mingħajr ebda pass ta 'bini, u dejta maħżuna f'SQLite lokali.

## Karatteristiċi

- Memorja: fl-aħħar/tmiem, il-mudell attwali jġib memorji strutturati li jgħaddu minn 5 kriterji ta' kwalità qabel ma jitniżżlu f'SQLite
- F'dan il-każ, l-informazzjoni għandha tiġi pprovduta skont il-punt (s) tal-Anness I.
- Il-kwalità tal-irkupru: context_hub_probe ttests rata ta ' l-art ta ' l - aħħar b' mistoqsijiet maħluqa mill-utent; context_hub _ explain jagħti tnaqqis fil-punteġġ għal kull oġġett
- Governanza: sessjoni/proġett/livelli globali, arkivament tat-TLT, ħruġ tal-kapaċità u sostituzzjoni tal-kunflitti
- Kompazzjoni: tuża mill-ġdid il-kompazzjoni tad-DSH nativa; b'kompattatur: hub huwa jindab resum ((() u jaħżen is-sommarji bħala memorji li jistgħu jiġu tfittxija
- Ristawr ta' intervalli mgħottija: ifittex il-log tal-sessjoni sħiħa inkluż raggruppi mgħottija, u jirrestawr it-test oriġinali skont l-intervalli segwenti, is-sommarju jew ir-riversibbli
- In-nuqqas ta' informazzjoni dwar il-kompożizzjoni tal-informazzjoni u l-verifika: is-superfiċje tal-kuntest u t-tokens totali, ir-reviżjoni tal-kompożizzjoni, ir-riżerva tal-produzzjoni, il-watermark, ir-ranġamenti imdawwalin, il-komppazzjoni reċenti, il-kompressjoni tal-memorja, l-indiċi tal-messaġġ, il-kurva tal-ispejjeż, it-tħassir soft, il-katina tal-awditjar u l-esportazzjoni ta' JSON
- Budjett iebes: injezzjoni waħda ta' riġieħ hija limitata għal 1200 token u 4000 ms; fuq timeout xejn ma jinjetta u l-ħin tal-riġieħ biss huwa reġistrat

## Bidu malajr

Installazzjoni (npm, f'bundju ċatt): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Jew permezz ta' Marketplace -> Add Index -> Context Hub; direktoriji lokali u arkivi.tgz b'dipendenza huma wkoll appoġġati.
Ir-rimborn wara li tkun ridattat sors mingħajr ma tinstalla mill-ġdid: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommandamenti: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Rekwiżiti

DeepSeek Harness b'appoġġ għall-bundle; Node.js/npm għall-installazzjoni; Vetturi lokali jeħtieġu `cd embed && npm install --ignore-scripts`.

## Noti

- `parameters` / `output.schema` f'ctx.tools.register għandu jkun JSON Schema standard (array `required: [...]`).
- Id-dokumentazzjoni u l-ispeċifikazzjonijiet kollha huma disponibbli bil-Kinaċi simplifikati u bl-Ingliż taħt id-docs/ u d-docs /i18n/.

## Il-liċenzja u l-krediti

Ara LICENSE fir-repożitorju; ippubblikat fuq npm bħala dsh-context-hub.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

