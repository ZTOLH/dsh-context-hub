[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Abala ọrọ

Àfikún kan tí ó mú ìdìpọ̀, ìrántí àti òye papọ̀ nínú ìdìpọ̀ DSH kan ṣoṣo: fi sori ẹrọ lẹ́ẹ̀kan, ESM JavaScript tí kò lábùlà lórí ilé-ìdásílẹ̀ láì sí ìgbésẹ̀ ìpilẹ̀ṣẹ̀, àti data tí a tọ́jú sínú SQLite àdúgbò.

## Àwọn Àmì

- Ìrántí: ní ìyí/òpin, awoṣe lọwọlọwọ yọ awọn iranti ti a ṣe agbekalẹ ti o kọja awọn iṣedede didara 5 ṣaaju ki o to kọ si SQLite
- Rántí: ọ̀rọ̀-ìmọ̀ tó jẹ́ àdàkàdekè + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Didara igbasilẹ: context_hub_probe ṣe idanwo oṣuwọn hit-k ti o ga julọ pẹlu awọn ibeere ti o ṣẹda ara ẹni; context_hub _ explain n funni ni awọn ipin ipin fun nkan
- Ìdarí: ìtòlẹ́sẹẹsẹ/iṣẹ́-ṣiṣe/ìpele àgbáyé, ìpamọ́ TTL, ìdásílẹ̀ agbára àti fífi ìjà dípò rẹ̀
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Folded-range restoration: ń wá gbogbo ìtòlẹ́sẹẹsẹ pẹ̀lú folded ranges, ó sì ń dá àkọsílẹ̀ àtètèkọ́ṣe padà nípa seq range, summary tàbí reversible unfold
- Awọn iwoye ati iṣayẹwo: oju ipo ati awọn aami lapapọ, pipin akopọ, idaduro abajade, ami omi, awọn sakani ti a tẹ, fifọ laipẹ, akopọ iranti, itọka ifiranṣẹ, iyipo iye owo, paarẹ rọ, pq iṣayẹwo ati gbigbe JSON
- Hard budget: ìfúnpá ìdánilójú kan ṣoṣo jẹ 1200 tokens àti 4000 ms; nígbà tí timeout bá dé, kò sí nǹkankan tí wọ́n fi sínú rẹ̀, ìgbà tí recall-timeout nìkan ni wọ́n máa ń ṣe àkọsílẹ̀

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

Fi sori ẹrọ (npm, ìdìpọ dín): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Tàbí nípasẹ̀ Marketplace -> Add Index -> Context Hub; àwọn ìwé atọ́ka àdúgbò àti.tgz archive pẹlú àwọn ìfọ̀kànsí ni a tún ń ṣe atilẹyin.
Reload lẹhin ti ṣiṣatunkọ orisun laisi fifi sori ẹrọ lẹẹkansi: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Àwọn àṣ `/context-hub compact` ẹ `/context-hub status`:, `/context-hub review`, ZTF2Z `/context-hub forget/supersede/audit/log/export`, ZFT3Z.

## Àwọn Ohun Tí A Nílò

DeepSeek Harness pẹlu atilẹyin iṣakojọpọ; Node.js/npm fun fifi sori ẹrọ; awọn olutọpa agbegbe nilo `cd embed && npm install --ignore-scripts`.

## Àwọn àlàyé

- `parameters` / `output.schema` ni ctx.tools.register gbọdọ jẹ Àkọsílẹ̀ JSON tí ó ṣe deede (àtòjọ `required: [...]`).
- Àkọsílẹ̀ kíkún àti àlàyé pàtó wà ní èdè Chinese Simplified àti English lábẹ́ docs/ and docs/ i18n/.

## Ètò àti Àǹfààní

Wo LICENSE ninu ibi ipamọ; ti a tẹjade lori npm bi dsh-context-hub.

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

