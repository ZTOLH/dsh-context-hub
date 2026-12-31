[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Peteĩ plugin omoirũva'ekue compacción, memoria ha información peteĩ paquete DSH-pe: instalaje peteĩ jey, JavaScript ESM purúpe host-pe ndaipórihápe etapa de construcción, ha dato oñeñongatuva'ekue SQLite local-pe.

## Mba'eporã

- Memoria: pukukue/pa'ũme, modelo ko'ãga omohendáva memoria oñemohendava ohasáva 5 criterio de calidad-pe ha ojehai mboyve SQLite-pe
- Emomandu'a: ñe'ẽmbyru hybrida + FTS5 trigrama puntuación expansión sinonimada, peso de alcance ha tiempo decadencia, opcionalmente combinado con similitud vector; inyectado al siguiente paso como referencia solamente
- Jehupytyporã: context_hub_probe omotenonde tesapyso top-k jehupytyha umi jeporandu ojejapóva ijeheguiete; context_hub _explain ome'ẽ puntuación ñemohenda elemento-pe
- Gobernanza: sesión/proyecto/nive global, archivado TTL, desalojo capacidad ha conflicto ñemongu'e
- Compacción: oipuru jey compacción DSH nativo; con compactor: hub ojopy resumen() ha omohendáva resumido memoria-ramo
- Ñembopyahu ñembosarái: oheka sesión pukukue, umi ñembosarairõ ñembosarasýva ndive, ha omopu'ã jey texto original range secuencia, resumen térã reversible reve
- Ñemohenda ha ñemuha: superficie contexto ha tokens totais, ñemohenda ñemboja'o, reserva de salida, marca de agua, gama pyti'a, compacción reciente, composición de memoria, índice de mensaje, curva de costo, soft delete, cadena de auditoría ha exportación JSON
- presupuesto duro: peteĩ inyección de recuerdo ojehupytýva 1200 token ha 4000 ms; tiempo muerto-pe ndaipóri mba'eve ojehepyme'ẽva ha ojehaíva rememombe'u tiempo límite añoite

## Oñepyrũ pya'e

Instalación (npm, paquete ipya'e): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
térã Marketplace -> Add Index -> Context Hub rupi; umi directorio local ha archivo.tgz oguerekóva dependencia avei oñepytyvõ.
Ojehupytyjey jehaijey ñemuha: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ñe'ẽnguéra: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Requisitos

DeepSeek Harness ñepytyvõva'erã; Node.js/npm ñemohenda; vector local oikotevẽ `cd embed && npm install --ignore-scripts`.

## Ñemohenda:

- `parameters` / `output.schema` ctx.tools.register-pe ha'eva'erã peteĩ esquema JSON estándar (array `required: [...]`).
- Documentación ha especificaciones ipukúva oĩha chino ha inglés simplificado-pe doc/ ha doc/i18n/.

## Licencia & Créditos rehegua

Ehecha LICENCE pe repositorio-pe; ojeikuaauka npm-pe dsh-context-hub ramo.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

