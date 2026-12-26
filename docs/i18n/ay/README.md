[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Un plugin qupatx mä DSH bundle-n ch'amachañ, mä memoria ukat mä conocimiento apsutap uñacht'aya: instalación una sola vez, puro ESM JavaScript en el host sin construcción paso alguno y datos almacenados en local SQLite.

## Características

- Memoria: at turn/end, ukaw mä modeloxa, mä memorian jan walt'äwinak lurat 5 criterios de calidad pasani uka memorías estructuradas-ax SQLite-r irpañataki
- Recall: palabra clave híbrida + FTS5 trigrama puntuación, sinónimo expansion, scope weighting y tiempo decaimiento, opcionalmente combinado con vector similaridad; insertado en el siguiente paso como referencia solamente
- Recuperación de calidad: context_hub_probe prueba top-k hit rate con consultas autogeneradas; context_Hub_explain da por ítem puntuaciones desglosadas
- Gobierno: sesión/proyecto/nivel global, TTL archivonx, capacidad desalojo ukat conflicto supersede
- Compactación: ukatachawayi nativo DSH compactación; compactor: hub-arux summarize() arunak sarxi, ukat summary-anak mä memorian jak'achasiñaw lurta
- Restablecimiento de rango plegado: busca el registro completo del período de sesión incluyendo los intervalos plegados, y restaura el texto original por seq range, resumen o reversible despliegue
- Insights and audit: contexto superficie ukat tokens totales, composición desglose, salida reserva, marca de agua, pliegos rangos, compactación reciente, memoria composición, mensaje índice, costo curva, soft delete, audit chain y JSON export
- Hard budget: recall injection simplex 1200 tokens y 4000 ms; timeout-ax janiw inyectado utjkiti, recall-timeout-akiw log'ata

## Inicio Rápido

Instalar (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ukhapatx Mercado -> Añadir índice -> Context Hub; ukatakiw yanapt'awayi directorios locales ukat.tgz archivonaka dependencias ukanakamp'a.
Recargar después de editar el código sin volver a instalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Uka comandos: `/context-hub compact`, `/context-hub status`,`/context-hub review`,

## Requerimientos

DeepSeek Harness bundle-t'aqa; Node.js/npm ukata; vectores localesax `cd embed && npm install --ignore-scripts` akat lurapxi.

## Nota

- `parameters` / `output.schema` en ctx.tools.register debe ser estándar JSON Schema (array `required: [...]`).
- Documentación ukat especificaciones completas utji chinés simplificadon, inglésan docs/ y docs /i18n/.

## Licencia & Créditos

Qhurun LICENSE ukata; uka archivox npm-an dsh-context-hub sasaw uñt'ata.

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

