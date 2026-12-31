[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Jeden plugin, ktorý spája kompaktnosť, pamäť a vnímky do jedného balíka DSH: inštalácia raz, čistý ESM JavaScript na hostite bez stupňa výstavby a údaje uložené v lokálnom SQLite.

## Vytváranie

- Pamäť: v závere/konci aktuálny model extrahuje štruktúrované pamäti, ktoré prechádzajú 5 kritériami kvality pred tým, ako ich napíše SQLite
- Naznávacie informácie: hybridné kľúčové slovo + FTS5 trigramové skóre s synonymným rozšírením, vážením rozsahu a časovým rozpadom, prípadne kombinované s vektorovou podobnosťou; vstreknuté do ďalšieho kroku len ako referenčné údaje
- Kvalita odberu: testy context_hub_probe s top-k hitom pomocou vlastne generovaných dotazov; context_hub _ explain poskytuje rozpätie skóre na položku
- Riadenie: posedenie/projekt/globalné úrovne, archivovanie TTL, vylúčenie kapacít a nahradenie konfliktov
- Kompakcia: opätovne využíva pôvodné kompaktovanie DSH; s kompaktérom: hub sa zavesí zhrnutie() a ukladá zhrnutia ako vyhľadateľné spomienky
- Obnova zloženej diaľky: vyhľadáva celý protokol zasedania vrátane zložených diaľok a obnovuje pôvodný text podľa sekvenčného diaľky, súhrnu alebo reverzibilného rozširovania
- Úhľad a audit: povrch kontextu a celkový tokeny, rozloženie zloženia, výstupný rezervátor, vodné značky, sklopené rozsahu, nedávna kompaktácia, kompozícia pamäte, index správy, krivka nákladov, soft delete, audítorský reťazec a vývoz JSON
- Tvrdý rozpočet: jeden injekčný výhľad je obmedzený na 1200 tokens a 4000 ms; pri odkladaní času sa nič neinjektuje a zaznamenáva sa len časový odkladanie.

## Rýchly začiatok

Instalacia (npm, škrtý balík): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Alebo prostredníctvom Marketplace -> Add Index -> Context Hub; podporujú sa aj miestne adresáre a archívy.tgz s závislosťami.
Pridanie po úpravách zdroj bez znovuinstaľovania: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Príkazy: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Požiadavky

DeepSeek Harness s podporou balíka; Node.js/npm na inštaláciu; lokálne vektory vyžadujú `cd embed && npm install --ignore-scripts`.

## Poznámky

- `parameters` / `output.schema` v ctx.tools.register musí byť štandardný schéma JSON (smer `required: [...]`).
- Kompletná dokumentácia a špecifikácie sú k dispozícii v zjednodušenom čínskom a anglickom jazyku pod písmenami doc/ a doc/i18n/.

## Licencia a kreditné prostriedky

Pozri LICENSE v repositóriu; publikované na npm ako dsh-context-hub.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

