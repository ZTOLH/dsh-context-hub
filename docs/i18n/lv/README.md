[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — konteksta centrs

Viens spraudnis, kas apvieno blīvējumu, atmiņu un ieskatus vienā DSH komplektā: vienreiz instalējiet, tīrs ESM JavaScript resursdatorā bez izveides soļa un dati tiek glabāti vietējā SQLite.

## Īpaši

- Atmiņa: pagriezienā/beigās pašreizējais modelis izvelk strukturētas atmiņas, kas iztur 5 kvalitātes kritērijus, pirms tiek ierakstītas SQLite
- Atsaukt: hibrīda atslēgvārds + FTS5 trigrammu vērtēšana ar sinonīmu paplašināšanu, tvēruma svēršanu un laika samazināšanos, pēc izvēles apvienojumā ar vektoru līdzību; injicēts nākamajā solī tikai kā atsauce
- Izguves kvalitāte: context_hub_probe pārbauda top-k trāpījumu skaitu ar pašu ģenerētiem vaicājumiem; Context_hub_explain sniedz punktu sadalījumu pa vienumiem
- Pārvaldība: sesijas/projekta/globālie līmeņi, TTL arhivēšana, kapacitātes izlikšana un konfliktu aizstāšana
- Blīvēšana: atkārtoti izmanto dabisko DSH blīvējumu; ar blīvētāju: centrmezgls tas iesaiņo summarise() un saglabā kopsavilkumus kā meklēšanas atmiņas
- Salocīta diapazona atjaunošana: meklē pilnu sesijas žurnālu, tostarp salocītos diapazonus, un atjauno sākotnējo tekstu pēc secības diapazona, kopsavilkuma vai atgriezeniskas izvēršanas.
- Ieskats un audits: konteksta virsma un kopējie marķieri, kompozīcijas sadalījums, izvades rezerve, ūdenszīme, salocīti diapazoni, nesenā sablīvēšana, atmiņas sastāvs, ziņojumu indekss, izmaksu līkne, mīkstā dzēšana, audita ķēde un JSON eksportēšana
- Stingrs budžets: viena atsaukšanas injekcija ir ierobežota līdz 1200 marķieriem un 4000 ms; noildzes laikā nekas netiek ievadīts un tiek reģistrēts tikai atsaukšanas taimauts

## Spiediet ātri

Instalēšana (npm, plāns komplekts): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Vai arī izmantojot Marketplace -> Pievienot indeksu -> Context Hub; Tiek atbalstīti arī vietējie direktoriji un.tgz arhīvi ar atkarībām.
Pārlādējiet pēc avota rediģēšanas bez atkārtotas instalēšanas: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandas: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Prasības

DeepSeek zirglietas ar saišķa atbalstu; Node.js/npm instalēšanai; vietējiem vektoriem ir nepieciešams `cd embed && npm install --ignore-scripts`.

## Piezīmes

- `parameters`/`output.schema` failā ctx.tools.register ir jābūt standarta JSON shēmai (masīvs `required: [...]`).
- Pilna dokumentācija un specifikācijas ir pieejamas vienkāršotajā ķīniešu un angļu valodā sadaļā docs/ un docs/i18n/.

## Licences & Kredīti

Skatīt repozitorijā LICENCE; publicēts vietnē npm kā dsh-context-hub.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

