[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Konteksthub

Én plugin som samler kontekstkomprimering, minne og innsikt i én pakke for DeepSeek Harness (DSH): én gangs installasjon, ren ESM JavaScript på vertssiden uten bygg, data i lokal SQLite.

## Hovedfunksjoner

- Minne: ved turn/end trekker gjeldende modell ut strukturerte minner som går gjennom 5 kvalitetskriterier før de lagres i SQLite
- Henting: hybridpoengsum nøkkelord + FTS5 trigram med synonymutvidelse, områdevekter og tidsforfall, eventuelt med vektorlikhet; injiseres i neste steg som 'kun til referanse'
- Komprimering: bruker DSHs innebygde kompaktering; ved compactor: hub omslutter summarize() og lagrer oppsummeringer som søkbare minner
- Gjenoppretting: søk i hele loggen inkludert sammenfoldede deler, gjenopprett etter seq-intervall, etter oppsummering eller omvendelig unfold i N steg
- Innsikt og revisjon: tokenforbruk, vannmerke, minnesammensetning, myk sletting, revisjonskjede, JSON-eksport, relasjonsgraf og meldingsindeks
- Strengt budsjett: grense på 1200 tokens og 4000 ms per henting; panel på 7 språk med umiddelbart bytte

## Hurtigstart

Installasjon (npm, slim-pakke): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Eller via Marketplace → Add Index → Context Hub; støtter også lokal mappe eller .tgz med avhengigheter.
Last inn på nytt etter kildeendring uten reinstallasjon: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommandoer: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Systemkrav

DeepSeek Harness med pakkestøtte; Node.js/npm for installasjon; lokale vektorer krever `cd embed && npm install --ignore-scripts`.

## Merknader

- `parameters` / `output.schema` i ctx.tools.register må være standard JSON Schema (matrise `required: [...]`).
- Full dokumentasjon og spesifikasjoner finnes på kinesisk og engelsk i docs/ og docs/i18n/.

## Lisens og kredittering

Se LICENSE i repositoriet; publisert på npm som dsh-context-hub.

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](../../../README.md)

