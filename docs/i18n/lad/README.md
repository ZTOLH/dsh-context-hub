[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Sentro de Kontesto

Un solo plugin ke unye kompresion, memoria i análisis en un bundle de DSH: instalar una vez, JavaScript ESM puro en el host sin build, datos en SQLite lokal.

## Karakteristikas

- Memoria: en turn/end el modelo aktivo estrae memorias estructuradas ke pasan 5 kriterios de kalidad antes de ir a SQLite
- Rekuperasion: puntaje híbrido de keyword + FTS5 trigram kon sinonimos, peso de ambito i desenso temporal, opcionalmente similaridad vektorial; se inyeksa al siguiente paso komo «solo referensia»
- Kompresion: usa la nativa de DSH; kon compactor: hub envuelve summarize() i guarda resumenes komo memorias buskables
- Restorasion: buska en el log kompleto inkluyendo rangos plegados, restora por rango seq, resumen o unfold reversible
- Análisis i auditoria: tokens, watermark, komposision de memoria, borrado suave, kadena de auditoria, eksport JSON, grafo i índice de mensajes
- Presupuesto estrikto: 1200 tokens i 4000 ms por rekuperasion; panel en 7 linguas kon kambio instantaneo

## Empieso Rapido

Instalar (npm, pakete slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O por Marketplace → Add Index → Context Hub; tambien karpeta lokal o.tgz kon dependensias.
Rekargar tras editar kodigo sin reinstalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandos: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Rekizitos

DeepSeek Harness kon soporte de bundle; Node.js/npm; vektores lokalos requieren `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` en ctx.tools.register deben ser JSON Schema estandar (arreglo `required: [...]`).
- Dokumentasion kompleta i espesifikaciones en chino simplifikado i ingles en docs/ i docs/i18n/.

## Lisensia i Rekonosimiento

Ver LICENSE en el repozitorio; publikado en npm komo dsh-context-hub.

---

Para mas detalyos, imajes i dokumentasion kompleta, mirar el [README Kompleto en Chino Simplifikado](../../../README.md)

