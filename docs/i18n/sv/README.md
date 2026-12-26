[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontexthubb

En enda plugin som förenar sammanpressning av kontext, minne och insikter i ett paket för DeepSeek Harness (DSH): en gångsinstallation, ren ESM-JavaScript på värdens sida utan byggsteg, data i lokal SQLite.

## Huvudfunktioner

- Minne: vid turn/end extraherar aktuell modell strukturerade minnen som passerar 5 kvalitetskriterier innan de sparas i SQLite
- Återhämtning: hybridpoängsättning nyckelord + FTS5 trigram med synonymutvidgning, omfångsvikter och tidsförfall, valfritt med vektorlikhet; injiceras i nästa steg som 'endast för reference'
- Kompression: använder DSH:s inbyggda kompaktering; vid compactor: hub omsluter summarize() och sparar sammanfattningar som sökbara minnen
- Återställning: sök i hela loggen inklusive sammanfattade avsnitt, återställ efter seq-intervall, efter sammanfattning eller omvändbar unfold i N steg
- Insikter och granskning: tokenförbrukning, vattenmärke, minnessammansättning, mjuk radering, granskningskedja, JSON-export, relationsgraf och meddelandeindex
- Strikt budget: gräns på 1200 tokens och 4000 ms per återhämtning; panel på 7 språk med omedelbart byte

## Snabbstart

Installation (npm, slim-paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Eller via Marketplace → Add Index → Context Hub; även lokal katalog eller .tgz med beroenden.
Omladdning efter källkodsändring utan ominstallation: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommandon: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Systemkrav

DeepSeek Harness med paketstöd; Node.js/npm för installation; lokala vektorer kräver `cd embed && npm install --ignore-scripts`.

## Anteckningar

- `parameters` / `output.schema` i ctx.tools.register måste vara standard JSON Schema (matris `required: [...]`).
- Fullständig dokumentation och specifikationer finns på kinesiska och engelska i docs/ och docs/i18n/.

## Licens och erkännanden

Se LICENSE i repositoryn; publicerad på npm som dsh-context-hub.

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](../../../README.md)

