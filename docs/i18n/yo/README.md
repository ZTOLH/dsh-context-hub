[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Ohun elo afikun kan ti o mu iṣipopada, iranti ati awọn oye pọ ni apoti DSH kan: fi sori ẹrọ lẹẹkan, JavaScript ESM mimọ lori olupin laisi igbesẹ kọ, ati data ti a fipamọ ni SQLite agbegbe.

## Àwọn Àmì

- Ìrántí: ní ìyípadà/ìparí, àwòṣe tó wà nísinsìnyí máa ń mú àwọn ìrántí tí a ṣètò jáde tí wọ́n bá ti kọja ìlànà 5 kí wọ́n tó kọ ọ́ sí SQLite
- Ranti: ọrọ-ọrọ ti o ni ẹtan + FTS5 trigrams scoreing pẹlu awọn ohun elo ti o ni ibamu, iwọn lilo ti aaye ati akoko decay, ti a ṣepọ pẹlu fifọ ti npo; fi sinu igbesẹ ti o tẹle bi itọkasi nikan
- Ànító ìmúṣẹ: context_hub_probe ń ṣe àyẹ̀wò iye àwọn ìbéèrè tó máa ń wáyé látorí òpópónà pẹ̀lú àwọn ìbéèrè tí wọ́n bá ti dá sílẹ̀; context_hub _ explain ń fúnni ní ìsọfúnni nípa àmì ìdánilójú fún ohun kan
- Ìṣàkóso: ìjíròrò/ìpínlẹ̀/àwọn ipele kárí ayé, fífi àwọn ìwé tó ń sọni di aláǹkàwé sínú ìwé, ṣíṣàì mú àwọn ohun tí wọ́n lè ṣe àti dídi ìjà kúrò
- Compaction: lo paapa paapa DSH ti ara ẹni; pẹlu compactor: hub o bo apejuwe() ati tọju awọn akopọ bi awọn iranti wiwa
- Ìmúpadàbòbò àlàfo tí a fi àsè: ó ń wá àkọsílẹ̀ ìjíròrò lápapọ̀ títí kan àwọn àlàfo tó ti wà ní àsè, ó sì ń mú kókó òǹtẹ̀wé tó wà ní ìpilẹ̀ṣẹ́ padà sípò nípa ìlà, àkójọ tàbí ìyípadà tó ṣeé ṣe fún ṣíṣí payá
- Ìjìnlẹ̀ àti àyẹ̀wò: ojú-ìpín ìjìnlẹ́ àti gbogbo àwọn àmì ìṣẹ̀lẹ̀, ìsọfúnni nípa ìsọ̀kan, ìpamọ́ ìmúṣẹ, àmì omi, ìlà tó ti di èyí tí a fi kún, ìfipápọ̀ tuntun, ìsò̀kan ìrántí, ìsọ̀rí ìsọfún, egbò iye owó, ìfọ̀rora-ẹni-lóore, ẹ̀ka àyẹ̀wé àti jíǹkí JSON
- Owó tí kò tó nǹkan: a máa ń fi àyè kan fún ìmúṣẹ ìmúṣẹ ìṣẹ̀lẹ̀ sí 1200 tokens àti 4000 ms; nígbà tí àkókò bá ti kọjá, kò ní sí ohun tí a máa fi sínú rẹ̀, ìgbà tí ó ti kọjá nìkan ni a óò máa fi àkọsílẹ̀ rẹ̀.

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

Fi sori ẹrọ (npm, ẹ̀rọ ti o fẹẹrẹfẹ): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Tàbí nípasẹ̀ Ọjà -> Fi Àlàfo Ṣafikun -> Àkànṣe Ìtumọ̀; àwọn àkájọ ìsọfúnni tó wà ládùúgbò àti àwọn àbáwọ́sí.tgz tí ó ní àwọn ohun tí wọ́n fi ń ṣe nǹkan tún ti ń rí ìtìlẹyìn.
Ṣàtúnṣe lẹ́yìn wíwàdà: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Àwọn àṣẹ: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Àwọn Ohun Tí A Nílò

DeepSeek Harness pẹlu atilẹyin bundle; Node.js/npm fun fifi sori ẹrọ; awọn vectors agbegbe nilo `cd embed && npm install --ignore-scripts`.

## Àwọn àlàyé

- `parameters` / `output.schema` ninu ctx.tools.register gbọdọ jẹ Eto JSON ti a ṣe deede (awọn ọna asopọ `required: [...]`).
- Àwọn ìwé tó kún fún ẹ̀rí àti àwọn àlàyé ìpilẹ̀ṣẹ́ wà ní èdè Ṣíńtánì àti èdè Gẹ̀ẹ́sì tí a túmọ̀ sí, lábẹ́ àkọlé náà docs/ àti docs/i18n/.

## Ètò àti Àǹfààní

Wo LICENSE nínú ilé ìpamọ́; a tẹ̀ é jáde ní npm bí dsh-context-hub.

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

