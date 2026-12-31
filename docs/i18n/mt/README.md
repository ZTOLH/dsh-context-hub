[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kuntest Hub

Plugin wieħed li jġib kompattazzjoni, memorja u għarfien flimkien f'pakkett DSH wieħed: installa darba, JavaScript ESM pur fuq il-host mingħajr l-ebda pass tal-bini, u dejta maħżuna f'SQLite lokali.

## Karatteristiċi

- Memorja: fid-dawran/tmiem, il-mudell attwali estratti memorji strutturati li jgħaddu minn 5 kriterji ta' kwalità qabel ma jinkitbu lil SQLite
- Recall: keyword ibrida + punteġġ ta 'trigramma FTS5 b'espansjoni ta' sinonimi, piż tal-ambitu u tħassir tal-ħin, b'mod fakultattiv flimkien ma 'xebh tal-vettur; injettat fil-pass li jmiss bħala referenza biss
- Kwalità tal-irkupru: context_hub_probe jittestja r-rata ta' hit top-k b'mistoqsijiet iġġenerati minnu nnifsu; context_hub_explain jagħti tqassim tal-punteġġi għal kull oġġett
- Governanza: sessjoni/proġett/saffi globali, arkivjar TTL, żgumbrament tal-kapaċità u kunflitt jissostitwixxu
- Kompattazzjoni: tuża mill-ġdid il-kompattazzjoni DSH nattiva; bil-kompattur: hub li jdawwal summarize() u jaħżen sommarji bħala memorji li jistgħu jitfittxu
- Restawr tal-firxa mitwija: ifittex ir-reġistru sħiħ tas-sessjoni inklużi l-firxiet mitwija, u jirrestawra t-test oriġinali skont il-firxa seq, sommarju jew tiżvolġi riversibbli
- Tagħrif u verifika: wiċċ tal-kuntest u tokens totali, tqassim tal-kompożizzjoni, riżerva tal-output, filigrana, firxiet mitwija, kompatt reċenti, kompożizzjoni tal-memorja, indiċi tal-messaġġi, kurva tal-ispiża, tħassir artab, katina tal-verifika u esportazzjoni JSON
- Baġit iebes: injezzjoni waħda ta 'recall hija limitata għal 1200 tokens u 4000 ms; fuq timeout xejn ma jiġi injettat u l-recall-timeout biss jiġi illoggjat

## Bidu malajr

Installa (npm, bundle slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Jew permezz tas-Suq -> Żid Indiċi -> Kuntest Hub; Direttorji lokali u arkivji.tgz b'dipendenzi huma appoġġjati wkoll.
Reload wara l-editjar tas-sors mingħajr installazzjoni mill-ġdid: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kmandi: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Rekwiżiti

DeepSeek Harness b'appoġġ tal-pakkett; Node.js/npm għall-installazzjoni; vettori lokali jeħtieġu `cd embed && npm install --ignore-scripts`.

## Noti

- `parameters` / `output.schema` f'ctx.tools.register għandhom ikunu Skema JSON standard (array `required: [...]`).
- Dokumentazzjoni u speċifikazzjonijiet sħaħ huma disponibbli biċ-Ċiniż Simplifikat u bl-Ingliż taħt docs/ u docs/i18n/.

## Il-liċenzja u l-krediti

Ara LICENCE fir-repożitorju; ippubblikat fuq npm bħala dsh-context-hub.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

