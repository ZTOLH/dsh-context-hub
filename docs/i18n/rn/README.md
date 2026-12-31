[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Umuti umwe utuma haboneka uburyo bwo guhanahana amakuru, kwibuka no gutahura ibintu ukoresheje DSH imwe gusa: kwinjiza rimwe, JavaScript ya ESM yonyene ku mugenzo ata ntambwe yo kwubaka, n'amakuru abitswe muri SQLite y'aho hantu.

## Ibimenyetso

- Kwibuka: mu guhinduranya/iherezo, imiterere y'ubu irakuramwo ivyibutsa vyatunganijwe birenga ibipimo 5 vy'ubwiza imbere yo kwandikwa muri SQLite
- Kwibutsa: ijambo ry'ibanga ryihuta + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Ubwiza bwo gusubiramwo: context_hub_probe igerageza top-k hit rate hamwe n'ibibazo vyakozwe ubwavyo; context_ hub_explain itanga amanota kuri buri kintu
- Ubutegetsi: ikiringo/umugambi/ibice vy'isi yose, ububiko bwa TTL, ugukuraho ubushobozi no gusubirira amakimbirane
- Compaction: isubiramwo native DSH compaction; hamwe na compactor: hub irapfukirana mu ncamake kandi ibika incamake nk'ivyibutsa bishobora gushakishwa
- Gusubiza ibintu mu buryo: irondera inyandiko yose y'ikoraniro harimwo n'ibintu vyasubiwemwo, maze igasubiza ivyanditse mu ntango hakurikijwe aho vyagiye biherera, incamake canke uko vyasubiwe
- Ivyigwa be n'ugusuzuma: ibivugwa mu gisomwa hamwe n'ibiharuro vy'ibiriho vyose, gutandukanya igiharuro c'ivyavuye mu bushakashatsi bwakozwe, ikigega co gusohora amakuru, ikimenyetso c'amazi, ibiharuro biherutse gufatirwa hamwe, igiharuro co mu bwenge, urutonde rw'ubutumwa, igicapo c'ikiguzi, guhanagura ibintu bitoroheye, urukurikirane rw'ugusuzumisha no kwinjiza JSON
- Igitigiri c'amafaranga akoreshwa: igihe cose umuntu ashobora kwibutswa ikintu n'ibice 1200 vy'umwanya (tokens) hamwe na 4000 ms; mu gihe c'agahengwe nta kintu na kimwe gihingurwa kandi ni agahengwe gusa kahari

## Gutangura ningoga

Gushira (npm, igitereko gito): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Canke ukoresheje Marketplace -> Add Index -> Context Hub; directories za hano iwacu hamwe na.tgz archives zifise dependencies nazo nyene zirashigikiwe.
Subira kwinjiza inyuma y'uguhindura isoko utarinze gusubira kuyishiramwo: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amategeko: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Ibisabwa

DeepSeek Harness hamwe n'inkunga y'ibikoresho; Node.js/npm yo kwinjiza; ibidandazwa vyo mu karere bisaba `cd embed && npm install --ignore-scripts`.

## Amanota

- `parameters` / `output.schema` muri ctx.tools.register itegerezwa kuba Schema JSON isanzwe (urutonde `required: [...]`).
- Inyandiko zuzuye hamwe n'amabwirizwa yatanzwe biri mu gishinwa coroshe no mu congereza ku mpapuro docs/ na docs/ i18n/.

## Urutonde rw'ibitabu vy'umutsindo

Raba LICENSE mu bubiko; yasohowe kuri npm nka dsh-context-hub.

---

Ushaka kumenya n'ibindi, amafoto y'icaduka be n'ibitabu vy'ido n'ido, raba [INKURU Y'IGICHINESE YORONDIWE mu buryo bworoshe](../../../README.md)

