[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · **Norsk bokmål** · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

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

