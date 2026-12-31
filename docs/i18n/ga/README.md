[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Mol Comhthéacs

Breiseán amháin a thugann dhlúthú, cuimhne agus léargais le chéile i mbeart amháin DSH: suiteáil uair amháin, JavaScript íon ESM ar an ósta gan aon chéim tógála, agus sonraí atá stóráilte i SQLite áitiúil.

## Features

- Cuimhne: ag casadh/deireadh, baintear cuimhní struchtúrtha sa tsamhail reatha a shásaíonn 5 chritéar cáilíochta sula scríobhtar chuig SQLite iad
- Athghairm: eochairfhocal hibrideach + scóráil trigram FTS5 le leathnú comhchiallach, ualú raon feidhme agus meath ama, comhcheangailte go roghnach le cosúlacht veicteora; instealladh isteach sa chéad chéim eile mar thagairt amháin
- Cáilíocht aisghabhála: déanann context_hub_probe tástáil ar an ráta buaite barr-k le fiosruithe féinghinte; tugann context_hub_explain miondealuithe scóir in aghaidh an mhíre
- Rialachas: seisiúin/tionscadal/sraitheanna domhanda, cartlannú TTL, díshealbhú acmhainne agus coinbhleacht in ionad
- Comhdhlúthú: athúsáidtear balcadh DSH dúchasach; with compactor: mol fillteann sé achoimre() agus stórálann sé achoimrí mar chuimhní inchuardaithe
- Athchóiriú raon fillte: cuardaigh loga an tseisiúin iomláin lena n-áirítear raonta fillte, agus aischuireann sé buntéacs de réir raon seq, achoimre nó dífhillte inchúlaithe
- Léargais agus iniúchadh: dromchla comhthéacs agus comharthaí iomlána, miondealú ar chomhdhéanamh, cúlchiste aschuir, comhartha uisce, raonta fillte, dhlúthú le déanaí, comhdhéanamh cuimhne, innéacs teachtaireachta, cuar costais, scriosadh bog, slabhra iniúchta agus onnmhairiú JSON
- Buiséad crua: cuirtear teorainn le 1200 comhartha agus 4000 ms in instealladh athghairme amháin; le linn am istigh ní chuirtear aon rud isteach agus ní dhéantar ach teorainn ama athghairme a logáil

## Tosaíocht Ceart

Suiteáil (npm, bundle caol): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Nó trí Marketplace -> Cuir Innéacs -> Mol Comhthéacs; tacaítear freisin le heolairí áitiúla agus le cartlanna.tgz le spleáchais.
Athlódáil tar éis foinse eagarthóireachta gan athshuiteáil: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Orduithe: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Requirements

Úim DeepSeek le tacaíocht bundle; Node.js/npm le suiteáil; teastaíonn `cd embed && npm install --ignore-scripts` ó veicteoirí áitiúla.

## Nótaí

- Ní mór `parameters` / `output.schema` i ctx.tools.register Scéimre JSON caighdeánach (eagar `required: [...]`).
- Tá doiciméadú iomlán agus sonraíochtaí ar fáil i Sínis Shimplithe agus i mBéarla faoi docs/ agus docs/i18n/.

## Ceadúnas & Creidtí

Féach CEADÚNAS sa stór; foilsithe ar npm mar dsh-context-hub.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

