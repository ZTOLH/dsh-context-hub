[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Ee plugin wat kompresie, geheugen en inzichte samenbrèt in een DSH bundle: installeer eke, pure ESM JavaScript op de host mei no build stap, en data opslag in lokale SQLite.

## Funksjes

- Geheugen: op beurt/afslut, ekstraakt de huidige model strukturele geheugen die 5 kwaliteitskriteira passere foren in SQLite
- Herinnering: hybride keyword + FTS5 trigram scoring mei synoniem uitbreiding, bereik gewicht en tijdsverloop, optioneel gecombineerd met vector similarity; geïnjecteerd in de volgende stap als referentie alleen
- Retrievingskwaliteit: context_hub_probe toetsecht top-k hittaal mei zelfgegeneerde queries; context_hub_explain gevee per-item scoreopdeling
- Beheer: sessie/project/geraade niveaus, TTL-archivering, kapasiteitsverwijdering en conflictklasse is oonderling boe
- Compactering: bruikt inbouwige DSH-compactering; mei compactor: hub hâf summarize() opgevouwe en slaat de summaries as soekebare geheugen op
- Herstelling vaan gefoldde bereik: zoeke de volle sessie-log, inbehaald gefoldde bereiken, en herstel de oorspronkelijke tekst door seq bereik, samenvatting of omkeerbaar ontvouwen
- Inzichten en audit: contextoppervlak en totale tokens, samenstelling opdeling, outputreserve, watermark, gefoldde bereiken, recente compactering, geheugen samenstelling, berichtindex, kostencurve, zoeke delete, auditketting en JSON-export
- Harde budget: in ‘t geval vaan eenduidige herinneringsinjection is de limiet op 1200 tokens en 4000 ms; op tijdsout: is nei injection en slet alleen recall-timeout logge

## Snelstart

Installeer (npm, slim bundle): ZTP*Z
Of via Marketplace -> Add Index -> Context Hub; lokale mappes en.tgz-archieven mei afhankelijkheden binne oondersteund.
Herlaad na bewerking vaan bron zonder opnieuw installere: ZTP*Z
Bevelen: ZTP*Z, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Fersiken

DeepSeek Harness mei bundleondersteuning; Node.js/npm foar installatie; lokale vectoren vereisje ZTP*Z

## Notysje

- ZTP*Z / `output.schema` in ctx.tools.register moet standaard JSON Schema (array `required: [...]`) weure
- Gehele dokumentatie en spesifikasjes zyn beskikbaar in Eetskèn en Engels oonder docs/ en docs/i18n/.

## Lisinsje en tankbewiis

Sjie LICENSE ier in de repository; gepubliseerd op npm as dsh-context-hub.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

