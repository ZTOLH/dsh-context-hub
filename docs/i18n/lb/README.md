[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Ee Plugin deen Kompaktioun, Erënnerung an Abléck zesumme bréngt an engem eenzege DSH Bundle: installéiert eemol, reng ESM JavaScript um Host ouni Build Schrëtt, an Daten déi a lokaler SQLite gespäichert sinn.

## Features

- Gedächtnis: um Enn extrahéiert de aktuelle Modell strukturéiert Erënnerungen déi 5 Qualitéitskriterien passéieren ier se an SQLite geschriwwe ginn
- Erënnerung: Hybrid Schlësselwuert + FTS5 Trigramm Scoring mat synonymer Expansioun, Ëmfangsgewiicht an Zäitzerfall, optional kombinéiert mat Vektor Ähnlechkeet; nëmmen als Referenz an den nächste Schrëtt agefouert
- Qualitéit vun der Erhuelung: context_hub_probe test top-k Trefferquote mat selwer generéierte Ufroen; context_hub _ explain gëtt pro Element Score Breakdowns
- Gouvernance: Sessioun/Projet/global Niveauen, TTL-Archivéierung, Kapazitéitsausweisung a Konflikt ersetzen
- Kompaktioun: benotzt natierlech DSH Kompaktioun; mat Compactor: Hub et wickelt resuméieren an späichert Resuméen als sichtbar Erënnerungen
- Folded-Range Restauratioun: Sicht de komplette Sessiounsprotokoll inklusiv gefaltene Beräicher, a restauréiert den originelle Text duerch seq Range, Resumé oder reversibelt Entwécklung
- Insights an Audit: Kontextoberfläche an allgemeng Token, Kompositiounsopdeelung, Ausgabreserve, Waassermark, gefaltene Beräicher, rezent Kompaktioun, Gedächtniskompositioun, Message Index, Käschtekurve, Soft Delete, Audit Kette an JSON Export
- Hard Budget: eng eenzeg Erënnerungsinjektioun ass limitéiert op 1200 Token an 4000 ms; bei der Timeout gëtt näischt injizéiert an nëmmen d'Erënnerung-Timeout gëtt loggéiert

## Schnell Start

Installéieren (npm, Slim Bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oder iwwer Marketplace -> Add Index -> Context Hub; lokal Verzeechnes an.tgz Archiven mat Ofhängegkeeten ginn och ënnerstëtzt.
Reload no Ännerung vun der Quell ouni nei ze installéieren: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommandoen: `/context-hub compact`, `/context-hub status`, ZDP2Z, ZPP3Z.

## D'Erfuerderunge

DeepSeek Harness mat Bündel Ënnerstëtzung; Node.js / npm fir Installatioun; lokal Vektoren erfuerderen `cd embed && npm install --ignore-scripts`.

## Notzen

- `parameters` / `output.schema` an ctx.tools.register muss standard JSON Schema sinn (Array `required: [...]`).
- Déi vollstänneg Dokumentatioun an d' Spezifikatioune sinn op vereinfacht Chinesesch an Englesch ënner docs/ an docs/i18n/ verfügbar.

## Lizenz & Kreditt

Kuckt LICENSE am Repository; publizéiert op npm als dsh-context-hub.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

