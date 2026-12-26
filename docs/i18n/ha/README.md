[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · **Hausa** · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Cibiyar Mahallin

Kayan aiki guda ɗaya da ke haɗa matsewar mahalli, ƙwaƙwalwa da fahimta a cikin kunshin ɗaya don DeepSeek Harness (DSH): shigarwa sau ɗaya, tsaftataccen JavaScript ESM a kan mai karɓar baƙi ba tare da gini ba, bayanai a cikin SQLite na gida.

## Manyan Siffofi

- Ƙwaƙwalwa: a turn/end samfurin yanzu yana fitar da tunani tsari wanda ya wuce ma'auni 5 na inganci kafin a adana a SQLite
- Maidowa: haɗaɗɗen maki na kalma maɓalli + FTS5 trigram tare da faɗaɗa ma'ana, nauyin iyaka, raguwar lokaci, da kuma kama-kamar vector na zaɓi; ana shigar da shi a mataki na gaba a matsayin «don tunani kawai»
- Matsewa: yana amfani da matsewar asali ta DSH; tare da compactor: hub yana lulluɓe summarize() kuma yana adana taƙaitaccen bayani a matsayin ƙwaƙwalwa da za a iya bincika
- Dawowa: bincike a cikin cikakken rajista har da sassan da aka matse, dawowa ta iyakar seq, taƙaitaccen bayani ko unfold mai juyawa har matakai N
- Fahimta da bincike: amfani da token, alamar cikawa, abun da ke cikin ƙwaƙwalwa, share mai laushi, sarkar bincike, fitar da JSON, zane na alaƙa da fihirisar saƙonni
- Kasafin kuɗi mai tsauri: iyakar token 1200 da 4000 ms ga kowane maidowa; kwamitin harshe 7 mai sauyawa nan take

## Fara Da Sauri

Shigarwa (npm, kunshin slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ko ta Marketplace → Add Index → Context Hub; yana karɓar babban fayil na gida ko .tgz tare da abubuwan dogaro.
Sake loda bayan gyara lambar ba tare da sake shigarwa ba: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Umarni: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Abubuwan Da Ake Bukata

DeepSeek Harness mai goyon bayan kunshin; Node.js/npm don shigarwa; vector na gida yana buƙatar `cd embed && npm install --ignore-scripts`.

## Bayanan Kula

- `parameters` / `output.schema` a cikin ctx.tools.register dole ne su zama daidaitaccen JSON Schema (jerin `required: [...]`).
- Cikakkun takardu da bayanai suna cikin Sinanci da Turanci a cikin docs/ da docs/i18n/.

## Lasisi da Godiya

Duba LICENSE a cikin repo; an buga shi a npm a matsayin dsh-context-hub.

---

Don cikakkun bayanai, hotunan allo da bayanan fasaha, duba [Cikakken Takardar Sinanci](../../../README.md)

