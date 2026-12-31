[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hub de Contexto

Un único plugin que une compactación, memoria e insights nun único bundle DSH: instalar unha vez, JavaScript puro ESM no hospede sen paso de compilación, e datos gardados en SQLite local

## Características

- Memoria: no momento da vez ou final, o modelo actual extrae membro estruturado que pasa cinco criterios de calidade antes de ser gardado en SQLite
- Recuerdo: pontuación híbrida de palabras clave + FTS5 trigram con expansión de sinónimos, ponderación de escopo e decaimento temporal, opcionalmente combinada con similaridade vectorial; inxectada no paso seguinte como referencia só
- Calidade de recuperación: os testes do context_hub_probe meden a taxa de acerto top-k con consultas auto-geradas; o context_hub_explain ofrece desgloses por elemento
- Gobernance: niveis de sesión/proxecto/global, arxeo TTL, evicção de capacidade e resolución de conflicto prevalecen
- Compacción: reuse da compacción nativa DSH; con compactor: o hub engade summarize() e garda os resumos como memoria buscable
- Restauración de rango dobrado: realiza busca no log completo da sesión incluso nos ramos dobrados e restaura o texto orixinal polo rango de secuencia, resumo ou desdobrado reversíbel
- Insights e auditoría: superficie do contexto e tokens totais, desglose da composición, reserva de saída, marca de agua, rango dobrado, compacción reciente, composición da memoria, índice de mensaxe, curva de custo, eliminación suxerta, cadea de auditoría e exportación en JSON
- Orde fixa: unha inyección de recollección é limitada a 1200 tokens e 4000 ms; en tempo de espera non se inxeica nada e só se rexistra o tempo de espera da recollección

## Comezo rápido

Instalación (npm, paquete compacto): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ou por Marketplace -> Engadir Índice -> Context Hub; tamén se admite directorios locais e arquivos.tgz con dependencias.
Recarga despois de editar a fonte sen reinstalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comandos: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Requisitos

DeepSeek Harness con soporte de paquete; Node.js/npm para instalación; vectores locais requiren `cd embed && npm install --ignore-scripts`

## Notas

- `parameters` / `output.schema` no ctx.tools.register deben ser esquema JSON estándar (array `required: [...]`)
- A documentación e especificacións están dispoñibles en xinés simplificado e inglés no docs/ e docs/i18n/.

## Licencias e créditos

Consulte a licenza no repositorio; publicada no npm como dsh-context-hub.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

