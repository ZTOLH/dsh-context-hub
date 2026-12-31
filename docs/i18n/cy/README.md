[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hyb Cyd-destun

Un ategyn sy'n dod â chywasgu, cof a mewnwelediadau at ei gilydd mewn un bwndel DSH: gosod unwaith, JavaScript ESM pur ar y gwesteiwr heb unrhyw gam adeiladu, a data wedi'i storio mewn SQLite lleol.

## Mae'r nodweddion

- Cof: ar ei dro/diwedd, mae'r model presennol yn tynnu atgofion strwythuredig sy'n bodloni 5 maen prawf ansawdd cyn cael eu hysgrifennu at SQLite
- Dwyn i gof: allweddair hybrid + sgôr trigram FTS5 gydag ehangu cyfystyr, pwysoliad cwmpas a dirywiad amser, wedi'i gyfuno'n ddewisol â thebygrwydd fector; ei chwistrellu i'r cam nesaf fel cyfeiriad yn unig
- Ansawdd adalw: context_hub_probe yn profi cyfradd taro top-k gydag ymholiadau a gynhyrchir gan eich hun; mae context_hub_explain yn rhoi dadansoddiadau sgôr fesul eitem
- Llywodraethu: sesiynau/prosiect/haenau byd-eang, archifo TTL, dadfeddiannu capasiti a gwrthdaro wedi'i ddisodli
- Cywasgiad: yn ailddefnyddio cywasgiad DSH brodorol; gyda chywasgwr: both it wraps summary() a storio crynodebau fel atgofion chwiliadwy
- Adfer ystod plygu: yn chwilio log y sesiwn lawn gan gynnwys ystodau wedi'u plygu, ac yn adfer testun gwreiddiol yn ôl ystod seq, crynodeb neu ddadblygu cildroadwy
- Mewnwelediadau ac archwiliad: arwyneb cyd-destun a chyfanswm tocynnau, dadansoddiad o gyfansoddiad, cronfa allbwn, dyfrnod, ystodau wedi'u plygu, cywasgu diweddar, cyfansoddiad cof, mynegai negeseuon, cromlin cost, dileu meddal, cadwyn archwilio ac allforio JSON
- Cyllideb galed: mae un pigiad adalw wedi'i gapio ar 1200 tocyn a 4000 ms; ar derfyn amser ni chaiff dim ei chwistrellu a dim ond goramser adalw sy'n cael ei gofnodi

## Dechreuad cyflym

Gosod (npm, bwndel slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Neu trwy Marketplace -> Ychwanegu Mynegai -> Hyb Cyd-destun; cefnogir cyfeiriaduron lleol ac archifau.tgz gyda dibyniaethau hefyd.
Ail-lwytho ar ôl golygu ffynhonnell heb ailosod: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Gorchmynion: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Gofynion

Harnais DeepSeek gyda chefnogaeth bwndel; Node.js/npm ar gyfer gosod; mae angen `cd embed && npm install --ignore-scripts` ar fectorau lleol.

## Nodynnau

- Rhaid i `parameters` / `output.schema` yn ctx.tools.register fod yn Sgema JSON safonol (arae `required: [...]`).
- Mae dogfennaeth a manylebau llawn ar gael mewn Tsieinëeg Syml a Saesneg o dan docs/ a docs/i18n/.

## Cyfarwydded & Credyd

Gweler TRWYDDED yn yr ystorfa; cyhoeddi ar npm fel dsh-context-hub.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

