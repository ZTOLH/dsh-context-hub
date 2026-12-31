[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Concentrador de contexto

Un complemento que reúne compactación, memoria e coñecementos nun único paquete de DSH: instala unha vez, JavaScript puro ESM no host sen ningún paso de compilación e datos almacenados en SQLite local.

## Características

- Memoria: á quenda/final, o modelo actual extrae memorias estruturadas que superan 5 criterios de calidade antes de ser escritas en SQLite
- Recorda: palabra clave híbrida + puntuación de trigrama FTS5 con expansión de sinónimos, ponderación de alcance e decaimento temporal, combinado opcionalmente con semellanza vectorial; inxectado no seguinte paso só como referencia
- Calidade de recuperación: context_hub_probe proba a taxa de acertos da top-k con consultas xeradas por si mesmo; context_hub_explain proporciona desgloses de puntuación por elemento
- Gobernanza: niveis de sesión/proxecto/globais, arquivo de TTL, eliminación de capacidades e conflitos
- Compactación: reutiliza a compactación nativa de DSH; con compactador: concentrador envolve resume() e almacena resumos como memorias que se poden buscar
- Restauración do intervalo dobrado: busca no rexistro completo da sesión, incluídos os intervalos dobrados, e restaura o texto orixinal por intervalo de secuencias, resumo ou desdobramento reversible
- Insights e auditoría: superficie do contexto e tokens totais, desglose da composición, reserva de saída, marca de auga, intervalos dobrados, compactación recente, composición da memoria, índice de mensaxes, curva de custos, eliminación suave, cadea de auditoría e exportación JSON
- Orzamento duro: unha única inxección de recordatorio está limitada a 1200 tokens e 4000 ms; no tempo de espera non se inxecta nada e só se rexistra o tempo de espera de recuperación

## Comezo rápido

Instalación (npm, paquete slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ou a través de Marketplace -> Engadir índice -> Context Hub; Tamén se admiten directorios locais e arquivos.tgz con dependencias.
Recarga despois de editar a fonte sen reinstalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comandos: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Requisitos

Arnés DeepSeek con soporte para paquetes; Node.js/npm para a instalación; os vectores locais requiren `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` en ctx.tools.register debe ser un esquema JSON estándar (matriz `required: [...]`).
- A documentación e as especificacións completas están dispoñibles en chinés simplificado e inglés en docs/ e docs/i18n/.

## Licencias e créditos

Ver LICENZA no repositorio; publicado en npm como dsh-context-hub.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

