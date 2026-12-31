[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Konteksta centrāls

Viens plugins, kas kopā apvieno kompakti, atmiņu un analīzes datu vienā DSH paketā: instalējiet vienu reizi, pures ESM JavaScript uz hosta bez izveides soļa, un dati saglabāti vietējā SQLite.

## Īpaši

- Atmiņa: katru kārtu vai beigas laikā pašreizējais modelis izdara struktūrātas atmiņas, kas pārbauda 5 kvalitātes kritēriju, pirms tās tiek ierakstītas SQLite
- Atgādāšana: hibrida vārdu + FTS5 trigramu novērtējums ar sinonīmu paplašinājumu, apgabala svaru un laika izmaiņu, iespējams kombinēts ar vektoru līdzību; ievietots nākamajā solī kā atsauce tikai
- Izmantošanas kvalitāte: context_hub_probe pārbauda top-k uzņemšanu ar savu izveidoto jautājumu; context_hub_explain sniedz vienreizēju vērtību analīzi
- Valdība: sesijas/projektu/globala līmeņa, TTL arhivēšana, kapacitātes izvākšana un konflikta pārņemšana
- Kompakcija: izmanto natīvo DSH kompaktāciju; ar kompaktoru: huba apgabala apvieno summarize() un saglabā summas kā meklējamas atmiņas
- Sazīmētās diapazona atjaunošana: meklē visu sesijas logu, iekļaujot arī sasīmētās diapazonus, un atjauno sākotnējo tekstu secības diapazonā, summas vai atpakaļvietojamā izveidošanā
- Izmērījumi un pārbaudes: konteksta virsma un kopējie tokeni, sastāva analīze, izvade, vēlējuma zīme, sasīmētie diapazoni, jaunākā kompaktācija, atmiņas sastāvs, ziņojuma indekss, izmaksu krāsas, mīnusizdzēšana, pārbaudes kārta un JSON eksportēšana
- Tīkla budžets: viena atmiņas ievadīšana ir ierobežota ar 1200 tokeniem un 4000 ms; uz laika beigām nav ievadīts neko, tikai zīme par atmiņas laika beigām

## Spiediet ātri

Instalēšana (npm, mazs pakets): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Vai caur Marketplace -> Pievienot indeksu -> Context Hub; vietējie katalogi un.tgz arhīvi ar atkarībām ir arī atbalstīti.
Atjaunināšana pēc avota rediģēšanas bez atiestāšanas: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandas: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Prasības

DeepSeek Harness ar paketa atbalstu; Node.js/npm instalācijai; vietējie vektori prasa `cd embed && npm install --ignore-scripts`

## Piezīmes

- `parameters` / `output.schema` ctx.tools.register ir standarta JSON shēma (vienkārša `required: [...]`)
- Pilna dokumentācija un specifikācijas ir pieejama vienkāršotā kinesu un angļu valodā docs/ un docs/i18n/ direktorijās.

## Licences & Kredīti

Skatīt LICENSE repozitūrā; publicēts npm kā dsh-context-hub.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

