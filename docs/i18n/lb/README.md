[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Ee Plugin deen Kompaktioun, Erënnerung an Insights an engem eenzege DSH-Bundel zesumme bréngt: installéiert eemol, reines ESM JavaScript op dem Host ouni Build Schrëtt, a Daten déi an lokal SQLite gespäichert ginn.

## Features

- Gedächtnis: am Schrëtt/Ende extrahéiert de aktuelle Modell strukturéiert Erënnerungen déi 5 Qualitéitskriterien passéieren ier se op SQLite geschriwwen ginn
- Erënneren: Hybrid Schlësselwuert + FTS5 Trigramm Scoring mat Synonym Expansioun, Skalagewichtung a Zäitverfall, optional kombinéiert mat Vektorähnlechkeet; an de nächste Schrëtt als Referenz nëmmen injizéiert
- Erhuelungsqualitéit: context_hub_probe Tester Top-k Hit Rate mat selbstgenerierten Ufroen; context_hub _explain gëtt Punkteverdeelungen pro Element
- Gouvernement: Sessioun/Projet/global Niveau, TTL Archivéierung, Kapazitéit Entloossung an Konflikt Ersatz
- Compaction: benotzt natierlech DSH Compaction; mat Compactor: Hub wrappelt et resuméieren() an speichert Resuméer als sichbar Erënnerungen
- Folded-Range Restauratioun: Sicht de ganze Sessionslog inklusive gefouert Ranger, an restauréiert den Originaltext duerch Seq Range, Summary oder reversiblen Entfaltung
- Inzichten an Audit: Kontextfläch a Gesamt Token, Kompositiounsabschlëssung, Ausgangsreserv, Waasserzeechen, gefouert Beräicher, rezent Kompaktéierung, Erënnerungskomposition, Messageindex, Käschtecurve, Soft Delete, Auditketten an JSON Export
- Hard Budget: eng eenzeg Erënnerungsinjektioun gëtt op 1200 Token an 4000 ms begrenzt; bei Timeout gëtt näischt Injektioun an nëmmen Erënnerungstimeout registréiert

## Schnell Start

Installatioun (npm, schlanken Bundel): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oder iwwer Marketplace -> Add Index -> Context Hub; lokal Verzeichnisser a.tgz Archiven mat Ofhängegkeeten ginn och ënnerstëtzt.
Reload no der Editioun Quelle ouni nei Installatioun: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommandoen: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`.

## D'Erfuerderunge

DeepSeek Harness mat Bündelunterstützung; Node.js/npm fir Installatioun; lokal Vektoren brauchen `cd embed && npm install --ignore-scripts`.

## Notzen

- `parameters` / `output.schema` am ctx.tools.register muss standard JSON Schema (Array `required: [...]`) sinn.
- Déi komplett Dokumentatioun an d'Spezifikatiounen sinn op vereinfachtem Chinesesch a Englesch ënner docs/ an docs/i18n/ verfügbar.

## Lizenz & Kreditt

Kuckt LICENSE am Repository; publizéiert op npm als dsh-context-hub.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

