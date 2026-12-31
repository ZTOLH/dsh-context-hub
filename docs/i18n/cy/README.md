[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un ategyn sy'n dod â cywasgu, cof a mewnwelediadau at ei gilydd mewn un bundel DSH: gosod unwaith, JavaScript ESM pur ar y gwesteiwr heb gam adeiladu, a data wedi'i storio yn SQLite lleol.

## Mae'r nodweddion

- Cof: ar droed/ddiwedd, mae'r model presennol yn tynnu cof strwythuredig sy'n pasio 5 meini prawf ansawdd cyn cael eu hysgrifennu i SQLite
- Cofiwch: gair allweddol hybrydol + sgorio trigram FTS5 gyda ehangu synonig, pwyso cwmpas a dirywiad amser, yn opsiwn wedi'i gyfuno â tebygrwydd gwektorau; yn cael ei chwistrellu i'r cam nesaf fel cyfeirnod yn unig
- Safon adfer: profion context_hub_probe cyfradd hit top-k gyda chwestiynau a gynhyrchir eu hunain; mae context_hub _explain yn rhoi darnau sgôr fesul eitem
- Llywodraethu: sesiwn/prosiect/llauedd byd-eang, archifio TTL, diswyddo capasiti a dileu gwrthdaro
- Compactio: yn ail-ddefnyddio compactio gwreiddiol DSH; gyda compactor: hub mae'n casglu crynhoi (() ac yn storio crynhoiadau fel atgofion chwilioadwy
- Adfer ystod plygu: yn chwilio'r cofnod sesiwn llawn gan gynnwys cyfleoedd plygu, ac yn adfer testun gwreiddiol drwy gyfres seq, crynodeb neu ddatblygiad gwrthdroi
- Datrysiadau a archwilio: tocynnau wyneb cyd-destun a chyfanswm, dadansoddiad cyfansoddiad, cronfa allbwn, marc dŵr, ystodiau wedi'u plygu, compactio diweddar, cyfansoddion cof, index negeseuon, cwrw cost, dileu meddal, cadwyn archwilio ac allforio JSON
- Buddsoddiad caled: cyfyngir un chwistrell atgoffa i 1200 tocyn a 4000 ms; ar amser gorffen nid oes unrhyw beth yn cael ei chwistrellu ac dim ond amser gorffen atgoffa sy'n cael ei gofnodi

## Dechreuad cyflym

Gosodwch (npm, bwndel ysgafn): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Neu drwy Marketplace -> Add Index -> Context Hub; mae cyfeiriadau lleol ac archifau.tgz gyda dibyniaeth hefyd yn cael eu cefnogi.
Aildlwytho ar ôl golygu ffynhonnell heb ail-osod: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Gorchmynion: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Gofynion

DeepSeek Harness gyda chefnogaeth bwndel; Node.js/npm ar gyfer gosod; mae angen `cd embed && npm install --ignore-scripts` ar feicwyr lleol.

## Nodynnau

- Rhaid i `parameters` / `output.schema` yn ctx.tools.register fod yn JSON Schema safonol (array `required: [...]`).
- Mae dogfennau a'r manylebau llawn ar gael yn Tsieineaidd syml ac Saesneg o dan docs/ and docs/ i18n/.

## Cyfarwydded & Credyd

Gweler LICENSE yn y storfa; a gyhoeddwyd ar npm fel dsh-context-hub.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

