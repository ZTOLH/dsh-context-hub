[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · **Svenska** · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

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

