[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Faʻamatalaga Hub

O se tasi plugin e aumaia compaction, manatua ma malamalamaaga faatasi i se tasi DSH fusi: faapipii le taimi e tasi, mama ESM JavaScript i luga o le 'au e aunoa ma le fausia laasaga, ma faamatalaga teuina i SQLite lotoifale.

## Vaega

- Manatua: i le liliu / faaiuga, o le faataitaiga i le taimi nei extracts manatua faatulagaina e pasia 5 tulaga lelei tapulaa ao lei tusia i SQLite
- Manatua: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Tulaga lelei o le toe maua mai: context_hub_probe tofotofoga pito i luga-k sao fua faatatau ma fesili lava faatupulaia; context_hub _ explain tuuina atu taitasi-items togi breakdowns
- Pulega: sauniga/galuega faatino/tulaga i le lalolagi atoa, teuina o faamaumauga TTL, aveeseina o le malosi ma le suia o feteenaiga
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Toefuataiina-vaega gaugauina: suesue i le ogalaau sauniga atoa e aofia ai vaega gaugau, ma toefuatai mau uluai e seq tele, aotelega po o unfold reversible
- Faʻamatalaga ma suʻesuʻega: faʻasologa o luga ma aofaʻiga o faʻailoga, tuʻufaʻatasia o le tuufaatasiga, faʻamaumauga o galuega faatino, vai faʻailogaina, vaevaeina vaega, talu ai nei compaction, manatua fatuga, feau faʻasino igoa, tau piʻoga, agamalu aveese, suʻetusi filifili ma JSON auina atu i fafo
- Hard paketi: o se tasi faamanatu tui ua capped i 1200 faailoga ma 4000 ms; i luga o le taimi e leai se mea o loo tui ma na manatua-taimi e logged

## Amata vave

Faʻapipiʻi (npm, manifinifi fusi): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Po o le ala i Maketi -> Faaopoopo Faasino Upu -> Context Hub; ua lagolagoina foi tusitaiala i le lotoifale ma.tgz archives faatasi ai ma faalagolago.
Toe utaina ina ua uma ona faasaʻo puna e aunoa ma le toe faapipii: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Faʻatonuga: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Manaoga

DeepSeek Harness faʻatasi ai ma le lagolago o fusi; Node.js / npm mo le faʻapipiʻiina; vectors i le lotoifale manaʻomia `cd embed && npm install --ignore-scripts`.

## Faʻamatalaga

- `parameters` / `output.schema` i ctx.tools.register tatau ona avea ma tulaga masani JSON Schema (array `required: [...]`).
- O loo maua le faamatalaga atoa ma auiliiliga i le gagana Saina Faigofie ma le Igilisi i lalo o le docs/ ma le docs / i18n/.

## Laisene & Faaunetupe

Vaʻai i le LICENSE i totonu o le fale teu oloa; lomia i luga o le npm e pei o le dsh-context-hub.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

