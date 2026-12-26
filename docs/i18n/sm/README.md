[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

O se plugin e aumaia ai le faʻapipiʻiina, manatua ma malamalamaaga i totonu o se tasi DSH bundle: faʻapipii faʻatasi, mama ESM JavaScript i luga o le talimalo e aunoa ma se laasaga fausiaina, ma faʻamaumauga teuina i SQLite lotoifale.

## Vaega

- Manatua: i le fesuiaiga / faaiuga, o le faataitaiga nei aveesea manatua faatulagaina e pasia 5 tulaga lelei ao lei tusia i SQLite
- Faamanatu: hybrid keyword + FTS5 trigram scoring ma faʻaopoopoga tutusa, lautele mamafa ma taimi decay, e filifili e tuʻufaʻatasia ma vector resemblance; tui i le isi laasaga na o se faʻasino
- Tulaga o le toe maua mai: context_hub_probe suʻega maualuga-k fua faatatau o osofaʻiga ma fesili e fausia ai oe lava; context_hub _ explain faʻaalia ai togi i le mea
- Pulega: sauniga/galuega/tulaga i le lalolagi atoa, TTL archiving, capacity eviction and conflict substitution
- Compaction: toe faʻaaogaina le DSH compaction natives; ma le compactor: hub e ufiufi ai le aotelega() ma teuina aotelega o manatua e mafai ona sailia
- Toe faafoi i le va o vaega: saili le tusiga atoa sauniga e aofia ai va o vaega, ma toefuatai mai tusitusiga uluai e ala i se va o vaega mulimuli, aotelega po o reversible tatala
- Malamalamaaga ma le suʻega: tulaga o luga ma faʻailoga atoa, vaevaeina o le tuufaatasiga, teuina o galuega faatino, watermark, fusia vaega, lata mai compaction, manatua composition, savali faasino igoa, tau curve, vaivai aveesea, suʻega filifili ma JSON auina atu i fafo
- Faatulagaina o tupe teu: e tapulaa i le 1200 tokens ma 4000 ms se tui recall tasi; i taimi faatuai leai se mea ua tuiina ma na o le toe valaau-timeout ua faamauina

## Amata vave

Faapipiiina (npm, fusi manifinifi): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Pe e ala i le Marketplace -> Faaopoopo Faasino Upu -> Context Hub; o loo lagolagoina foi faʻamaumauga i le lotoifale ma.tgz faila ma faalagolago.
Toe utaina ina ua uma ona faasaʻoina punavai e aunoa ma le toe faatuina: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Poloaiga: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Manaoga

DeepSeek Harness ma le lagolago faaputuga; Node.js / npm mo le faapipiiina; vectors lotoifale manaomia `cd embed && npm install --ignore-scripts`.

## Faʻamatalaga

- `parameters` / `output.schema` i ctx.tools.register tatau ona Standard JSON Schema (array `required: [...]`).
- O loo maua faamatalaga ma auiliili uma i le gagana Saina faafaigofie ma le Igilisi i lalo o le pepa aloaia/ ma le pepa aloaie/i18n/.

## Laisene & Faaunetupe

Tagaʻi i le LISENSE i le nofoaga teu oloa; lolomiina i npm o dsh-context-hub.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

