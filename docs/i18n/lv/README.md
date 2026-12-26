[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Viens papildinājums, kas apvieno compacēšanu, atmiņu un izpratni vienā DSH paketā: uzstādīt vienu reizi, tīrs ESM JavaScript uz host bez veidošanas posma un datus, kas glabājas vietējā SQLite.

## Īpaši

- Atmiņa: turpmākajā/turpmākā brīdī pašreizējais modeļa izvadi strukturētas atmiņas, kas ir piecas kvalitātes kritērijus pirms tās tiek publicētas SQLite
- Atceros: hibrids vārds + FTS5 trigrams ar sinonimu paplašināšanu, svēruma svaru un laika samazinājumu, izvēlne kombinēta ar vektoru līdzību; injekcijas nākamajā posmā tikai par atsauci
- Atgūšanas kvalitāte: context_hub_probe testes top-k hit rate ar pašizveidotiem pieprasījumiem; context_hub _ explain sniedz punktu izšķirtspēju par elementu
- Valdība: sesijas/projekti/globālās līmeņa, TTL arhivēšana, kapacitātes izvietotība un konfliktu aizstāšana
- Kompakcija: atkārtoti izmanto nativu DSH kompakciju; ar kompaktoru: hub tas ieslēdz apkopojumus() un glabā kopsavilkumu kā meklējamās atmiņas
- Saldētajas diapazonas atjaunošana: meklē visas sesiju žurnālu, ieskaitot sadursmošus diapazonus, un atjaunina oriģinālu tekstu pēc seksa diapazonā, kopsummā vai atkarībā no atpakaļejošajai apdares
- Iedomāšanās un audits: kontekstu virsmas un kopējā žetona, kompozīcijas sadalījums, izlaides rezerves, ūdens marķējums, aizpildītas diapazonas, nesen saspiedotas, atmiņas sastāvs, ziņojuma indekss, izmaksu līnija, viegli izdzēvēšana, revīzijas ķēde un JSON eksportēšana
- Ja ir nepieciešams, lai nodrošinātu to, ka tie ir pieejami, tad var izmantot arī citas metodes.

## Spiediet ātri

Installacija (npm, smags pakets): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Vai caur Marketplace -> Add Index -> Context Hub; arī tiek atbalstīti vietējie adresāri un.tgz arhivi ar atkarībām.
Izkārnīt pēc redakcijas, neīstaut: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komando: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Prasības

DeepSeek Harness ar paketēšanas atbalstu; Node.js/npm uzstādīšanai; vietējiem vektoriem ir nepieciešama `cd embed && npm install --ignore-scripts`.

## Piezīmes

- `parameters` / `output.schema` ctx.tools.registerā ir standarta JSON Schema (sastāvs `required: [...]`).
- Vispārējā dokumenta un specifikācijas ir pieejamas vienkāršotā kināšu valodā un angļu valodā doc/ un doc/i18n/.

## Licences & Kredīti

Skatīt LICENSE ar reģistrāciju; publicēts npm kā dsh-context-hub.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

