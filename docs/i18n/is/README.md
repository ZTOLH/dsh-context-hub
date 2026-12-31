[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-samhengi-hub — Context Hub

Ein viðbót sem sameinar þjöppun, minni og innsýn í einum DSH búnti: settu upp einu sinni, hreint ESM JavaScript á hýsilinn án byggingarþreps og gögn geymd í staðbundinni SQLite.

## Líkleikar

- Minni: við beygju/lok dregur núverandi líkan út skipulögð minningar sem standast 5 gæðaviðmið áður en þau eru skrifuð í SQLite
- Muna: blendingur leitarorð + FTS5 þríritaskorun með stækkun samheita, umfangsvigtun og tímaskekkju, valfrjálst ásamt vektorlíkingu; sprautað inn í næsta skref eingöngu sem viðmiðun
- Gæði endurheimtar: context_hub_probe prófar topp-k högghlutfall með sjálfgerðum fyrirspurnum; context_hub_explain gefur sundurliðun á stigum fyrir hverja vöru
- Stjórnarhættir: fundur/verkefni/alþjóðleg stig, TTL geymslu, brottrekstur getu og átök koma í stað
- Þjöppun: endurnotar innfædda DSH þjöppun; með þjöppu: hub það umlykur summarize() og geymir samantektir sem leitanlegar minningar
- Endurheimt brotna sviðs: leitar í fullri lotuskránni, þar á meðal brotin svið, og endurheimtir upprunalegan texta eftir framhaldssviði, samantekt eða afturkræfum útbreiðslu
- Innsýn og endurskoðun: samhengisyfirborð og heildartákn, sundurliðun samsetningar, framleiðsluforði, vatnsmerki, samanbrotin svið, nýleg þjöppun, minnissamsetning, skilaboðavísitala, kostnaðarferill, mjúk eyðing, endurskoðunarkeðja og JSON útflutningur
- Erfitt fjárhagsáætlun: Ein innspýting er háð 1200 táknum og 4000 ms; á timeout er ekkert sprautað og aðeins innköllunartími er skráður

## Hraða byrjun

Settu upp (npm, grannur búnt): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Eða í gegnum Marketplace -> Add Index -> Context Hub; staðbundnar möppur og.tgz skjalasafn með ósjálfstæði eru einnig studd.
Endurhlaða eftir að hafa breytt uppruna án þess að setja upp aftur: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Skipanir: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Þörf

DeepSeek belti með búntstuðningi; Node.js/npm fyrir uppsetningu; staðbundnir vektorar þurfa `cd embed && npm install --ignore-scripts`.

## Viðskiptablaði

- `parameters` / `output.schema` í ctx.tools.register verður að vera staðlað JSON Schema (fylki `required: [...]`).
- Full skjöl og forskriftir eru fáanlegar á einfaldaðri kínversku og ensku undir docs/ og docs/i18n/.

## Leyfingar og lán

Sjá LEYFI í geymslunni; birt á npm sem dsh-context-hub.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

