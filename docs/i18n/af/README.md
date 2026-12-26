[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Een inprop wat kompaksie, geheue en insigte bymekaarbring in 'n enkele DSH-bundel: installeer een keer, suiwer ESM JavaScript op die gasheer sonder enige bou stap, en data gestoor in plaaslike SQLite.

## Kenmerke

- geheue: by die draai / einde, die huidige model onttrek gestruktureerde geheue wat slaag 5 kwaliteits kriteria voordat dit geskryf word om SQLite
- Herinner: hibriede sleutelwoord + FTS5-trigram telling met sinoniem uitbreiding, omvang gewig en tydverlies, opsioneel gekombineer met vektor ooreenkoms; ingespuit in die volgende stap as verwysing slegs
- Herwinning kwaliteit: context_hub_probe toets top-k hit rate met self gegenereerde navrae; context_hub _ explain gee per item telling afdelings
- Bestuur: sessie/projek/global vlakke, TTL-argief, kapasiteit uitskakeling en konflikvervanging
- Kompaksie: hergebruik inheemse DSH kompaksie; met kompakteur: hub dit wikkel opsomming() en stoor opsommings as soektogte herinneringe
- Gevoude reeksherstel: soek die volledige sessie log insluitend gevoude reeks, en herstel oorspronklike teks deur volgorde, opsomming of omkeerbare ontvou
- Insigte en oudit: konteks oppervlak en totale tokens, samestelling afdeling, uitsetreserwe, watermerk, gevoude reeks, onlangse kompaksie, geheue samestelling, boodskap indeks, koste kurwe, sagte verwydering, ouditsketen en JSON uitvoer
- Hard begroting: 'n enkele herroeping inspuiting is beperk tot 1200 tokens en 4000 ms; by tydsverloop niks ingespuit word nie en slegs herroeping-tyd is aangeteken

## Vinnige begin

Installasie (npm, dun pakket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Of via Marketplace -> Add Index -> Context Hub; plaaslike gids en.tgz-argiewe met afhanklikhede word ook ondersteun.
Herlaai na bewerking bron sonder om weer te installeer: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommando's: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Vereistes

DeepSeek Harness met bundel ondersteuning; Node.js/npm vir installasie; plaaslike vektore vereis `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` in ctx.tools.register moet standaard JSON-skema (reël `required: [...]`) wees.
- Volledige dokumentasie en spesifikasies is beskikbaar in vereenvoudigde Chinese en Engels onder docs/ en docs/i18n/.

## Lisensie en krediete

Sien LICENSE in die bewaarplek; gepubliseer op npm as dsh-context-hub.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

