[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Een Plugin, wat Kompaktion, Speicher an Einsicht verband, op e einzige DSH-Verpackung: installéiert e Mal, reiner ESM-JavaScript am Host, ohne Build-Schritt, an Daten gespeichert an lokal SQLite.

## Features

- Speicher: an der Runde/Ende extrahiert d'aktuellen Modell strukturierte Erinnerungen, déi 5 Qualitätskriterien erfüllt, bevor se an SQLite geschriwwen gëtt
- Erinnerung: hybrider Schlüsselwort + FTS5 Trigramm-Score mat Synonymerweiterung, Umfangs-Weighting an Zeitabnahme, optional kombiniert mat Vektor-ähnlichkeit; injizéiert an d'Nëtsch Schritt als Referenz allein
- Qualité vun der Retrëffung: context_hub_probe testet d'Hit-Rate fir top-k mat selbste Generéiert Query; context_hub_explain liefert Breakdown vun der Score pro Element
- Governance: Session/Project/Global Eben, TTL Archivierung, Kapazitätswäschter an Konfliktsuperposition sinn d'Geschwër
- Compaction: benotzt d'native DSH-Compaction; mat Compactor: Hub umhüllt summarize() an speichert d'Summarize als suchbare Méi
- Wiederherstellung vun gefalteten Bereichen: sicht d'Gesamtsessionlog, eischlësse gefaltete Bereiche, an wäert den ursprünglichen Text d'Nach Seq Range, Summary oder umkehrbarer Unfold
- Einsicht an Audit: Kontext-Oberfläche an Gesamt-Tokens, Zusammensetzung, Ausgabespeicher, Watermark, gefaltete Bereiche, zäitgen Compaction, Speicherzusammensetzung, Nachrichtenindex, Kostenkurve, Soft Delete, Audit-Chain an JSON-Export
- Harte Budget: e Generierung vun Erinnerung is begrenzt op 1200 Tokens an 4000 ms; bei Timeout wird nix injizéiert an nur Erinnerungs-Timestamp loggéiert

## Schnell Start

Installéieren (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oder via Marketplace -> Add Index -> Context Hub; lokal Direktorei an.tgz-Archive mat Abhängigkeite sinn och unterstützt
Neulade nach Bearbeitung vun der Quelle ohne Wiederinstalléieren: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Befehle: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## D'Erfuerderunge

DeepSeek Harness mat Bundle-Unterstützung; Node.js/npm fir Installéier; lokal Vektore benotzen `cd embed && npm install --ignore-scripts`

## Notzen

- `parameters` / `output.schema` an ctx.tools.register muss Standard JSON Schema (Array `required: [...]`) sinn
- D'Volle Dokumentation an Spezifikatiounen sinn verfuegbar an den Vereinigten Staaten an Simplified Chinese under docs/ an docs/i18n/.

## Lizenz & Kreditt

Sech d'LICENSE an der Repository; veröffentlecht an npm als dsh-context-hub.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

