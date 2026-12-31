[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Ee Plugin deen Verdichtung, Gedächtnis an Abléck an engem eenzegen DSH Bündel bréngt: Installéiert eemol, pure ESM JavaScript um Host ouni Bauschrëtt, an Daten déi a lokal SQLite gespäichert sinn.

## Features

- Erënnerung: um Tour / Enn extrahéiert den aktuelle Modell strukturéiert Erënnerungen déi 5 Qualitéitskriterien passéieren ier se op SQLite geschriwwe ginn
- Réckruff: Hybrid Schlësselwuert + FTS5 Trigram Scoring mat Synonym Expansioun, Ëmfang Gewiicht an Zäit Zerfall, optional kombinéiert mat Vecteure Ähnlechkeet; injizéiert an den nächste Schrëtt nëmmen als Referenz
- Retrieval Qualitéit: context_hub_probe Tester Top-k Hit Taux mat Self-generéiert Ufroen; context_hub_explain gëtt pro-Artikel Score Decompte
- Gouvernance: Sessioun/Projet/global Niveauen, TTL Archivéieren, Kapazitéit Eviction a Konflikt ersat
- Verdichtung: benotzt nativ DSH Verdichtung; mat compactor: Hub et wraps summarize () a Geschäfter Zesummefaassungen als searchable Erënnerungen
- Folded Range Restauratioun: sicht de ganze Sessiounslog mat geklappte Beräicher, a restauréiert den originelle Text no seq Range, Resumé oder reversibel Ausklappen
- Abléck an Audit: Kontext Uewerfläch an Total Tokens, Zesummesetzung Decompte, Ausgangsreserve, Waasserzeechen, geklappte Beräicher, rezent Verdichtung, Erënnerung Zesummesetzung, Message Index, Käschtekurve, mëll läschen, Audit Kette an JSON Export
- Hard Budget: eng eenzeg Réckruffinjektioun ass op 1200 Tokens a 4000 ms ofgeschloss; beim Timeout gëtt näischt injizéiert an nëmmen d'Erënnerung-Timeout gëtt protokolléiert

## Schnell Start

Installéieren (npm, schlank Bündel): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oder iwwer Maartplaz -> Index addéieren -> Kontext Hub; lokal Telefonsbicher an.tgz Archiven mat Ofhängegkeeten ginn och ënnerstëtzt.
Reload no der Redaktioun vun der Quell ouni nei z'installéieren: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommandoen: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## D'Erfuerderunge

DeepSeek Harness mat Bundle Support; Node.js/npm fir Installatioun; lokal Vecteure verlaangen `cd embed && npm install --ignore-scripts`.

## Notzen

- `parameters` / `output.schema` an ctx.tools.register muss Standard JSON Schema (Array `required: [...]`) sinn.
- Voll Dokumentatioun a Spezifikatioune sinn op vereinfacht Chinesesch an Englesch ënner docs/ an docs/i18n/ verfügbar.

## Lizenz & Kreditt

Kuckt d'LIZENS am Repository; publizéiert op npm als dsh-context-hub.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

