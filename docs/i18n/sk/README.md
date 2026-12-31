[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Jeden plugin, ktorý spája kompaktnosť, pamäť a poznatky do jedného balíka DSH: inštalácia raz, čistý ESM JavaScript na hostiteľovi bez stavebného kroku a dáta uložené v lokálnom SQLite.

## Vytváranie

- Pamäť: pri otáčaní / konci súčasný model extrahuje štruktúrované pamäte, ktoré prechádzajú 5 kritériami kvality pred napísaním do SQLite
- Spomenutie: hybridné kľúčové slovo + FTS5 trigramové skóre s synonymom expanzie, vážením rozsahu a časovým rozpadom, voliteľne kombinované s vektorovou podobnosťou; vložené do ďalšieho kroku len ako odkaz
- Kvalita vyhľadávania: context_hub_probe testuje top-k hit rate s vlastnými generovanými dotazmi; context_hub _explain poskytuje rozčlenenie skóre na položku
- Riadenie: schôdza/projekt/globálne úrovne, archivácia TTL, vysťahovanie kapacity a nahradenie konfliktov
- Kompakcia: opätovné použitie pôvodnej kompakcie DSH; s kompaktérom: hub to obaluje súhrn (() a ukladá súhrny ako vyhľadateľné spomienky
- Obnovenie so sklopeným rozsahom: vyhľadáva celý denník relácie vrátane sklopených rozsahov a obnovuje pôvodný text podľa sekvenčného rozsahu, súhrnu alebo reverzibilného rozloženia
- Údaje a audit: kontextový povrch a celkové tokeny, členenie zloženia, výstupná rezerva, vodná značka, sklopené rozsahy, nedávna zhutnotenosť, zloženie pamäte, index správ, krivka nákladov, soft delete, reťaz auditu a export JSON
- Tvrdý rozpočet: jedna injekcia odvolania je obmedzená na 1200 žetónov a 4000 ms; pri time-out nie je vstreknuté nič a zaznamenáva sa len recall-time-out

## Rýchly začiatok

Inštalácia (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Alebo prostredníctvom Marketplace -> Add Index -> Context Hub; lokálne adresáre a.tgz archívy s závislosťami sú tiež podporované.
Preložiť po úprave zdroja bez reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Príkazy: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Požiadavky

DeepSeek Harness s podporou balíkov; Node.js/npm na inštaláciu; lokálne vektory vyžadujú `cd embed && npm install --ignore-scripts`.

## Poznámky

- `parameters` / `output.schema` v ctx.tools.register musí byť štandardná schéma JSON (množstvo `required: [...]`).
- Úplná dokumentácia a špecifikácie sú k dispozícii v zjednodušenej čínštine a angličtine pod docs/ a docs/ i18n/.

## Licencia a kreditné prostriedky

Pozri LICENCIA v úložisku; zverejnené na npm ako dsh-context-hub.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

