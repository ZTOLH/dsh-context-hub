[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Co-theacsa Hub

Aon plugan a bheir dlùthadh, cuimhne agus lèirsinn còmhla ann an aon phasgan DSH: cuir a-steach aon uair, fìor ESM JavaScript air an aoigh gun cheum togail, agus dàta air a stòradh ann an SQLite ionadail.

## Feartan

- Cuimhne: aig tionndadh / deireadh, bidh am modail gnàthach a’ toirt a-mach cuimhneachain structaraichte a tha a’ dol seachad air slatan-tomhais càileachd 5 mus tèid a sgrìobhadh gu SQLite
- Ath-ghairm: prìomh fhacal tar-chinealach + sgòradh trigram FTS5 le leudachadh co-fhacal, cuideam farsaingeachd agus crìonadh ùine, còmhla gu roghnach le coltas vectar; air a chuir a-steach don ath cheum mar iomradh a-mhàin
- Càileachd ath-ghairm: context_hub_probe a’ dèanamh deuchainn air ìre bualaidh top-k le ceistean fèin-ghinte; tha context_hub_explain a’ toirt seachad briseadh sìos sgòr gach nì
- Riaghladh: seisean / pròiseact / ìrean cruinne, tasglann TTL, fuadach comas agus còmhstri air a chuir na àite
- Compaction: ath-chleachdadh dlùthadh DSH dùthchasach; le compactor: hub bidh e a’ cuairteachadh geàrr-chunntas () agus a’ stòradh geàrr-chunntasan mar chuimhneachain a ghabhas sgrùdadh
- Ath-nuadhachadh raon fillte: a’ sgrùdadh log an t-seisein slàn a’ toirt a-steach raointean fillte, agus ag ath-nuadhachadh an teacsa tùsail a rèir raon seq, geàrr-chunntas no tionndadh air ais
- Lèirsinnean agus sgrùdadh: uachdar co-theacsa agus comharran iomlan, briseadh sgrìobhaidh, tèarmann toraidh, comharra-uisge, raointean fillte, teannachadh o chionn ghoirid, sgrìobhadh cuimhne, clàr teachdaireachd, lùb cosgais, cuir às bog, slabhraidh sgrùdaidh agus às-mhalairt JSON
- Buidseat cruaidh: tha aon in-stealladh ath-ghairm air a chuartachadh aig 1200 comharran agus 4000 ms; nuair a thig e a-mach chan eil dad air a chuir a-steach agus chan eil ach ùine ath-ghairm air a chlàradh

## Tòisich luath

Stàlaich (npm, pasgan caol): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
No tro Marketplace -> Cuir Clàr-innse -> Co-theacsa Hub; Thathas cuideachd a’ toirt taic do chlàran ionadail agus tasglannan.tgz le eisimeileachd.
Ath-luchdaich às deidh an stòr deasachaidh gun ath-shuidheachadh: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Òrdughan: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Riatanasan

Inneal DeepSeek le taic bundle; Node.js/npm airson an stàladh; feumaidh vectaran ionadail `cd embed && npm install --ignore-scripts`.

## Notaichean

- Feumaidh `parameters` / `output.schema` ann an ctx.tools.register a bhith àbhaisteach JSON Schema (sreath `required: [...]`).
- Tha làn sgrìobhainnean agus mion-chomharrachadh rim faighinn ann an Sìonais Shimplichte agus Beurla fo docs / agus docs / i18n/.

## Cead & Crìdean

Faic LICENSE anns an ionad-tasgaidh; air fhoillseachadh air npm mar dsh-context-hub.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

