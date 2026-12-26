[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Pulogalamu imodzi yomwe imabweretsa compaction, kukumbukira ndi kuzindikira pamodzi mu gulu limodzi la DSH: kukhazikitsa kamodzi, ESM JavaScript yoyera pa wolandila popanda sitepe yomanga, ndi deta yosungidwa mu SQLite yakomweko.

## Zinthu Zake

- Memory: pa turn/end, chitsanzo panopa kuchotsa kukumbukira structured kuti pass 5 khalidwe mfundo pamaso polembedwa SQLite
- Kumbukirani: mawu ofunikira a hybrid + FTS5 trigram scoring ndi kutambasula kwa synonym, kulemera kwa kukula kwake ndi kuwonongeka kwa nthawi, moyenera kuphatikizidwa ndi kufanana kwa vector; kulowetsedwa mu sitepe yotsatira ngati chidziwitso chokha
- Mtundu wa kufufuza: context_hub_probe amayesa kuchuluka kwa kukumana ndi mafunso omwe amapangidwa pawokha; context_hub _explain imapereka kuswa kwa mphambu pa chinthu chilichonse
- Kulamulira: magawo a msonkhano/ polojekiti/magulu apadziko lonse, kusungidwa kwa TTL, kuthamangitsidwa kwa mphamvu ndi kusintha kwa mikangano
- Compaction: amagwiritsanso ntchito native DSH compaction; ndi compactor: hub izo amazungulira mwachidule() ndipo amasunga mwachidule monga kukumbukira kufufuza
- Kubwezeretsa kwazinthu zopindika: kumafufuza tsiku lonse la msonkhano kuphatikizapo magawo opindika, ndikubwezeretsanso zolemba zoyambirira ndi kuchuluka kwa sequence, mwachidule kapena kutsegula kopanda kusintha
- Zambiri ndi Audit: gawo la nkhani ndi tokeni yonse, kuswa kwa kapangidwe kake, kusungidwa kwa zotuluka, watermark, magawo opindika, kupanikizana posachedwa, kapangidwe ka kukumbukira, index ya uthenga, mtengo wa ndalama, kuchotsa kosavuta, unyolo wowunikira ndi kutumiza JSON
- Bajeti yolimba: jekeseni umodzi wokumbukira umakhala ndi malire a ma tokeni 1200 ndi 4000 ms; panthawi yopuma palibe chilichonse chomwe chimalowetsedwa ndipo nthawi yokumbukira yokha ndiyo imalembedwa

## Yambani Mwamsanga

Kukhazikitsa (npm, gulu laling'ono): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kapena kudzera pa Marketplace -> Add Index -> Context Hub; ma directories am'deralo ndi.tgz archives okhala ndi zodalira zimathandizidwanso.
Kutsitsimutsa pambuyo kusintha gwero popanda kukhazikitsa: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Malangizo: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Zofunika

DeepSeek Harness ndi gulu thandizo; Node.js/npm kwa unsembe; vectors m'dera amafuna `cd embed && npm install --ignore-scripts`.

## Zosonyeza

- `parameters` / `output.schema` mu ctx.tools.register ayenera kukhala Standard JSON Schema (mzere `required: [...]`).
- Zolemba zonse ndi malongosoledwe ake zilipo m'Chichewa chosavuta ndiponso mu Chingelezi pansi pa madokodo/ ndi madokodo /i18n/.

## Chilolezo & Zopatsidwa

Onani LICENSE mu repository; lofalitsidwa pa npm monga dsh-context-hub.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

