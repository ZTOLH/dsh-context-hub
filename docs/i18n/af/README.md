[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Kontekstuele Hub

Een inprop wat kompakte, geheue en insigte saam bring in 'n enkele DSH bundel: installeer een keer, suiwer ESM JavaScript op die gasheer met geen bou stap, en data gestoor in plaaslike SQLite.

## Kenmerke

- Geheue: by beurt / einde, die huidige model onttrek gestruktureerde herinneringe wat slaag 5 gehalte kriteria voor geskryf word om SQLite
- Herroep: hibriede sleutelwoord + FTS5 trigram telling met sinoniem uitbreiding, omvang gewig en tyd verval, opsioneel gekombineer met vektor ooreenkoms; ingespuit in die volgende stap as verwysing net
- Herwinningskwaliteit: context_hub_probe toetse top-k trefferkoers met self gegenereerde navrae; context_hub _ explain gee per item telling uitsettings
- Bestuur: sessie/projek/globale vlakke, TTL-argiewe, kapasiteitsuitwissing en konflik vervang
- Compaction: hergebruik inheemse DSH kompaktering; met kompakteerder: hub dit wrap saamvat (() en stoor opsommings as soekbare herinneringe
- Folded-reeks herstel: soek die volledige sessie log insluitend gevou reekse, en herstel oorspronklike teks deur seq reeks, opsomming of omkeerbare ontvou
- Insigte en oudit: konteks oppervlak en totale tekens, samestelling verdeling, uitset reserwe, watermerk, gevoude reekse, onlangse kompaktering, geheue samestelling, boodskap indeks, koste kurwe, sagte skrap, oudit ketting en JSON uitvoer
- Harde begroting: 'n enkele herroeping inspuiting is beperk tot 1200 tekens en 4000 ms; op timeout niks word ingespuit en net herroeping-timeout word aangeteken

## Vinnige begin

Installeer (npm, dun bundel): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Of via Marketplace -> Voeg Indeks by -> Kontekstuele Hub; plaaslike gidse en.tgz argiewe met afhanklikhede word ook ondersteun.
Herlaai na die redigering bron sonder om te installeer: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Opdragte: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Vereistes

DeepSeek Harness met bundel ondersteuning; Node.js/npm vir installasie; plaaslike vektore vereis `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` in ctx.tools.register moet standaard JSON Skema (array `required: [...]`) wees.
- Die volledige dokumentasie en spesifikasies is beskikbaar in vereenvoudigde Chinese en Engels onder docs/ en docs/ i18n/.

## Lisensie en krediete

Sien LICENSE in die bewaarplek; gepubliseer op npm as dsh-context-hub.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

