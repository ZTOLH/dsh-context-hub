[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Faʻamatalaga Hub

O se tasi plugin e aumaia compaction, manatua ma malamalamaaga faatasi i se tasi DSH fusi: faapipii le taimi e tasi, mama ESM JavaScript i luga o le 'au e aunoa ma fausia laasaga, ma faamatalaga teuina i totonu o SQLite lotoifale.

## Vaega

- Manatua: i le liliu / faaiuga, o le faataitaiga i le taimi nei extracts manatua faatulaga e pasia 5 tulaga lelei i luma o le tusia i SQLite
- Manatua: upu autu hybrid + FTS5 trigram scoring ma synonym expansion, scope weighting and time decay, e mafai ona tuufaatasi ma vector similarity; injected into the next step as reference only
- Faʻamatalaga lelei: context_hub_probe tofotofoga pito i luga-k sao fua faatatau ma fesili na faia e le tagata lava ia; context_hub _ explain maua ai togi faʻavasega mo aitema taʻitasi
- Pulega: sauniga/galuega faatino/laasaga o le lalolagi, teuina o faamaumauga TTL, aveeseina o le malosi ma le suia o feteenaiga
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() ma teuina aotelega o ni manatua e mafai ona suʻesuʻeina
- Toefuataiina-vaega gaugauina: saili le ogalaau sauniga atoa e aofia ai vaega gaugau, ma toefuatai mau uluai e seq tele, aotelega po o le unfold mafai ona suia
- Faʻamatalaga ma suʻesuʻega: faʻasologa o le laualuga ma le aofaʻi o faʻailoga, tuʻufaʻatasia o vaega, faʻamaumauga o galuega faatino, vai faʻailogaina, vaʻaia o laina, faʻapipiʻiina talu ai nei, fatuga o manatua, faʻasino igoa o feau, tau o le tau, sologa lelei, filifili suʻetusi ma JSON auina atu i fafo
- Hard paketi: o se tasi faamanatu tui ua capped i 1200 faailoga ma 4000 ms; i luga o le taimi e alu ai i fafo e leai se mea ua tuiina ma na manatua-taimi e alu ese ua logged

## Amata vave

Faʻapipiʻi (npm, manifinifi fusi): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Pe ala i le Maketi -> Faʻaopopo Faasino Upu -> Context Hub; o faʻamaumauga a le lotoifale ma.tgz archives ma faʻalagolagoina e lagolagoina foi.
Toe uta ina ua uma ona faasaʻo puna e aunoa ma le toe faapipii: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Poloaig `/context-hub compact` a `/context-hub status`:, `/context-hub review`, ZTF2Z `/context-hub forget/supersede/audit/log/export`, ZFT3Z.

## Manaoga

DeepSeek Harness ma le lagolago o fusi; Node.js / npm mo le faʻapipiʻiina; vectors i le lotoifale manaʻomia `cd embed && npm install --ignore-scripts`.

## Faʻamatalaga

- `parameters` / `output.schema` i ctx.tools.register tatau ona avea ma tulaga masani JSON Schema (array `required: [...]`).
- O loo maua faamatalaga ma faʻamatalaga atoatoa i le gagana Saina Faigofie ma le Igilisi i lalo o le docs/ ma le docs / i18n/.

## Laisene & Faaunetupe

Vaʻai i le LICENSE i totonu o le fale teu oloa; lomia i luga o le npm e pei o le dsh-context-hub.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

