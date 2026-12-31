[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plug-in amháin a thugann dlúthdhlúth, cuimhne agus léargas le chéile i mbundle DSH amháin: suiteáil uair amháin, JavaScript ESM glan ar an óstach gan céim tógála, agus sonraí stóráilte in SQLite áitiúil.

## Features

- Cuimhne: ag casadh/deireadh, cuireann an tsamhail reatha cuimhneacha struchtúrtha a théann thar 5 chritéar cáilíochta amach sula scríobhtar iad chuig SQLite
- Cuimhnigh: eochairfhocal hibrideach + scóráil triagraim FTS5 le leathnú comhchiontach, meáchan raon feidhme agus díghrádú ama, in éagmais chomhcheangailte le cosúlacht veicteora; iontráilte sa chéad chéim eile mar thagairt amháin
- Cáilíocht aisghabhála: tástálacha contex_hub_probe ráta barr-k bua le ceisteanna féinghineáilte; tugann context_hub_explain miondealú scór in aghaidh an earra
- Rialachas: leibhéil seisiúin/tionscadail/global, cartlannú TTL, dífhostaíocht acmhainne agus athsholáthar coinbhleachta
- Compachtáil: athúsáidtear compachtáil dhúchasach DSH; le cumpachtóir: cuibhríonn sé léarscáil a achoimre agus stórálann sé achoimrí mar chuimhní cinn in-athnuaite
- Athchóiriú raon fillte: cuardaíonn sé an log seisiúin iomlán lena n-áirítear réimsí fillte, agus athchóiríonn sé téacs bunaidh de réir raon seq, achoimre nó unfold indéanta
- Léarscáileanna agus iniúchadh: tairseach comhthéacs agus tocáin iomlána, miondealú comhdhéanta, cúlchiste aschuir, fionnuar uisce, raonta fillte, comhdhlúthú le déanaí, comhdhéanamh cuimhne, innéacsa teachtaireachta, géarchéim chostais, scriosadh bog, slabhra iniúchta agus easpórtáil JSON
- Buiséad daingean: tá tochailt aisghabhála amháin teoranta ag 1200 ticéad agus 4000 ms; ar am amach ní instealladh aon rud agus ní dhéantar logáil ach ar an am amach

## Tosaíocht Ceart

Cuir isteach (npm, pacáiste caol): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Nó trí Marketplace -> Add Index -> Context Hub; tugtar tacaíocht do thaifid áitiúla agus.tgz a bhfuil spleáchas orthu freisin.
Ath-uaslódáil tar éis foinse a chur in eagar gan atógáil: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ceannairí: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Requirements

DeepSeek Harness le tacaíocht pacáiste; Node.js/npm chun a shuiteáil; teastaíonn `cd embed && npm install --ignore-scripts` ó veictóirí áitiúla.

## Nótaí

- Ní mór do `parameters` / `output.schema` i ctx.tools.register a bheith ina Scéim JSON caighdeánach (array `required: [...]`).
- Tá an doiciméadú agus na sonraíochtaí iomlána ar fáil i nGaeilge agus i mBéarla faoi docs/ and docs/ i18n/.

## Ceadúnas & Creidtí

Féach LICENSE sa stór; foilsithe ar npm mar dsh-context-hub.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

