[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Te kōwae

He taputapu e whakakotahi ana i te whakaata, te mahara me nga tirohanga ki roto i tetahi kohinga DSH kotahi: whakauru kotahi, he ESM JavaScript noa i runga i te kaiwhakarato kaore he taahiraa hanga, me nga raraunga e rongoa ana i te SQLite rohe.

## Ngā āhuatanga

- Memory: i te huringa / mutunga, ka tango te tauira o nāianei i nga mahara hanganga e haere ana ki nga paerewa kounga 5 i mua i te tuhi ki SQLite
- Kia mahara: kupu matua hybrid + FTS5 tohu trigram ki te whakawhānui rite, taimaha whānuitanga me te wā whakaheke, kōwhiringa i roto i te hono ki vector ōrite; werohia ki te kaupae e whai ake nei hei tohutoro anake
- Ko te kounga o te tango: ka whakamatauria e context_hub_probe te tere whiu-k nui me nga uiui i hangaia e te tangata ake; ko te context_hub _ explain e whakaatu ana i nga whakawehenga o nga tohu mo ia waahanga
- Te whakahaere: ngā taumata hui/ kaupapa/ ao, te tuhi TTL, te whakakorenga o te kaha me te whakarereke i nga pakanga
- Compaction: whakamahi anō i te kōpaki DSH taketake; ki te kōpeke: hub e tāpiri ana ia whakarāpopototanga() me te rokiroki i ngā whakarapopototanga hei mahara rapu
- Whakaora-a-rohe: rapu i te rārangi o ngā hui katoa tae atu ki nga rohe pakaru, me te whakahoki mai i te kuputuhi taketake e te raupapa whai ake, whakarāpopototanga ranei whakakī
- Whakaaturanga me te aroturuki: te mata o te horopaki me nga tohu katoa, te whakawehe i te hanganga, te putunga putanga, te waipuke wai, nga waahanga kua pakaru, te kohinga hou, te hanganga mahara, te tohu karere, te ara utu, te whakakore ngawari, te mekameka aroturuki me te kaweake JSON
- Te tahua pakeke: he tapanga mo te werohanga o te rapunga kotahi ki te 1200 tokens me 4000 ms; i runga i te wa mutunga kaore he mea e werohia ana, ka tuhia anake te wa whakahohe

## Te Tīmata Tere

Tāuta (npm, pakete iti): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
I te pae hokohoko -> Tāpiri Tautuhinga -> Pūnaha Taupānga; e tautokohia ana hoki nga aratohu rohe me nga tuhinga.tgz me nga whakawhirinaki.
Whakauruhia anō i muri i te whakatika puna kahore tāuta anō: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ko nga whakahau: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Ngā whakaritenga

DeepSeek Harness me te tautoko i te kohinga; Node.js/npm mo te tāutanga; e hiahiatia ana nga vector rohe `cd embed && npm install --ignore-scripts`.

## Ngā mōhiohio

- `parameters` / `output.schema` i roto i ctx.tools.register me te tūemi JSON paerewa (array `required: [...]`).
- E wātea ana te tuhinga katoa me ngā whakaritenga i roto i te reo Hainamana Whakapaipai me te reo Ingarihi i raro i te tuhinga / me te tuhinga/i18n/.

## Raihana & Ngā Kaupapa

Tirohia te LICENSE i roto i te pūranga; whakaputaina i runga i npm rite dsh-context-hub.

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

