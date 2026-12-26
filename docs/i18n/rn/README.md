[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Igisomwa kimwe c'inyongera kizana ukuruhura, ukwibuka n'ubumenyi hamwe mu mugwi umwe wa DSH: kwinjiza rimwe, JavaScript ya ESM gusa ku mushingamateka ata ntambwe yo kubaka, no kubika amakuru mu SQLite y'aho.

## Ibimenyetso

- Kwibuka: mu gihe c'ihindukira/iherezo, iyo moderi iriko iraca ironka ukwibuka kw'uburyo 5 guhanahana ivyiyumviro imbere y'uko yandikwa kuri SQLite
- Niwibuke: ijambo ry'ibanze rya hybrid + FTS5 trigram scoring hamwe n'iterambere ry'amazina, uburemere bw'ibihe be n'ugutemba kw'igihe, bifatanije n'uko ibintu vyifashe mu buryo bw'imashini; injected into the next step as reference only
- Uburyo bwo gusubiramwo: context_hub_probe igerageza igitigiri co hejuru c'ibipimo vy'amahitamwo n'ibibazo vyavyarwa ubwavyo; context_hub _ explain itanga ibice vyo gutandukana kw'amanota ku ngingo
- Ubuyobozi: Inama/umushinga/ibice vyo kw'isi yose, kubika amakuru y'ibanga (TTL archiving), gutembagaza ubushobozi no gusubirira amakimbirane
- Compaction: irongera gukoresha compression DSH kavukire; hamwe compactor: hub irapfuka raporo y'inkuru z'ibiriho() maze igakora impapuro z'inkuru nk'ibibutsa vyogirirwa ubushakashatsi
- Gusubiza hamwe mu buryo bw'uruhara: kurondera mu bitabu vyose vy'ibiganiro harimwo n'ibice vyabipfutse, no kugarukana icanditswe co mu ntango ku rugero rw'ikiringo, muri make canke mu buryo buhindurwa
- Ibisobanuro n'igikorwa co gusuzuma: ubuso bw'uruhande rw'imvugo be n'ibimenyetso vyose, ugutandukana kw'irondorwa ry'ibintu, igitigiri c'ibifungurwa, amazi y'amazi, ibipimo vy'ivyo guhingura, uguhanahana amakuru vuba, irondorwa ry"ubwibiko, indangururamajwi y'amajambo, igipimo c'amahera, ukwirengagiza mu buryo butomoye, urukurikirane rw'ugusuzuma no gucuruza JSON
- Ingengo y'imari ikomeye: igiteramo kimwe c'ugusubiza inyuma kirakenewe ku marenga 1200 n'amasaha 4000; igihe cose hari umwanya, nta kintu na kimwe gitangwa kandi ugusubira inyuma ni kwo gusa kwinjizwa mu nyandiko

## Gutangura ningoga

Gushiraho (npm, igipfunsi gitoyi): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Canke biciye kuri Marketplace -> Add Index -> Context Hub; amatariki yo mu karere be n'ibitabu vy'iminwe.tgz bifise ivyo bigenga na vyo nyene birashigikirwa.
Kurungika amakuru inyuma yo kuyandika: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amategeko: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Ibisabwa

DeepSeek Harness ifise support ya bundle; Node.js/npm yo kwinjiza; Vektors z'aho zikeneye `cd embed && npm install --ignore-scripts`.

## Amanota

- `parameters` / `output.schema` mu ctx.tools.register igomba kuba ari JSON Schema (array `required: [...]`).
- Ibitabu n'ibimenyamenya vy'ido n'ido biriko biraboneka mu gishinwa gikoresha imvugo yoroshe be no mu congereza, biri munsi y'amajambo/ na docs/i18n/.

## Urutonde rw'ibitabu vy'umutsindo

Raba LICENSE mu bubiko; yasohowe kuri npm nk'ikigo c'imvugo dsh-context-hub.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

