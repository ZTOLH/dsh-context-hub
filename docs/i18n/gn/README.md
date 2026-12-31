[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Ñe’ẽjoajuha

Peteĩ plugin ombojoajúva compactación, memoria ha mba'e ojehechavéva peteĩ DSH atýpe: oñemoĩ peteĩ jey, purísimo ESM JavaScript pe host-pe ndaipórihápe tembiapo ñemopu'ã, ha umi dato oñeñongatúva SQLite local-pe.

## Mba'eporã

- Memoria: oñemoambue jave, ko modelo oipe'a umi memoria estructurada ohasáva 5 criterio de calidad ojehai mboyve SQLite-pe
- Ñemomandu'a: ñe'ẽñemi hybrido + FTS5 trigrama puntuación expansión sinónima, peso ámbito ha tiempo decaimiento, opcionalmente ojoajúva vector similitud; oñemoinge paso siguiente-pe referencia ramo añónte
- Jehupytyrã: contex_hub_probe prueba tasa de acierto top-k consulta ijeheguíva; context_hub_explain ome'ẽ mba'e'oka rendakuéra
- Gobernación: sesión/proyecto/niveles globales, archivo TTL, desalojo capacidad ha conflicto omyengoviáva
- Compactación: oipurujey compactación DSH nativo; compactor ndive: hub ojokóva resumir (y) ha ombojeguáva resumen memoria ojehekahápe
- Ñemoĩjey ojejopyva'ekue: oheka sesión pukukue oikehápe umi ojejopy va'ekue, ha omohenda jey jehaipy ypy ojejopy rire, resumen térã ñemboguejy ojejopýva
- Ojekuaa ha ojehecha: superficie contexto ha token total, desglose composición-pe, reserva de salida, marca de agua, rangos plegados, compactación reciente, memoria composición, mensaje índice, curva costo, borrado suave, cadena de auditoría ha exportación JSON
- Presupuesto ijetu'úva: peteĩ injección de recuperación ojejoko 1200 token ha 4000 ms; tiempo muerto jave ndojehechái mba'eve ha memete tiempo muerto jeheka

## Oñepyrũ pya'e

Omoĩ (npm, atã joaju): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Térã Marketplace rupive -> Add Index -> Context Hub; umi directorio local ha archivo.tgz oguerekóva dependencia avei ojeykeko.
Emoĩjey ñemboguapy emoherakuãvo fuente eikekuaa'ỹre: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ñe'ẽngu `/context-hub compact` ér `/context-hub status` a:, `/context-hub review`, ZTF2 `/context-hub forget/supersede/audit/log/export` Z, ZT3Z.

## Requisitos

DeepSeek Harness oipytyvõva bundle; Node.js/npm oñemohenda hag̃ua; umi vector local oikotevẽ `cd embed && npm install --ignore-scripts`.

## Ñemohenda:

- `parameters` / `output.schema` ctx.tools.register-pe ha'eva'erã JSON Schema estándar (matriz `required: [...]`).
- Documentación ha especificaciones henyhẽva oĩ chino simplificado ha inglés-pe, docs/ ha docs/ i18n/ -pe.

## Licencia & Créditos rehegua

Ehecha LICENSE repository-pe; ojeikuaauka npm dsh-context-hub ramo.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

