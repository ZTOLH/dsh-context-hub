[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Ọdụ okwu

Otu ngwa mgbakwunye nke na-eweta mkpakọ, ebe nchekwa na nghọta ọnụ n'otu ngwugwu DSH: wụnye otu oge, ESM JavaScript dị ọcha na onye ọbịa na-enweghị usoro iwulite, yana data echekwara na SQLite mpaghara.

## Ihe Ndị Dị Mkpa

- Ncheta: na-atụgharị / njedebe, ụdị nke ugbu a na-ewepụta ihe ncheta ahaziri ahazi nke gafere njirisi 5 tupu ede ya na SQLite
- Cheta: okwu igodo ngwakọ + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, nhọrọ jikọtara ya na vector similarity; agbakwunyere n'ime nzọụkwụ ọzọ dị ka ntụaka naanị
- Ịchọta mma: context_hub_probe na-anwale top-k hit ọnụego ya na ajụjụ ndị e mepụtara n'onwe ha; context_hub _explain na-enye nkwụsịtụ akara maka ihe ọ bụla
- Ọchịchị: nnọkọ / oru ngo / ọkwa zuru ụwa ọnụ, TTL archiving, ikike mkpochapụ na esemokwu dochie
- Mkpakọ: reuses nwa afọ DSH mkpakọ; na compactor: hub ọ wraps chịkọtara (() ma chekwaa nchịkọta dị ka ncheta nchọta
- Nweghachi nke agbajiri agbaji: na-achọ ihe ndekọ oge zuru ezu gụnyere agbajikwa agbaji, ma weghachite ederede mbụ site na seq range, nchịkọta ma ọ bụ unfold
- Nkọwapụta na nyocha: gburugburu ebe obibi na ngụkọta akara ngosi, nkwụsị nke ihe mejupụtara, mmepụta mmepụta, akara mmiri, mpịakọta mpịakọrọ, mkpakọ na-adịbeghị anya, ncheta nchekwa, ndeksi ozi, usoro ọnụahịa, nhichapụ dị nro, usoro nyocha na mbupụ JSON
- Hard budget: a na-eme ka otu ntinye ncheta dị na 1200 tokens na 4000 ms; n'oge oge ọ bụla, ọ dịghị ihe a na-agbanye ma na-echeta naanị oge nkwụsị

## Malite Ngwa ngwa

Wụnye (npm, ebu dị nro): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ma ọ bụ site na Marketplace -> Tinye Index -> Context Hub; a na-akwadokwa akwụkwọ ndekọ aha mpaghara na.tgz archives nwere ịdabere.
Reload mgbe editing isi iyi enweghị reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ntụziak `/context-hub compact` a `/context-hub status`:, `/context-hub review`, ZTF2Z `/context-hub forget/supersede/audit/log/export`, ZFT3Z.

## Ihe Ndị A Chọrọ

DeepSeek Harness na nkwado ngwugwu; Node.js/npm maka nrụnye; vectors mpaghara chọrọ `cd embed && npm install --ignore-scripts`.

## Ihe odide

- `parameters` / `output.schema` na ctx.tools.register ga-abụrịrị ọkọlọtọ JSON Schema (array `required: [...]`).
- E nwere akwụkwọ zuru ezu na nkọwapụta dị na Chinese Simplified na Bekee n'okpuru docs/ and docs/ i18n/.

## Akwụkwọ ikike & Ebe E Si Nweta

Lee LICENSE na ebe nchekwa; bipụtara na npm dị ka dsh-context-hub.

---

Maka nkọwa ndị ọzọ, nseta ihuenyo na akwụkwọ zuru ezu, lee [Ịgụ Ihe Ndị Dịịrị Ọgụgụ Chinese](../../../README.md)

