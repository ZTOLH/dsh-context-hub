[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontextový stredisko

Jeden plugin, ktorý spojí kompakciu, pamäť a analýzy do jedného balíka DSH: nainštaluj sa raz, čisté ESM JavaScript na hostiteľe bez kroku kompilácie a dáta sú uložené v lokálnej SQLite

## Vytváranie

- Pamäť: pri zmene alebo konci, aktuálny model extrahuje štrukturované pamäti, ktoré prejdú 5 kritérií kvality, predtým ako budú uložené do SQLite
- Spomienková funkcia: hybridná škála klúčových slov + FTS5 trigramu s rozšírením synonym, váhovým rozsahom a časovou dekadou, voľne kombinovaná s vektorovou podobnosťou; vložená do nasledujúceho kroku ako referenčná informácia iba
- Kvalita výsledkov: testuje context_hub_probe úspešnosť top-k základných dotazov pomocou samostatne generovaných dotazov; context_hub_explain poskytuje rozbor hodnôt pre jednotlivé položky
- Správa: úrovne sesíon, projektu a globálneho úrovne, archívovanie TTL, odstránenie kapacity a riešenie konfliktov prevádzkujú
- Zjednodušenie: využíva natívne kompresné DSH; pri použití kompaktora: hub obaluje summarize() a ukladá zhrnutia ako hľadateľné pamäťové údaje
- Vrátenie rozsahu zahraneného rozsahu: vyhľadávajú celý log sesie vrátane zahranených rozsahov a obnovuje pôvodný text podľa rozsahu sérií, zhrnutia alebo obráteného rozbalenia
- Základné informácie a audit: povrch kontextu a celkové počty tokenov, rozbor zostavov, rezervácia výstupu, vodná čiarica, zahrané rozsahy, posledné kompresie, zostav pamäti, index správ, kúpová křivka, mierne odstránenie, auditová reťazica a export do JSON
- Tvarový limit: jedna injekcia spomínania je ohraničená na 1200 tokenov a 4000 ms; pri prekročení času sa nič neinjektuje a zaznamenáva sa iba časový čas prekročenia

## Rýchly začiatok

Inštalácia (npm, tenký balík): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Alebo cez Marketplace -> Pridať index -> Context Hub; lokálne adresáre a.tgz archívy s závislosťami sú tiež podporované.
Obnovenie po úprave zdrojov bez znovu inštalovania: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Príkazy: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Požiadavky

Profilový nástroj DeepSeek s podporou balíkov; Node.js/npm pre inštaláciu; lokálne vektory vyžadujú `cd embed && npm install --ignore-scripts`

## Poznámky

- `parameters` / `output.schema` v ctx.tools.register musia byť štandardný JSON Schema (pole `required: [...]`)
- Plná dokumentácia a specifikácie sú dostupné v jednoduchom čínskom a anglickom jazyku v priebehu docs/ a docs/i18n/.

## Licencia a kreditné prostriedky

Pozrite si LICENSE v repozitárii; publikované na npm ako dsh-context-hub.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

