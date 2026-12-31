[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Peteĩ plugin ombojoajúva compactación, memoria ha mba'ekuaarã peteĩ DSH atýpe: oñemoĩ peteĩ jey, purísimo ESM JavaScript pe hosting-pe ndaipórihápe tembiapo ñemopu'ã, ha umi dato oñeñongatúva SQLite local-pe.

## Mba'eporã

- Mandu'a: oñemoambuévo / omohu'ãvo, pe modelo ko'ágãgua omboyke mandu'a oñemohendapyréva ohasáva 5 criterio de calidad ojehai mboyve SQLite-pe
- Ñemomandu'a: ñe'ẽñemi híbrido + FTS5 trigrama puntuación sinónimo expansión, peso ámbito ha tiempo decaimiento, opcionalmente ojoajúva vector similitud; oñemoinge paso siguiente-pe referencia ramo añónte
- Jehupytyrâ jejuhu: context_hub_probe test top-k hit rate umi porandu ijeheguíva; context_hub _explain ome'ê mba'e'oka rendápe
- Gobernación: sesión/proyecto/niveles globales, archivo TTL, desalojo capacidad ha conflicto omyengoviáva
- Compactación: oipurujey compactación DSH nativo; compactor ndive: hub ombojere resumen ha oñongatu resumen mandu'a ojehekaháicha
- Ñembopyahu ojejopyva'ekue: oheka sesión tuichakue, oikehápe umi ojejapóva, ha omohendajey jehaipy ñepyrũmby ojehapykueho rire, resumen térã ñemboja'o ojehecháva
- Ojekuaa ha ojehecha: superficie de contexto ha token total, desglose de composición, reserva de salida, marca de agua, rangos plegados, compactación reciente, composición de memoria, índice mensaje, curva costo, soft delete, cadena de auditoría ha exportación JSON
- Presupuesto ijetu'úva: peteï injección de recuerdo ojejoko 1200 token ha 4000 ms; tiempo muerto jave ndojehechái mba'eve ha tiempo muerto jehaipyre añónte

## Oñepyrũ pya'e

Oñemoĩ (npm, bundle hakúva): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Térã Marketplace -> Add Index -> Context Hub rupive; umi directorio local ha archivo.tgz oguerekóva dependencia avei ojeipytyvõ.
Emyenyhẽ je'epyre embohekopyahu rire: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Umi mando: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Requisitos

DeepSeek Harness oipytyvõva bundle; Node.js/npm oñemohenda hag̃ua; umi vector local oikotevẽ `cd embed && npm install --ignore-scripts`.

## Ñemohenda:

- `parameters` / `output.schema` ctx.tools.register-pe ha'eva'erã JSON Schema estándar (matriz `required: [...]`).
- Documentación ha especificaciones henyhẽva oĩ chino simplificado ha inglés-pe docs/ ha docs/ i18n/.

## Licencia & Créditos rehegua

Ehecha LICENSE repository-pe; ojeikuaauka npm dsh-context-hub ramo.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

