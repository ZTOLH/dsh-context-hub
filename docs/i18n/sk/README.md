[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontextové centrum

Jeden doplnok, ktorý spája zhutnenie, pamäť a prehľad v jednom balíku DSH: nainštalujte raz, čistý JavaScript ESM na hostiteľovi bez kroku zostavovania a údaje uložené v lokálnom SQLite.

## Vytváranie

- Pamäť: na prelome/konci aktuálny model extrahuje štruktúrované pamäte, ktoré pred zápisom do SQLite spĺňajú 5 kritérií kvality
- Pripomeňme si: hybridné kľúčové slovo + hodnotenie trigramov FTS5 s rozšírením synonym, vážením rozsahu a poklesom v čase, voliteľne v kombinácii s vektorovou podobnosťou; vstrekne do ďalšieho kroku len ako referenciu
- Kvalita získavania: context_hub_probe testuje mieru úspešnosti top-k pomocou samostatne generovaných dotazov; context_hub_explain poskytuje rozpis skóre podľa jednotlivých položiek
- Správa: relácia/projekt/globálne úrovne, archivácia TTL, vysťahovanie kapacity a nahradenie konfliktov
- Zhutňovanie: opätovne používa natívne zhutňovanie DSH; s compactor: hub zabalí sum() a uloží sumáre ako prehľadávateľné pamäte
- Obnova zloženého rozsahu: prehľadá celý protokol relácie vrátane zložených rozsahov a obnoví pôvodný text podľa nasledujúceho rozsahu, súhrnu alebo reverzibilného rozvinutia
- Štatistiky a audit: kontextový povrch a celkové tokeny, členenie zloženia, výstupná rezerva, vodoznak, zložené rozsahy, nedávne zhutnenie, zloženie pamäte, index správ, nákladová krivka, mäkké vymazanie, reťazec auditu a export JSON
- Tvrdý rozpočet: jedna injekcia na stiahnutie je obmedzená na 1200 tokenov a 4000 ms; po uplynutí časového limitu sa nič nevloží a zaznamená sa iba časový limit vyvolania

## Rýchly začiatok

Inštalácia (npm, tenký balík): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Alebo cez Marketplace -> Pridať index -> Kontextové centrum; Podporované sú aj lokálne adresáre a.tgz archívy so závislosťami.
Opätovné načítanie po úprave zdroja bez preinštalovania: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Príkazy: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Požiadavky

Postroj DeepSeek s podporou zväzku; Node.js/npm na inštaláciu; lokálne vektory vyžadujú `cd embed && npm install --ignore-scripts`.

## Poznámky

- `parameters` / `output.schema` v ctx.tools.register musí byť štandardná schéma JSON (pole `required: [...]`).
- Úplná dokumentácia a špecifikácie sú dostupné v zjednodušenej čínštine a angličtine pod docs/ a docs/i18n/.

## Licencia a kreditné prostriedky

Pozrite si LICENCIU v úložisku; zverejnené na npm ako dsh-context-hub.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

