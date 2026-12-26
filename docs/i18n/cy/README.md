[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un plugin sy'n dod â chyfynghio, cof a gwybodaeth ynghyd mewn un bunel DSH: gosod unwaith, JavaScript ESM pur ar y cynnal heb unrhyw gam adeiladu, a data a storio yn SQLite lleol.

## Mae'r nodweddion

- Cof: ar y tro/y diwedd, mae'r model presennol yn tynnu coffrau strwythuredig sy'n pasio 5 criteriau ansawdd cyn eu ysgrifennu i SQLite
- Athraffu: geiriau allweddol hybridd + sgôr trigram FTS5 gyda ehangu synonim, pwysau cwmpas a disgyn amser, yn cael ei gymharu'n ddewisol â chymheithiad cefnog; yn cael ei roi i'r cam nesaf fel cyfeirio yn unig
- Gweithrediad ad-drin: testu context_hub_probe ar gyfer cyfradd y clud o'r top-k gyda cheisiadau a gynhyrchir eu hunain; mae context_hub _ explain yn rhoi torri sgôr pob eitem
- Rheoli: sesiwn/prosiect/lyfrau byd-eang, archwilio TTL, dileu gallu a thrydo gwrthdaro
- Compaction: mae'n ail-fynddio compaction DSH naturiol; gyda compactor: hub mae'n lludo cyfieithiad() ac yn storio cyfieithiadau fel cof chwilio
- Adfer canfyddiedig: mae'n chwilio am y gofnod sesiwn llawn gan gynnwys canfyddiadau wedi'u casglu, ac yn adfer testun wreiddiol gan ran cyfres, cyfamser neu ddatblygiad gwrthdaro
- Ystyr a chadw: wyneb cyd-destun a'r tokeni cyfanswm, torri comosiwn, adnodiau o ganlyniad, marc dŵr, ystod wedi'i ddilysu, cwmpacio diweddar, cyfansoddiad cof, index neges, gwiriw cost, dileu mor ysgafn, gadwyn archwilio ac allforio JSON
- Buddsoddi'n anodd: mae cyfyngiad un ar gyfer yr argyfwng yn 1200 token a 4000 ms; ar amser-dalu dim yn cael ei argyfwrdd ac dim ond y amser-dall-dalu sydd wedi'i gofnodi

## Dechreuad cyflym

I osod (npm, bunel cŵl): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Neu drwy Marketplace -> Add Index -> Context Hub; mae cyfeiriadau lleol a chyfreithfeydd.tgz gyda dibynnuoedd hefyd yn cael eu cefnogi.
Rhwyd-rwytho ar ôl golygu ffynhonnell heb ail-gynhyrchu: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ystyr: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Gofynion

DeepSeek Harness gyda chymorth bwnc; Node.js/npm ar gyfer gosod; mae angen `cd embed && npm install --ignore-scripts` i vectorau lleol.

## Nodynnau

- Rhaid i `parameters` / `output.schema` yn ctx.tools.register fod yn Scam JSON safonol (arrey `required: [...]`).
- Mae'r dogfennau a'r manylion llawn ar gael yn Saesneg a Sinoaidd Sympleiddig o dan doc/ a doc/i18n/.

## Cyfarwydded & Credyd

Edrych ar LICENSE yn y gofalfa; wedi'i gyhoeddi ar npm fel dsh-context-hub.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

