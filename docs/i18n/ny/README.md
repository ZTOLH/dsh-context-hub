[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Context Hub

Pulogalamu yowonjezera yomwe imabweretsa kupanikizana, kukumbukira ndi kuzindikira pamodzi mu phukusi limodzi la DSH: kukhazikitsa kamodzi, ESM JavaScript yoyera pa wolandila popanda sitepe yomanga, ndi deta yosungidwa mu SQLite yakomweko.

## Zinthu Zake

- Memory: pa kutembenuka / mapeto, chitsanzo panopa akuchotsa kukumbukira structured kuti pochitika 5 khalidwe muyezo pamaso kulemba kwa SQLite
- Kumbukirani: mawu osakira osakanizidwa + FTS5 trigram kuwerengera ndi kufutukula kofananira, kulemera kwazinthu komanso kuwonongeka kwakanthawi, mwina kuphatikiza kufanana kwa vector; kubayidwa mu sitepe yotsatira monga cholembera chokha
- Kupeza khalidwe: context_hub_probe mayesero pamwamba-k bwino mlingo ndi mafunso kudzikonda kwaiye; context_hub _ kufotokoza amapereka per-mfundo mphambu breakdowns
- Kulamulira: gawo / polojekiti / magawo apadziko lonse lapansi, kusungidwa kwa TTL, kuthamangitsidwa kwa mphamvu ndi kusamvana
- Compaction: reuses mbadwa DSH compaction; ndi compactor: likulu izo mapeto mwachidule (() ndipo m'masitolo mwachidule monga kukumbukira searchable
- Folded-osiyanasiyana kubwezeretsa: amafufuza lonse gawo chipika kuphatikizapo folded ranges, ndi kubwezeretsa choyambirira lemba ndi seq osiyanasiyana, mwachidule kapena reversible unfold
- Kuzindikira ndi kuwunika: mawonekedwe am'mbali ndi ma tokeni onse, kusweka kwa kapangidwe kake, malo otulutsira, watermark, magawo opindidwa, kuphatikiza posachedwa, kapangidwe ka kukumbukira, index ya uthenga, mtengo wamtengo wapatali, kuchotsa kosavuta, unyolo wowunikira ndi kutumiza kunja kwa JSON
- Olimba bajeti: limodzi kukumbukira jekeseni ndi capped pa 1200 zizindikiro ndi 4000 ms; pa nthawi yopuma kanthu ndi jekeseni ndipo kokha kukumbukira-nthawi yopuma ndi adalowa

## Yambani Mwamsanga

Ikani (npm, woonda gulu): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kapena kudzera Marketplace -> Add Index -> Context Hub; madiresi a m'deralo ndi.tgz archives okhala ndi kudalira amathandizidwanso.
Kutsegula pambuyo kusintha gwero popanda reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Malamulo: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Zofunika

DeepSeek Harness ndi chithandizo cha bundle; Node.js / npm kwa kukhazikitsa; malo am'deralo amafuna `cd embed && npm install --ignore-scripts`.

## Zosonyeza

- `parameters` / `output.schema` mu ctx.tools.register ayenera kukhala muyezo JSON Schema (mndandanda `required: [...]`).
- Zolemba zonse ndi malongosoledwe akupezeka m'Chitchaina Chosavuta ndi Chingelezi pansi pa docs/ ndi docs/ i18n/.

## Chilolezo & Zopatsidwa

Onani LICENSE mu malo osungirako; lofalitsidwa pa npm monga dsh-context-hub.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

