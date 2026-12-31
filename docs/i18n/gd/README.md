[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Tha aon plugan a tha a 'toirt còmhla còmpachadh, cuimhne agus inntinneachdan ann an buntail DSH aon: stàlaich aon uair, JavaScript ESM fìor air an aoigheachd gun cheum togail, agus dàta a stòradh ann am SQLite ionadail.

## Feartan

- Cuimhne: aig an tionndadh / deireadh, bidh am modail làithreach a 'toirt a-mach cuimhneachan structaraichte a tha a' dol seachad air 5 critèaran càileachd mus tèid an sgrìobhadh gu SQLite
- Cuimhnich: facal-faire hybrid + sgòr trigram FTS5 le leudachadh synonym, cuideam raon agus crìonadh ùine, co-chompanaidh le coltach ri vector; air a shàrrachadh san ath cheum mar thaisbeanadh a-mhàin
- Càileachd faighinn a-mach: deuchainn context_hub_probe ìre buail as àirde le ceistean fèin-ghnàthaichte; contex_hub_explain bheir e sgòr-sgaoileadh gach rud
- Riaghladh: seisean/pròiseact/ìre cruinneil, archivadh TTL, sgrios comas agus àiteachadh co-fhad
- Compaction: a 'cleachdadh ath-chòmpachadh DSH dùthchasach; le compactor: hub bidh e a' cur gu h-iomlan
- Ath-nuadhachadh raon dùinte: bidh e a 'lorg an logair seiseachaidh iomlan a' toirt a-steach raon dùinte, agus a' ath-nuadhachaidh teacsa tùsail le raon sequence, geàrr-chunntas no ath-nuadachadh iompaideach
- Fiosrachadh agus sgrùdadh: uachdar co-theacsa agus comharran iomlan, sgaoileadh cumadh, tasgadh toradh, marc uisge, raon dùbhlanach, compachadh o chionn ghoirid, cumadh cuimhne, inbhe teachdaireachd, curba cosgais, cuir às goireasach, slabhraidh sgrùdaidh agus às-mhalairt JSON
- Buidseat cruaidh: tha strì aon bhrosnachadh ath-chall air a chuir gu 1200 token agus 4000 ms; air timeout chan eil dad air a chur ann agus chan eil ach call-timeout air a chlàradh

## Tòisich luath

Install (npm, buntair tana): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
No tro March-bog -> Cuir Index -> Context Hub; tha taic cuideachd aig stiùirichean ionadail agus.tgz archivos le urraidhean.
Ath-nuadhachadh às deidh dreuchd stòr gun ath-stàladh: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comhannan: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Riatanasan

DeepSeek Harness le taic bunle; Node.js/npm airson stàladh; feuchdan ionadail `cd embed && npm install --ignore-scripts`.

## Notaichean

- Feumaidh `parameters` / `output.schema` ann an ctx.tools.register a bhith na Shèama JSON àbhaisteach (arrang `required: [...]`).
- Tha sgrìobhainnean agus sònrachaidhean iomlan rim faighinn ann an Sìneach sìmplidh is Beurla fo docs/ agus docs/i18n/.

## Cead & Crìdean

Faic LICENSE anns an stòr; fhoillseachadh air npm mar dsh-context-hub.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

