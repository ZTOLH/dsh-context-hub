[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · **Čeština** · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Centrum kontextu

Jeden plugin spojující kompresi kontextu, paměť a přehledy v jednom balíčku pro DeepSeek Harness (DSH): jednorázová instalace, čistý ESM JavaScript na straně hostitele bez sestavení, data v místní SQLite.

## Hlavní funkce

- Paměť: při turn/end aktuální model vytěží strukturované vzpomínky, které projdou 5 kvalitativními kritérii před uložením do SQLite
- Vyvolání: hybridní skórování klíčová slova + FTS5 trigram s rozšířením synonym, váhami oblastí a časovým útlumem, volitelně s vektorovou podobností; vkládáno do dalšího kroku jako 'pouze pro orientaci'
- Komprese: využívá nativní kompaktizaci DSH; u compactor: hub obaluje summarize() a ukládá shrnutí jako prohledávatelné vzpomínky
- Obnovení: prohledávání celého protokolu včetně sbalených úseků, obnovení podle rozsahu seq, podle shrnutí nebo vratitelné unfold na N kroků
- Přehledy a audit: spotřeba tokenů, watermark, složení paměti, měkké mazání, auditní řetězec, export JSON, graf vztahů a index zpráv
- Přísný rozpočet: limit 1200 tokenů a 4000 ms na vyvolání; panel v 7 jazycích s okamžitým přepínáním

## Rychlý start

Instalace (npm, slim balíček): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Nebo přes Marketplace → Add Index → Context Hub; podporován je i místní adresář nebo .tgz se závislostmi.
Znovunačtení po úpravě zdrojů bez přeinstalace: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Příkazy: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Systémové požadavky

DeepSeek Harness s podporou balíčků; Node.js/npm pro instalaci; místní vektory vyžadují `cd embed && npm install --ignore-scripts`.

## Poznámky

- `parameters` / `output.schema` v ctx.tools.register musí být standardní JSON Schema (pole `required: [...]`).
- Úplná dokumentace a specifikace jsou v čínštině a angličtině v docs/ a docs/i18n/.

## Licence a poděkování

Viz LICENSE v repozitáři; vydáno na npm jako dsh-context-hub.

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](../../../README.md)

