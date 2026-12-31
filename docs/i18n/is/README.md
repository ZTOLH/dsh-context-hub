[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Eitt viðbót sem kemur saman þéttingu, minni og innsýn í einu DSH-pakka: setja upp eina ferð, hreint ESM JavaScript á gestgjafi án byggingarskref og gögn geymdar í staðbundnum SQLite.

## Líkleikar

- Minnis: í endalokum og lokum tekur núverandi módel fram skipulagðarminningar sem fara yfir 5 gæðakríter áður en þær eru skrifaðar til SQLite
- Minni á: Týðlusprét + FTS5 þrífjarmælingar með samhljómsþéttingu, umfangsgæðslu og tímafalli, valkostlega í sameiningu við vekturslíkan; innblöndur í næsta skref aðeins til vísbendinga
- Hægt að finna: context_hub_probe prófar topp-k hitfrekvendi með sjálfgefaðum fyrirspurnum; context_hub _ explain gefur niðurskurðar á stig fyrir atriði
- Stjórn: fundar/verkefni/heimstig, TTL-skjalasafgreiningu, afþreying á getu og stríðshæli
- Samþykking: endurnýtir innfædd DSH samþykking; með samþykki: hub það sveitir samanumerkja() og geymir samantekningar sem leitbar minningar
- Folded range restore: leitar í alla sessíupallinn þar með talið folded ranges og endurreisnar upprunalegu texta eftir seq range, summary eða reversible unfold
- Hægt er að nota notkunarvirkni til að taka fram álit á því hvernig við getum tekið þátt í því að hafa áhrif á samræmi og efnismyndun.
- Mikil fjárhagsáætlun: ein hugarflutningur er takmörkuður á 1200 tegundir og 4000 ms; í tímaútgreiðslu er ekkert hugarfluttur og aðeins er skráð við hugarfresti

## Hraða byrjun

Sækja (npm, þunnur bundling): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Eða í gegnum Marketplace -> Add Index -> Context Hub; staðbundin heimildir og.tgz skjöl með háðstæðum eru einnig stydd.
Endurhlaða eftir að hafa breytt uppspretta án endurstýringar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Tilskipunar: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Þörf

DeepSeek Harness með bundilstuðningi; Node.js/npm til uppsetningar; staðbundnir vegarar krefjast `cd embed && npm install --ignore-scripts`.

## Viðskiptablaði

- `parameters` / `output.schema` í ctx.tools.register þarf að vera staðal JSON skema (array `required: [...]`).
- Fylgleg heimild og tilgreiningar eru í einföldum kínverskum og ensku undir skjal/ og skjal/i18n/.

## Leyfingar og lán

Sjá leyfi í skjalaforritinu; birt á npm sem dsh-context-hub.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

