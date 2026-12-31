[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Pūnaha Kōrero

Kotahi te mono e kawe ana i te whakahiato, te mahara me nga tirohanga ki roto i te kohinga kotahi DSH: whakauru kotahi, pure ESM JavaScript i runga i te kaihautū kaore he waahanga hanga, me nga raraunga kua penapenahia ki SQLite a rohe.

## Ngā āhuatanga

- Mahara: i te tahuri / mutunga, tangohia tauira o nāianei mahara hanganga e haere 5 paearu kounga i mua i te tuhituhia ki SQLite
- Whakahoki: kupu matua hybrid + FTS5 tohu trigram ki te whakawhānui i te whakaraerae, te taumaha o te rohe me te wa e takahi ana, ka taea te hono atu ki te rite o te vector; kua whakauruhia ki te taahiraa e whai ake nei hei tohutoro anake
- Kounga tiki: context_hub_probe whakamātautau top-k auau hit ki uiui whaiaro-whakaputaina; context_hub _ explain homai per-tuhi kaute momotuhi
- Te whakahaere: te hui/kaupapa/te taumata o te ao, te TTL pūranga, te whakakorenga kaha me te pakanga
- Whakakotahitanga: reuses taketake DSH whakakotahitanga; ki te compactor: hub reira takai whakarāpopoto (() me toa whakarāpopototanga rite mahara rapu
- Whakahokia-whakapaia te wā: rapu i te rārangi o te wā katoa tae atu ki ngā whānuitanga takai, me te whakahoki kuputuhi taketake e te whānuitanga seq, whakarāpopototanga ranei unfold taea te tahuri
- He tirohanga me te arotake: mata horopaki me nga tohu katoa, te wehenga o te hanganga, te rahui putanga, te waitohu wai, nga awhe pakaru, te whakapiri tata nei, te hanga mahara, te taurangi karere, te piko utu, te whakakore ngawari, te mekameka arotake me te kawe JSON
- Hard pūtea: he kotahi whakaurunga fakamanatu te capped i 1200 tohu me 4000 ms; i runga i te wa mutu kahore e werohia, a anake fakamanatu-wa poto kua takiuru

## Te Tīmata Tere

Tāuta (npm, kohinga paku): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ranei mā Marketplace -> Tāpiri Index -> Context Hub; tautoko hoki ngā whaiaronga rohe me.tgz pūranga ki whakawhirinaki.
Reload i muri i te whakatika pūtake kahore tāuta anō: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ko nga wh `/context-hub compact` ak `/context-hub status` ahau: `/context-hub review`,, ZTF2 `/context-hub forget/supersede/audit/log/export` Z, ZFT3Z.

## Ngā whakaritenga

DeepSeek Harness me te tautoko kohinga; Node.js / npm mo te whakauru; Ko nga kaikawe a-rohe e hiahia ana ki te `cd embed && npm install --ignore-scripts`.

## Ngā mōhiohio

- `parameters` / `output.schema` i roto i ctx.tools.register me waiho hei Mahere JSON Paerewa (mata `required: [...]`).
- Kei te wātea ngā tuhinga me ngā whakaritenga katoa i roto i te reo Hainamana māmā me te reo Ingarihi i raro i te docs/ me te docs / i18n/.

## Raihana & Ngā Kaupapa

Tirohia te LICENSE i roto i te putunga; whakaputaina i runga i npm rite dsh-context-hub.

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

