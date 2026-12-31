[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Kontekstu centrs

Viens papildinājums, kas apvieno kompakto, atmiņu un izpratni vienā DSH paketē: vienu reizi instalējot tīru ESM JavaScript hostī bez veidošanas posma un datus glabājot vietējā SQLite.

## Īpaši

- Atmiņa: pagrieziena/beigu beigās pašreizējais modelis ekstrahē strukturētas atmiņas, kas pārsniedz 5 kvalitātes kritērijus pirms to uzrakstīšanas SQLite
- Atgādinājums: hibrīds atslēgas vārds + FTS5 trigrāma vērtēšana ar sinonīmu paplašināšanu, darbības jomas svēršanu un laika noārdīšanu, pēc izvēles kombinējot ar vektoru līdzību; ievadīts nākamajā posmā tikai kā atsauce
- Atgriešanas kvalitāte: context_hub_probe testos top-k atbildes koeficients ar pašgenerotiem pieprasījumiem; context_hub _ explain sniedz punktu vērtējuma sadalījumus
- Valdība: sesijas/projekta/globālās līmeņi, TTL arhivēšana, jaudas atcelšana un konfliktu aizstāšana
- Kompakcija: atkārtoti izmanto vietējo DSH kompakciju; ar kompaktoru: centrs to iesaiņo kopsavilkums (..) un uzglabā kopsavilkumus kā meklējamas atmiņas
- Salikto diapazonu atjaunošana: meklē pilnu sesijas žurnālu, ieskaitot saliktos diapazonus, un atjaunina oriģinālo tekstu pēc seq diapazona, kopsavilkuma vai atgriezeniskas izkārtojuma
- Informācija un revīzija: konteksta virszemes un kopējās zīmes, kompozīcijas sadalījums, izlaides rezerve, ūdenszīmju, saliktos diapazonus, nesen veikto kompaktošanu, atmiņas sastāvu, ziņojumu indeksu, izmaksu līkni, lēnu dzēšanu, revīzijas ķēdi un JSON eksportu
- Hard budžets: vienreizēja atsaukšanas injekcija ir ierobežota ar 1200 žetoniem un 4000 ms; laika beigu laikā nekas nav injicēts, un tikai atsaukšanas laika beigas tiek reģistrētas

## Spiediet ātri

Instalēt (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Vai arī caur Marketplace -> Add Index -> Context Hub; tiek atbalstīti arī vietējie direktori un.tgz arhīvi ar atkarībām.
Atkārtoti uzlādēt pēc avota editēšanas bez pārinstalēšanas: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandas: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Prasības

DeepSeek Harness ar paketes atbalstu; Node.js/npm uzstādīšanai; vietējiem vektoriem nepieciešams `cd embed && npm install --ignore-scripts`.

## Piezīmes

- `parameters` / `output.schema` ctx.tools.register ir jābūt standarta JSON shēmai (array `required: [...]`).
- Pilnīga dokumentācija un specifikācijas ir pieejamas vienkāršotā ķīniešu un angļu valodā zem docs/ un docs/ i18n/.

## Licences & Kredīti

Skatīt LICENSE repozitorijā; publicēts npm kā dsh-context-hub.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

