[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Mid ka mid ah plugin in keentaa compaction, xasuusta iyo aragtiyo wadajir ah ee hal xidhmo DSH: rakibi mar, ESM JavaScript saafi ah on ciidankii la tallaabo dhiso lahayn, iyo xogta ku kaydsan SQLite maxalliga ah.

## Muuqaalada

- Xasuusta: marka la soo wareego/dhammaadka, qaabka hadda jira wuxuu soo saaraa xusuusta qaabeysan ee ka gudubta 5 shuruudo tayo leh ka hor inta aan lagu qorin SQLite
- Xusuusin: erayga muhiimka ah ee isku dhafan + FTS5 dhibcaha trigram oo leh ballaarinta isku midka ah, miisaanka baaxadda iyo burburka waqtiga, ikhtiyaari ahaan lagu daray isbarbardhigga vector; waxaa lagu durayaa tallaabada xigta tixraac kaliya
- Tayada raadinta: context_hub_probe waxay tijaabisaa heerka ugu sarreeya ee k-ga oo leh weydiimaha iskood loo sameeyay; context_ hub_explain wuxuu bixiyaa kala soocida dhibcaha shey kasta
- Maamulka: kalfadhi/ mashruuc/ heerarka caalamiga ah, kaydinta TTL, ka saarida awooda iyo isbadalka khilaafka
- Isku-darka: wuxuu dib u isticmaalaa isku-dheelitirka DSH ee asalka ah; oo leh iskudhafka: xarigga wuxuu ku duubayaa soo koobid (() wuxuuna kaydiyaa soo koobitaan ahaan xusuus la raadin karo
- Dib u soo celinta kala duwanaanta: waxay raadineysaa diiwaanka kalfadhiga oo dhan oo ay ku jiraan kala duwanaanshaha la duubay, waxayna dib u soo celisaa qoraalka asalka ah iyada oo loo eegayo kala duwanaansho taxane ah, kooban ama dib u celin
- Aragtida iyo hubinta: dusha macnaha guud iyo astaamaha wadarta, kala soocida isku-darka, keydka wax soo saarka, calaamadda biyaha, kala duwanaanshaha laaban, iskudhafka dhowaan dhacay, isku-dhafka xusuusta, tusmada farriinta, qalooca kharashka, tirtirka jilicsan, silsiladda xisaabinta iyo dhoofinta JSON
- Miisaaniyad adag: hal mar oo la soo celiyo waxaa lagu xiraa 1200 calaamado iyo 4000 ms; waqtiga kama dambaysta ah waxba lama durin oo kaliya xusuusta-waqtiga ayaa la diiwaangeliyaa

## Bilowga degdegga ah

Ku rakib (npm, xidhmooyinka khafiifka ah): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ama adoo adeegsanaya Suuqa -> Ku dar Index -> Macnaha Hub; tusaha maxalliga ah iyo.tgz archives oo leh ku tiirsanaanta ayaa sidoo kale la taageeray.
Dib u soo celi kadib markii aad wax ka bedeshay asalka adigoon dib u rakibin: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Awaamiirta: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Shuruudaha

DeepSeek Harness oo leh taageerada xidhmooyinka; Node.js/npm si loo rakibo; fiilooyinka deegaanka waxay u baahan yihiin `cd embed && npm install --ignore-scripts`.

## Xogta

- `parameters` / `output.schema` ee ctx.tools.register waa in ay ahaato JSON Schema caadiga ah (array `required: [...]`).
- Dukumiintiyada iyo faahfaahinta oo dhameystiran waxaa lagu heli karaa Shiineeska Fududeysan iyo Ingiriisiga hoosta docs/ iyo docs/ i18n/.

## Liisanka & Lacagta

Ka eeg LICENSE keydka; waxaa lagu daabacay npm sida dsh-context-hub.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

