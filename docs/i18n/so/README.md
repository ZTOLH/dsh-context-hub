[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Hubka macnaha guud

Mid ka mid ah plugins-ka oo isku keena compaction, xusuusta iyo aragtiyada hal xirmada DSH: hal mar rakib, ESM JavaScript saafi ah oo ku yaal marti gelinta iyada oo aan lahayn tallaabada dhismaha, iyo xogta lagu keydiyo SQLite maxalliga ah.

## Muuqaalada

- Xusuusta: marka la wareego / dhamaadka, qaabka hadda jira wuxuu soo saaraa xusuusyo qaabeysan oo ka gudbaya 5 shuruudo tayada ka hor inta aan loo qorin SQLite
- Xusuusnow: ereyga furaha isku xirka + FTS5 score trigram la ballaarinta synonym, miisaanka baaxadda iyo waqtiga hoos u dhac, ikhtiyaari ahaan lagu daray la midnimada vector; injiciyey tallaabooyinka soo socda tixraac kaliya
- Tayada soo kabashada: context_hub_probe tijaabiyaa heerka ugu sarreeya ee hits-k iyadoo la adeegsanayo weydiimaha iswada; context_hub _explain waxay bixisaa kala go 'lahaynta dhibcaha halkii shay
- Maamulka: fadhiyada/mashruuca/heerarka caalamiga ah, diiwaangelinta TTL, ka saarista awoodaha iyo ka-noqoshada khilaafaadka
- Compaction: dib u isticmaali compaction DSH asalka ah; la compactor: hub waxa ay ku duubtaa soo koobidda() iyo kaydinta summaries sida xusuus raadsan karo
- Dib u soo celinta kala duwanaanshaha: waxay raadineysaa diiwaanka fadhiga oo dhan oo ay ku jiraan kala duwanaanta la duubay, waxayna dib u soo celisaa qoraalka asalka ah iyada oo loo marayo kala duwanaansho, kooban ama dib loo celin karo
- Aragtida iyo xisaabinta: muuqaalka muuqaalka iyo guud ahaan calaamadaha, kala-qaybsiga isku-darka, kaydka wax soo saarka, calaamadda biyaha, heerarka la duubay, iskudhafka dhawaan, isku-darida xusuusta, liiska fariimaha, dabeecada kharashka, tirtirka jilicsan, silsiladda xisaabinta iyo dhoofinta JSON
- Miisaaniyadda adag: hal isku-xidhka soo celinta waxaa lagu xaddiday 1200 tokens iyo 4000 ms; waqtiga waqtiga la joogo waxba lama duro oo kaliya waqtiga dib u celinta ayaa la diiwaangeliyaa

## Bilowga degdegga ah

Ku rakib (npm, xidhmo khafiif ah): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ama via Marketplace -> Add Index -> Context Hub; buugaagta maxalliga ah iyo.tgz archives la kuxiran yihiin sidoo kale waxaa lagu taageerayaa.
Dib u buuxi ka dib markii la daabacay il aan dib loo rakibin: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amarada: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Shuruudaha

DeepSeek Harness oo leh taageero xidhiidh ah; Node.js/npm si loo rakibo; Vektors-yada maxalliga ah waxay u baahan yihiin `cd embed && npm install --ignore-scripts`.

## Xogta

- `parameters` / `output.schema` ee ctx.tools.register waa in ay ahaataa JSON Schema caadiga ah (array `required: [...]`).
- Dukumiintiyada iyo caddaymaha buuxa waxaa laga heli karaa luqadaha Shiinaha oo fudud iyo Ingiriisiga, adoo ku qoran dukumiintiyada / iyo dukumiintiyo/i18n/.

## Liisanka & Lacagta

Eeg LICENSE ee kaydka; waxaa lagu daabacay npm sida dsh-context-hub.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

