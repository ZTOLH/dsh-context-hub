[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin amháin a thugann compacht, cuimhne agus léargas le chéile i bundle DSH amháin: suiteáil uair amháin, JavaScript ESM glan ar an óstán gan chéim tógála, agus sonraí a stóráiltear i SQLite áitiúil.

## Features

- Cuimhne: ag an deireadh/ag an deireadh, tarraingíonn an tsamhail reatha cuimhneanna struchtúracha a théann thar 5 critéir cháilíochta sula scríobhann siad go SQLite
- Cuimhnigh: focal-chléibéal hibrid + scóráil trigram FTS5 le leathnú comhfhocail, meáchan raon agus dídealú ama, de rogha leis an gcomhionannas vector; instealladh sa chéim eile mar thagairt amháin
- Cáilíocht aisghabhála: téastóidh contex_hub_probe ráta buachaillí top-k le cuardaigh féinghiniúint; tá scór de réir gach mír ag an contex_Hub_explain
- Rialachas: seisiún/phroicheacht/léigí domhanda, archiúchán TTL, scaoileadh acmhainneachta agus díthréimhseacha choimhlintí
- Compaction: úsáideann compaction DSH náisiúil arís; le compactor: hub wraps sé achoimre() agus stórálann sé achoimreoirí mar chuimhneachair cuardach
- Athchúrsáil ar raon clúdaithe: cuireann sé cuardach ar an loga iomlán seisiúin lena n-áirítear raon clúdaite, agus athchúrsálann sé téacs bunaidh trí raon seq, achoimre nó athchuircheadadh in aghaidh
- Tuiscintí agus iniúchadh: ar an gcomhthéacs uachdar agus comharthaí iomlán, scriosadh comhoibríochta, cúltaca toradh, marc uisce, raon foilte, comhaontaíocht nua, comhdhéanamh cuimhne, tairseach teachtaireachtaí, cóir costas, scriosáil bog, slabhra iniúchóireachta agus onnmhairí JSON
- Bajetich crua: tá teorainn le 1200 comhartha agus 4000 ms ag aon tsoscadh aisghabhála amháin; ar an am-aiste, ní dhéantar aon tsosctha agus níl ach an t-am-aisteadh aisghabhálacha a chlárú

## Tosaíocht Ceart

Install (npm, bundle slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Nó trí Marketplace -> Add Index -> Context Hub; tá tacaíocht ag teagascóirí áitiúla agus.tgz archivos le brathanna freisin.
Ath-tháirgeadh tar éis eisiúint a dhéanamh: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Forálacha: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Requirements

DeepSeek Harness le tacaíocht bundle; Node.js/npm le haghaidh suiteála; gá le veictóirí áitiúla `cd embed && npm install --ignore-scripts`.

## Nótaí

- Ní mór do `parameters` / `output.schema` i ctx.tools.register Scéama JSON caighdeánach a bheith (arrang `required: [...]`).
- Tá doiciméadaíocht agus sonraíochtaí iomlán ar fáil i nGaeilge agus i mBéarla simplí faoi docs/ agus docs/i18n/.

## Ceadúnas & Creidtí

Féach LICENSE sa repository; foilsíodh ar npm mar dsh-context-hub.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

