[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Pulagi imodzi yomwe imabweretsa compaction, kukumbukira ndi kuzindikira palimodzi mu phukusi limodzi la DSH: kukhazikitsa kamodzi, ESM JavaScript yoyera pa wolandila popanda sitepe yomanga, ndi deta yosungidwa mu SQLite yakomweko.

## Zinthu Zake

- Memory: pa kutembenuka / mapeto, chitsanzo panopa akuchotsa kukumbukira structured kuti pochitika 5 khalidwe muyezo asanalembedwe SQLite
- Remember: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Kupeza khalidwe: context_hub_probe mayesero pamwamba-k bwino mlingo ndi mafunso kudzikonda kwaiye; context_hub _ kufotokoza amapereka per-mfundo mphambu breakdowns
- Ulamuliro: gawo / polojekiti / magawo apadziko lonse lapansi, kusungidwa kwa TTL, kuthamangitsidwa kwa mphamvu ndi kusamvana
- Compaction: reuses mbadwa DSH compaction; ndi compactor: likulu izo mapeto mwachidule (() ndipo m'masitolo mwachidule monga kukumbukira searchable
- Folded-osiyanasiyana kubwezeretsa: amafufuza lonse gawo chipika kuphatikizapo folded ranges, ndipo abwezeretse choyambirira lemba ndi seq osiyanasiyana, mwachidule kapena reversible unfold
- Kuzindikira ndi kuwunika: mawonekedwe am'mbali ndi ma tokeni athunthu, kupatulidwa kwa kapangidwe kake, malo otulutsira, watermark, magawo opindidwa, kusakanikirana kwaposachedwa, kapangidwe ka kukumbukira, cholozera cha uthenga, mtengo wamtengo wapatali, kuchotsa kosavuta, unyolo wowunikira komanso kutumiza kwa JSON
- Olimba bajeti: limodzi kuitana jekeseni ndi capped pa 1200 zizindikiro ndi 4000 ms; pa nthawi yopuma kanthu ndi jekeseni ndipo kokha kuitana-nthawi yopuma amalembedwa

## Yambani Mwamsanga

Kukhazikitsa (npm, woonda mtolo): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kapena kudzera Marketplace -> Add Index -> Nkhani Hub; m'deralo Directories ndi.tgz yachokera ndi kudalira amathandizidwanso.
Kutsegula pambuyo kusintha gwero popanda reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Malamulo: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPM3Z.

## Zofunika

DeepSeek Harness ndi chithandizo cha bundle; Node.js / npm kwa kukhazikitsa; malo am'deralo amafuna `cd embed && npm install --ignore-scripts`.

## Zosonyeza

- `parameters` / `output.schema` mu ctx.tools.register iyenera kukhala Standard JSON Schema (array `required: [...]`).
- Zolemba zonse ndi malongosoledwe akupezeka m'Chitchaina Chosavuta ndi Chingelezi pansi pa docs/ ndi docs/ i18n/.

## Chilolezo & Zopatsidwa

Onani LICENSE m'malo osungira; lofalitsidwa pa npm monga dsh-context-hub.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

