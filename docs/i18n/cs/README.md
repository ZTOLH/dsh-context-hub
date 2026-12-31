[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

