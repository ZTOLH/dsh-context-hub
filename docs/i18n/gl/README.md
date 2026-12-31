[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un plugin que reúne compactación, memoria e ideas nun único paquete DSH: instalar unha vez, JavaScript ESM puro no host sen ningún paso de construción e datos almacenados en SQLite local.

## Características

- Memoria: no turno/fin, o modelo actual extrae memorias estruturadas que pasan 5 criterios de calidade antes de ser escritas en SQLite
- Recordación: palabra clave híbrida + puntuación de trigramas FTS5 con expansión sinónima, ponderación do alcance e decadencia temporal, combinada opcionalmente coa semellanza vectorial; inyectada no seguinte paso só como referencia
- Calidade de recuperación: contextu_hub_probe testes top-k hit rate con consultas auto-generadas; context_hub_explain dá desgloses de puntuación por elemento
- Gobernación: sesións/proxectos/niveis globais, arquivo de TTL, desaloxo de capacidade e substituição dos conflitos
- Compacción: reutiliza compactación DSH nativa; con compactor: hub envuelve resumir() e almacena resumos como memorias buscadas
- Restauración de rango dobrado: busca o rexistro completo da sesión, incluídos os rangos dobrados, e restaura o texto orixinal por rango secuencial, resumo ou desdobramento reversible
- Información e auditoría: superficie de contexto e tokens totais, desglose da composición, reserva de saída, marca de auga, intervalos dobrados, compactación recente, composición de memoria, índice de mensaxes, curva de custos, eliminación suave, cadea de auditoría e exportación de JSON
- Presupuesto duro: unha única inyección de recuperación está limitada a 1200 tokens e 4000 ms; no tempo de espera nada se inxecta e só se rexistra o tempo de retirada

## Comezo rápido

Instalación (npm, paquete fino): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ou a través de Marketplace -> Add Index -> Context Hub; tamén se admiten directorios locais e arquivos.tgz con dependencias.
Recargar despois de editar fonte sen reinstalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Os comandos: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Requisitos

DeepSeek Harness con soporte de paquetes; Node.js/npm para instalación; vectores locais requiren `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` no ctx.tools.register debe ser un esquema JSON estándar (array `required: [...]`).
- A documentación completa e as especificacións están dispoñibles en chino simplificado e inglés baixo docs/ e docs/i18n/.

## Licencias e créditos

Ver LICENCE no repositorio; publicado en npm como dsh-context-hub.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

