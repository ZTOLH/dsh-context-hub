[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Ein plugin sem bætir við kompakt, minniskraun og upplýsingar í einhverjum DSH bundi: setja upp einu sinni, fulla ESM JavaScript á hosta án byggingar, og data eru staðað í lokál SQLite.

## Líkleikar

- Minniskraun: á hæði eða enda, fær modeli strukturale minniskraun sem passa 5 kvalitýskra stöðu fyrir að vera skrifað í SQLite
- Sætta: hybríðar orða + FTS5 trigram skor, með orðaða úthluta, skóp ákveði og tíma svið, vald fyrir vekkun af vekkun; setja inn í næsta staf fyrir hæfði aðeins.
- Hverfið: context_hub_probe reiknar hæð á k-þáttum með sjálfvirkum spurningum; context_hub_explain gerir aðgengi af skóra fyrir hverja einstakling
- Styrk: session/project/global tón, TTL árðing, kapacitýs útsetning og konflikt uppfylling eru hægt að búa til
- Kompresi: notar lokas DSH kompresi; með kompaktor: hub skilur summarize() og lagar samningar sem leikar í leikar
- Fjöldun á röð: leitar í fulla session logi eins og fylgjaðar röð, og gengur úr ákveðnum texta með seq röð, samningi eða viðbótar afkast
- Upplýsingar og útvarp: context surface og allar tón, sammála af skilningum, útvarp ásamt, watermark, fylgjaðar röð, nýjustu kompresi, minniskomposition, message index, kosturkurva, hægt að eyða, útvarp ákveðna og JSON útvarp
- Hægt bæði: einn skilningar ákveðing er líka á 1200 tón og 4000 ms; á tímabili er ekkert ákveðing og aðeins skilningar-tíma er skráð

## Hraða byrjun

Setja upp (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Eða við Marketplace -> Bæta við index -> Context Hub; lokas mál og.tgz ákveðingar með aðgengi eru líka stöðvun.
Uppfæra eftir að breyta kóða án að setja upp aftur: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommando: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Þörf

DeepSeek Harness með bundi stöðvun; Node.js/npm fyrir setningu; lokas vektorar kræfa `cd embed && npm install --ignore-scripts`.

## Viðskiptablaði

- `parameters` / `output.schema` í ctx.tools.register verða staðfesta JSON Schema (array `required: [...]`)
- Heildar skilning og upplýsingar eru til staðar í enkla hins vegar og englensku undir docs/ og docs/i18n/.

## Leyfingar og lán

Sjá LÍSIS í þeirri heimilisleið; útgefð á npm sem dsh-context-hub.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

