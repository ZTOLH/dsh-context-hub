[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · **Dansk** · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Konteksthub

Én plugin der samler kontekstkomprimering, hukommelse og indsigt i én pakke til DeepSeek Harness (DSH): én gangs installation, ren ESM JavaScript på værten uden build, data i lokal SQLite.

## Hovedfunktioner

- Hukommelse: ved turn/end udtrækker den aktuelle model strukturerede minder, der gennemgår 5 kvalitetskriterier før de gemmes i SQLite
- Hentning: hybridscoring nøgleord + FTS5 trigram med synonymudvidelse, områdevægte og tidsforfald, eventuelt med vektorlighed; indsættes i næste trin som 'kun til reference'
- Komprimering: bruger DSH's indbyggede kompaktering; ved compactor: hub omslutter summarize() og gemmer resuméer som søgbare minder
- Gendannelse: søg i hele loggen inklusive sammenfoldede afsnit, gendan efter seq-interval, efter resumé eller omvendelig unfold i N trin
- Indsigt og revision: tokenforbrug, vandmærke, hukommelsessammensætning, blød sletning, revisionskæde, JSON-eksport, relationsgraf og beskedindeks
- Strengt budget: grænse på 1200 tokens og 4000 ms pr. hentning; panel på 7 sprog med øjeblikkeligt skift

## Hurtig start

Installation (npm, slim-pakke): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Eller via Marketplace → Add Index → Context Hub; understøtter også lokal mappe eller .tgz med afhængigheder.
Genindlæsning efter kildeændring uden geninstallation: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommandoer: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Systemkrav

DeepSeek Harness med pakkestøtte; Node.js/npm til installation; lokale vektorer kræver `cd embed && npm install --ignore-scripts`.

## Noter

- `parameters` / `output.schema` i ctx.tools.register skal være standard JSON Schema (array `required: [...]`).
- Fuld dokumentation og specifikationer findes på kinesisk og engelsk i docs/ og docs/i18n/.

## Licens og kreditering

Se LICENSE i repositoryet; udgivet på npm som dsh-context-hub.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](../../../README.md)

