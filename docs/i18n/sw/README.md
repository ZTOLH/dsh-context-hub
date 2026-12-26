[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · **Kiswahili** · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Kitovu cha Muktadha

Programu-jalizi moja inayounganisha ukandamizaji wa muktadha, kumbukumbu na maarifa kwenye kifurushi kimoja kwa DeepSeek Harness (DSH): usakinishaji mara moja, JavaScript ESM safi kwenye mwenyeji bila kujenga, data iko kwenye SQLite ya ndani.

## Vipengele Vikuu

- Kumbukumbu: kwenye turn/end modeli ya sasa hutoa kumbukumbu zilizopangwa zinazopita vigezo 5 vya ubora kabla ya kuhifadhiwa kwenye SQLite
- Kurejesha: alama mchanganyiko ya maneno muhimu + FTS5 trigram na upanuzi wa visawe, uzito wa wigo, kupungua kwa muda, na hiari ya kufanana kwa vektor; huingizwa kwenye hatua inayofuata kama «kwa rejea tu»
- Ukandamizaji: hutumia ukandamizaji asili wa DSH; kwa compactor: hub huzungusha summarize() na kuhifadhi muhtasari kama kumbukumbu zinazoweza kutafutwa
- Kurejesha tena: utafutaji wa kumbukumbu kamili ikiwa ni pamoja na sehemu zilizokandamizwa, kurejesha kwa safu ya seq, muhtasari au unfold inayoweza kutenduliwa hadi hatua N
- Maarifa na ukaguzi: matumizi ya tokeni, alama ya ujazo, muundo wa kumbukumbu, ufutaji laini, mnyororo wa ukaguzi, usafirishaji wa JSON, graph ya uhusiano na faharasa ya ujumbe
- Bajeti kali: kikomo cha tokeni 1200 na 4000 ms kwa kila kurejesha; paneli ya lugha 7 inayobadilika papo hapo

## Kuanza Haraka

Sakinisha (npm, kifurushi slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Au kupitia Marketplace → Add Index → Context Hub; pia hukubali folda ya ndani au .tgz pamoja na utegemezi.
Pakia upya baada ya kuhariri msimbo bila kusakinisha tena: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amri: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Mahitaji ya Mfumo

DeepSeek Harness yenye msaada wa kifurushi; Node.js/npm kwa usakinishaji; vektor za ndani zinahitaji `cd embed && npm install --ignore-scripts`.

## Maelezo

- `parameters` / `output.schema` katika ctx.tools.register lazima iwe JSON Schema ya kawaida (orodha `required: [...]`).
- Nyaraka kamili na vipimo vinapatikana kwa Kichina na Kiingereza kwenye docs/ na docs/i18n/.

## Leseni na Shukrani

Angalia LICENSE kwenye repo; imechapishwa kwenye npm kama dsh-context-hub.

---

Kwa maelezo yote, picha za skrini na maelezo ya kiufundi, angalia [Nyaraka kamili kwa Kichina](../../../README.md)

