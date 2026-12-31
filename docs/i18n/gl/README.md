[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un complemento que reúne compactación, memoria e información nun único paquete DSH: instala unha vez, JavaScript ESM puro no host sen paso de construción e datos almacenados en SQLite local.

## Características

- Memoria: ao final, o modelo actual extrae memorias estruturadas que pasan 5 criterios de calidade antes de ser escritos en SQLite
- Recorda: palabra clave híbrida + puntuación do trigrama FTS5 con expansión sinónima, ponderación de alcance e desintegración temporal, combinada opcionalmente coa semellanza vectorial; inxectado no seguinte paso só como referencia
- Calidade de recuperación: context_hub_probe testa a taxa máxima de aciertos con consultas auto-generadas; context_hub _ explain proporciona desgloses de puntuación por elemento
- Gobernación: niveis de sesión/proxecto/global, arquivamento TTL, desaloxo de capacidade e substitución de conflitos
- Compactación: reutiliza a compactación nativa de DSH; con compactador: o núcleo envolve resumir e almacena resumos como memorias buscadas
- Restauración de rango dobrado: busca o rexistro completo da sesión, incluíndo os rangos dobrados, e restaura o texto orixinal por rango seq, resumo ou desdobramento reversible
- Insights e auditoría: tokens de superficie e total de contexto, desglose da composición, reserva de saída, marca d'água, rangos dobrados, compactación recente, composición da memoria, índice de mensaxes, curva de custo, eliminación suave, cadea de auditoría e exportación JSON
- Hard budget: unha única inxección de recall está limitada a 1200 tokens e 4000 ms; no timeout nada é inxectado e só se rexistra o recall-timeout

## Comezo rápido

Instalar (npm, paquete fino): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ou a través de Marketplace -> Add Index -> Context Hub; tamén se admiten directorios locais e arquivos.tgz con dependencias.
Recargar despois de editar a fonte sen reinstalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comando: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Requisitos

DeepSeek Harness con soporte de paquetes; Node.js/npm para a instalación; os vectores locais requiren `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` en ctx.tools.register debe ser o esquema JSON estándar (array `required: [...]`).
- A documentación completa e as especificacións están dispoñibles en chinés simplificado e inglés en docs/ e docs/ i18n/.

## Licencias e créditos

Ver LICENCIA no repositorio; publicado en npm como dsh-context-hub.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

