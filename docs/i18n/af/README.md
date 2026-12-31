[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-konteks-hub — Context Hub

Een inprop wat verdigting, geheue en insigte saambring in 'n enkele DSH-bundel: installeer een keer, suiwer ESM JavaScript op die gasheer sonder 'n boustap, en data gestoor in plaaslike SQLite.

## Kenmerke

- Geheue: by beurt/einde onttrek die huidige model gestruktureerde herinneringe wat 5 kwaliteitkriteria slaag voordat dit na SQLite geskryf word
- Onthou: hibriede sleutelwoord + FTS5-trigramtelling met sinoniemuitbreiding, omvanggewig en tydverval, opsioneel gekombineer met vektorooreenkoms; word slegs as verwysing in die volgende stap ingespuit
- Herwinningskwaliteit: context_hub_probe toets top-k treftempo met self-gegenereerde navrae; context_hub_explain gee per-item telling uiteensettings
- Bestuur: sessie/projek/globale vlakke, TTL-argivering, kapasiteitsuitsetting en konflik vervang
- Kompaksie: hergebruik inheemse DSH-verdigting; met kompakteerder: hub omvou summarize() en stoor opsommings as soekbare herinneringe
- Herstel van gevoude reeks: soek die volledige sessielogboek, insluitend gevoude reekse, en herstel oorspronklike teks volgens reeksreeks, opsomming of omkeerbare ontvouing
- Insigte en oudit: konteksoppervlak en totale tokens, samestelling uiteensetting, uitsetreserwe, watermerk, gevoude reekse, onlangse verdigting, geheuesamestelling, boodskapindeks, kostekurwe, sagte verwydering, ouditketting en JSON-uitvoer
- Harde begroting: 'n enkele herroeping-inspuiting word beperk tot 1200 tokens en 4000 ms; op time-out word niks ingespuit nie en slegs herroep-timeout word aangeteken

## Vinnige begin

Installeer (npm, skraal bondel): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Of via Marketplace -> Voeg indeks by -> Context Hub; plaaslike gidse en.tgz-argiewe met afhanklikhede word ook ondersteun.
Herlaai na die redigering van bron sonder om weer te installeer: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Opdragte: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Vereistes

DeepSeek Harness met bondelsteun; Node.js/npm vir installasie; plaaslike vektore vereis `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` in ctx.tools.register moet standaard JSON-skema (skikking `required: [...]`) wees.
- Volledige dokumentasie en spesifikasies is beskikbaar in vereenvoudigde Chinees en Engels onder docs/ en docs/i18n/.

## Lisensie en krediete

Sien LISENSIE in die bewaarplek; gepubliseer op npm as dsh-context-hub.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

