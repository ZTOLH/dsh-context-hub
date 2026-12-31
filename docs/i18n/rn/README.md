[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-imirongo-ihuriro — Ihuriro ry'imirongo

Hariho plugin imwe ituma ivy'uguhuriza hamwe, kwibuka n'ubumenyi bihinduka DSH: kwinjiza rimwe gusa, JavaScript ya ESM yonyene ku mugenzo ata ntambwe yo kwubaka, n'amakuru abitswe muri SQLite y'aho.

## Ibimenyetso

- Kwibuka: mu guhinduranya/iherezo, imiterere y'ubu irakuramwo ivyibutsa vyatunganijwe birenga ibipimo 5 vy'ubwiza imbere yuko bandikwa muri SQLite
- Kwibuka: ijambo ry'ingenzi ryiyongeye + FTS5 trigram scoring hamwe n'ubwaguke bw'amazina y'uruharo, guharura ibibanza vy'ibikorwa no kugabanya umwanya, bishobora guhuzwa n'ukugereranya ibintu; bijanwa mu ntambwe ikurikira nk'ivyerekeye gusa
- Ubwiza bwo gusubiramwo: context_hub_probe igerageza top-k hit rate hamwe n'ibibazo vyakozwe ubwavyo; context_hub _ explain itanga amanota ku kintu
- Ubutegetsi: ikiringo/umugambi/ibice vy'isi yose, ububiko bwa TTL, ugukuraho ubushobozi no gusubiriza impari
- Gucanishamwo: gusubiramwo DSH kavukire; hamwe na compactor: hub irafunga mu ncamake (() kandi ibika mu ncamakuri nk'ivyibutsa bishobora gushakishwa
- Gusubizaho ibibanza vy'amajambo: irondera mu vyo wandika vyose harimwo n'ibibanza vy'amagambo, maze igasubizaho ivyanditse mu ntango bivanye n'ibice vy'amagamo, ivyo uharura canke aho washize
- Ivy'ingenzi n'ibiharuro: ibiharuro vy'ibisata n'ibisomwa vyose, gutandukanya ibintu, ibikoresho vyo mu mvo, watermark, ibibanza bihererekanye, guheruka gukoreshwa, ibiharuro vyo mu bwenge, urutonde rw'ubutumwa, igiharuro c'igiciro, gusesa mu buryo bworoshe, urukurikirane rw'ibiharurwa hamwe no kwinjiza JSON
- Igitigiri c'amafaranga akoreshwa: igihe cose umuntu ashobora kwibuka ikintu, ata kintu na kimwe gica kija mu bubiko kandi ico gihe ni co gusa kiba kiri ku rutonde rw'ibihe

## Gutangura ningoga

Kwubaka (npm, igitereko gito): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Canke ukoresheje Marketplace -> Add Index -> Context Hub; directories z'aho iwanyu hamwe n'ama archive.tgz afise ivyisunga na vyo nyene birashigikiwe.
Subira kwinjiza inyuma yo guhindura isoko udasubiriye kuyishiramwo: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amatege `/context-hub compact` k `/context-hub status` o:, `/context-hub review`, ZTF2 `/context-hub forget/supersede/audit/log/export` Z, ZT3Z.

## Ibisabwa

DeepSeek Harness ifise ubufasha bw'ibikoresho; Node.js/npm yo kwinjiza; ibidandazwa vyo mu karere bisaba `cd embed && npm install --ignore-scripts`.

## Amanota

- `parameters` / `output.schema` muri ctx.tools.register itegerezwa kuba ari JSON Schema isanzwe (urutonde `required: [...]`).
- Inyandiko zose hamwe n'amabwirizwa agenga ikoreshwa ry'umuti uraboneka mu gishinwa coroshe no mu congereza ku mpapuro zo mu rurimi rw'icongereza (docs/ na docs/ i18n/).

## Urutonde rw'ibitabu vy'umutsindo

Raba LICENSE mu bubiko; yasohowe kuri npm nka dsh-context-hub.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

