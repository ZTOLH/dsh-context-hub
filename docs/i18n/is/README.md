[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Eitt viðbót sem kemur þéttingu, minni og innsýn saman í einum DSH pakka: setja upp einu sinni, hreint ESM JavaScript á gestgjafanum án byggingar skref, og gögn geymd í staðbundnum SQLite.

## Líkleikar

- Minni: á snúa / lok, núverandi líkan dregur upp skipulagðar minningar sem fara 5 gæðakröfur áður en skrifað er í SQLite
- Minnir: Hybrid leitarorð + FTS5 þrímerki metun með samheiti útbreiðslu, svigrúm weighting og tíma niðurbrot, valfrjálst sameinað við vektor svipað; injected í næsta skref sem tilvísun aðeins
- Gæða endurheimt: context_hub_probe próf top-k hit hlutfall með sjálfstætt framleiddu fyrirspurnir; context_hub _explain gefur skora sundurliðun á hvert atriði
- Stjórnsýsla: fundarfundur/verkefni/alþjóðleg stig, skjalasöfnun á TTL-tímabilinu, frávísun af getu og upplausn á átökum
- Samdráttur: nýtir innfæddar DSH samdráttar; með þéttunaraðili: knútur það saman í samantekt og geymir samantektir sem leitarminni
- Folded-svæði endurreisn: leitar í fullri fundarskránni, þar á meðal folded sviðum, og endurheimtir upprunalega texta eftir seq svæði, samantekt eða afturkræf unfold
- Innlit og úttekt: samhengis yfirborð og heildartákn, sundurliðun á samsetningu, útgangsvara, vatnsmerki, folded svæði, nýleg þétting, minni samsetning, skilaboð vísitölu, kostnaðarferli, mjúkur eyða, endurskoðun keðja og JSON útflutning
- Hard budget: ein innspýting er takmörkuð við 1200 token og 4000 ms; á timeout ekkert er innspýtt og aðeins innspýtur-timeout er skráður

## Hraða byrjun

Setja upp (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Eða í gegnum Marketplace -> Add Index -> Context Hub; staðbundnar skrár og.tgz skjalasafn með háðstöðu eru einnig studd.
Endurhlaða eftir að breyta uppspretta án þess að setja aftur: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Stjórn: `/context-hub compact`, `/context-hub status`, ZPT2Z og `/context-hub forget/supersede/audit/log/export`.

## Þörf

DeepSeek Harness með stuðningi við bundla; Node.js/npm fyrir uppsetningu; staðbundnir vektorar krefjast `cd embed && npm install --ignore-scripts`.

## Viðskiptablaði

- `parameters` / `output.schema` í ctx.tools.register verður að vera staðall JSON skema (array `required: [...]`).
- Allar heimildir og skilgreiningar eru aðgengilegar á einfaldri kínversku og ensku undir docs/ og docs/ i18n/.

## Leyfingar og lán

Sjá LICENSE í geymslunni; birt á npm sem dsh-context-hub.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

