[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Aon plugan a tha a 'toirt dlùthadh, cuimhne agus lèirsinn còmhla ann an aon bhuidseat DSH: stàlaich aon uair, JavaScript ESM fìor-ghlan air an aoigh gun cheum togail, agus dàta air a stòradh ann an SQLite ionadail.

## Feartan

- Cuimhne: aig tionndadh / deireadh, bidh am modail gnàthach a 'toirt a-mach cuimhneachan structaraichte a bhios a' dol seachad air 5 slatan-tomhais càileachd mus tèid an sgrìobhadh gu SQLite
- Cuimhnich: prìomh fhacal hibridean + sgòradh trigram FTS5 le leudachadh co-ionann, cuideam farsaingeachd agus crìonadh ùine, air a mheasgachadh gu roghainneil le coltas vectar; air a thoirt a-steach don ath cheum mar iomradh a-mhàin
- Càileachd fhaighinn air ais: tha deuchainnean context_hub_probe a 'toirt seachad ìre buailteachd top-k le ceistean fèin-ghineadh; tha context_Hub_explain a' toirt seachad sgaradh sgòr gach nì
- Riaghladh: ìre seisean/proiseact/global, clàraidh TTL, dì-chuir comas agus àite co-fharpais
- Compaction: ath-chleachdadh dùthchasach DSH compaction; le compactor: hub e wraps geàrr-chunntas (() agus stòran geàrr-chunntais mar searchable cuimhneachan
- Ath-bheothachadh raon fillte: a 'lorg log seisean iomlan a' toirt a-steach raointean fillte, agus a 'toirt air ais teacsa tùsail le raon seq, geàrr-chunntas no sgaoileadh ath-sheachanta
- Fiosrachadh agus sgrùdadh: uachdar co-theacsa agus comharran iomlan, sgaoileadh co-dhèantais, stòras toraidh, comharra uisge, raointean fillte, dlùthadh o chionn ghoirid, co-dhùnadh cuimhne, clàr teachdaireachd, lùb cosgais, sguabadh às bog, slabhraidh sgrùdaidh agus às-mhalairt JSON
- Buidseat cruaidh: tha aon stealladh ath-ghairm air a chuingealachadh aig 1200 comharra agus 4000 ms; aig àm-saoraidh chan eil dad air a stealladh agus chan eil ach cuimhneachadh ùine-saoraichte air a chlàradh

## Tòisich luath

Cuir a-steach (npm, cnap caol): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
No tro Marketplace -> Add Index -> Context Hub; tha clàran ionadail agus.tgz clàran-tasgaidh le cleachdaidhean cuideachd a 'faighinn taic.
Ath-luchdachadh às dèidh a bhith a 'deasachadh stòr gun ath-stàladh: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Àithnean: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Riatanasan

DeepSeek Harness le taic bundle; Node.js/npm airson stàladh; tha feum air vectaran ionadail `cd embed && npm install --ignore-scripts`.

## Notaichean

- Feumaidh `parameters` / `output.schema` ann an ctx.tools.register a bhith na sgeama JSON àbhaisteach (array `required: [...]`).
- Tha làn sgrìobhainnean agus sònrachaidhean ri fhaighinn ann an Sìnis sìmplidh agus Beurla fo docs/ and docs/ i18n/.

## Cead & Crìdean

Faic LICENSE anns an tasglann; foillsichte air npm mar dsh-context-hub.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

