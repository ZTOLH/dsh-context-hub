[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Otu ngwa mgbakwunye nke na-eweta mkpakọ, ebe nchekwa na nghọta ọnụ n'otu DSH ngwugwu: wụnye otu ugboro, dị ọcha ESM JavaScript na usu na-enweghị iwu nzọụkwụ, na data echekwara na mpaghara SQLite.

## Ihe Ndị Dị Mkpa

- Ncheta: na turn/end, ugbu a nlereanya extracts ahaziri iche ncheta nke gafere 5 àgwà ụkpụrụ tupu e dere SQLite
- Cheta: hybrid keyword + FTS5 trigram akara na synonym mgbasa, oghere nke ohere na oge decay, nhọrọ jikọtara ya na vector yiri; wụnye n'ime nzọụkwụ ọzọ dị ka ntụaka naanị
- Nweta àgwà: context_hub_probe ule top-k hit ọnụego na onwe-emepụta gbara ajụjụ; context_hub _ explain enye kwa item akara breakdowns
- Nchịkwa: nnọkọ/ọrụ/ọkwá ụwa, nchekwa TTL, mkpochapụ ikike na iwepụ esemokwu
- Compaction: reuses nwa afọ DSH compaction; na compactor: hub ọ wraps chịkọta() ma chekwaa nchịkọta dị ka searchable ncheta
- Nweghachi n'ogologo: na-achọ usoro ihe omume zuru ezu gụnyere oghere ndị a pịrị apị, ma weghachite ederede mbụ site na oghere, nchịkọta ma ọ bụ mmegharighari
- Ihe omuma na nyocha: elu gburugburu ebe obibi na akara ngosi zuru ezu, nhazi nke mejupụtara, nchekwa mmepụta, akara mmiri, mpaghara a pịrị apị, mkpakọ ọhụrụ, njirimara nchekwa, ndeksi ozi, usoro ọnụahịa, nhichapụ dị nro, usoro nyocha na mbupụ JSON
- Budget siri ike: a na-akwụsịtụ otu injection nke 1200 tokens na 4000 ms; mgbe oge ahụ adịghị etinye ihe ọ bụla ma naanị oge ncheta na-edebanye aha

## Malite Ngwa ngwa

Wụnye (npm, obere ngwugwu): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ma ọ bụ site na Marketplace -> Tinye Index -> Context Hub; a na-akwado ndekọ mpaghara na ihe nchekwa data.tgz nwere dabere.
Ntinyegharịa mgbe edezi isi iyi na-enweghị reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ntụziaka: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Ihe Ndị A Chọrọ

DeepSeek Harness na nkwado ngwugwu; Node.js/npm maka nrụnye; mpaghara vectors achọ `cd embed && npm install --ignore-scripts`.

## Ihe odide

- `parameters` / `output.schema` na ctx.tools.register ga-abụ ọkọlọtọ JSON Schema (akara `required: [...]`).
- E nwere akwụkwọ zuru ezu na nkọwapụta dị n'asụsụ Chinese na Bekee dị mfe n'okpuru docs/ na docs/i18n/.

## Akwụkwọ ikike & Ebe E Si Nweta

Lee ikike na nchekwa data; bipụtara npm dị ka dsh-context-hub.

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

