[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · **Nederlands** · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Contexthub

Eén plugin die contextcompressie, geheugen en inzichten bundelt voor DeepSeek Harness (DSH): eenmalige installatie, zuivere ESM-JavaScript op de host zonder build, gegevens in lokale SQLite.

## Belangrijkste functies

- Geheugen: bij turn/end haalt het huidige model gestructureerde herinneringen op die 5 kwaliteitscriteria doorlopen voordat ze in SQLite worden opgeslagen
- Ophalen: hybride score op basis van trefwoorden + FTS5 trigram met synoniemuitbreiding, scopesgewichten en tijdsverval, optioneel gecombineerd met vectorsovereenkomst; geïnjecteerd in de volgende step als 'alleen ter referentie'
- Compressie: gebruikt de native compactie van DSH; bij compactor: hub wordt summarize() omhuld en worden samenvattingen als doorzoekbare herinneringen opgeslagen
- Herstel: zoeken in het volledige logboek inclusief samengevatte delen, herstellen op seq-bereik, op samenvatting of omkeerbare unfold voor N stappen
- Inzichten en audit: tokenverbruik, watermark, geheugensamenstelling, zacht verwijderen, auditketen, JSON-export, relatiegraaf en berichtenindex
- Strikt budget: limiet van 1200 tokens en 4000 ms per ophalen; paneel in 7 talen met directe wissel

## Snel aan de slag

Installatie (npm, slim-pakket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Of via Marketplace → Add Index → Context Hub; ook lokale map of .tgz met afhankelijkheden.
Herladen na bronwijzigingen zonder herinstallatie: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Opdrachten: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Systeemvereisten

DeepSeek Harness met bundle-ondersteuning; Node.js/npm voor installatie; lokale vectoren vereisen `cd embed && npm install --ignore-scripts`.

## Opmerkingen

- `parameters` / `output.schema` in ctx.tools.register moeten standaard JSON Schema zijn (array `required: [...]`).
- Volledige documentatie en specificaties zijn in het Chinees en Engels in docs/ en docs/i18n/.

## Licentie & bronvermelding

Zie LICENSE in de repository; gepubliceerd op npm als dsh-context-hub.

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](../../../README.md)

