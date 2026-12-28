[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Een plugin wat kompressie, geheue en inligtinge saam bring in 'n enkele DSH bundel: installeer een keer, reine ESM JavaScript op die host sonder boustap, en data is opgeslag in lokale SQLite

## Kenmerke

- Geheue: by oorhouding/afsluiting, trek die huidige model strukturele geheues wat 5 kwaliteitskriteria deurloop voor hulle in SQLite geskryf word
- Herinnering: hybride sleutelwoord + FTS5 trigram-skooring met sintaksverwysing, bereikswaarde en tydverloop, optioneel gecombineer met vektorbesoek; ingeslote in die volgende stap as verwysing alleen
- Kwaliteit van opvraag: context_hub_probe toets die oor-komstige hit-ryte met self-geskeide vrae; context_hub_explain bied 'n afgeskafte beoordeling per item
- Beheer: sesie/projek/geskiedenis-eenhede, TTL-archivering, kapasiteitsverwydering en konflikoplossing bly voort
- Kompressie: gebruik die inboude DSH-kompressie; met kompressor: hub omhul dit met summarize() en stoor die samenvatting as soekbare geheue
- Herstel van gevoude bereik: soekt die volledige sesie-log inclusief gevoude bereik, en herstel die oorspronklike tekst deur seq bereik, samenvatting of omkeerbaar onvoue
- Insigte en audit: kontekstoppervlak en totale token, opboue-afdeling, uitvoerreservering, watermerk, gevoude bereik, onlangs gebeurde kompressie, geheueopboue, boodskapindeks, kostecurve, swaai-verwydering, auditreek en JSON-uitvoering
- Hard budget: 'n enkele herinneringsinjeksie word beperk tot 1200 token en 4000 ms; op tydout nie niks is ingevoeg en slegs herinneringstydout word geregistreer

## Vinnige begin

Installeer (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Of via Marketplace -> Voeg Index by -> Context Hub; lokaal mappes en.tgz-archieves met afhanklikhede word ook ondersteun
Herlaai na bewerking van bron nie herinstalleer nodig: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Bevels: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Vereistes

DeepSeek Harness met bundleondersteuning; Node.js/npm vir installeer; lokaal veektore vereis `cd embed && npm install --ignore-scripts`

## Notas

- `parameters` / `output.schema` in ctx.tools.register moet standaard JSON Schema wees (array `required: [...]`)
- Volledige dokumentasie en spesifikasies is beskikbaar in Eenvoudige Chinees en Engels onder docs/ en docs/i18n/.

## Lisensie en krediete

Sien LICENSE in die repositorie; gepubliekeer op npm as dsh-context-hub.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

