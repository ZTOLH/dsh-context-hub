[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Contenido le nu'ukul t'aan

Le plugin ku ts'o'okole' u proporciona compactación, memoria yéetel perspectivas ti' jump'éel paquete DSH único: instalar una sola vez, JavaScript ESM puro en el host sin paso de construcción y datos almacenados en SQLite local.

## Características

- Memoria: a sucesivamente / final, le modelo actual extrae memorias estructuradas que pasan 5 criterios calidad antes de ser escrito a SQLite
- Recall: palabra clave híbrida + puntuación trigrama FTS5 yéetel expansión sinónimo, ponderación alcance y decadencia tiempo, opcionalmente combinado con similitud vectorial; inyectado ti' le siguiente paso bey referencia solamente
- Calidad recuperación: context_hub_probe prueba le tasa u top-k hits yéetel consultas autogeneradas; context_Hub_Explain proporciona desgloses puntuación por elemento
- Gobierno: niveles sesión/proyecto/global, archivo TTL, expulsión capacidad yéetel supersede conflicto
- Compactación: reutiliza le compactación DSH nativa; yéetel compactador: hub envuelve summarize() y almacena los resúmenes como memorias buscables
- Restauración intervalo plegado: busca le registro sesión completa incluyendo intervalos plegados, yéetel restaura texto original por rango seq, resumen wa despliegue reversible
- Insights yéetel auditoría: superficie contexto y tokens totales, desglose composición, reserva salida, marca u agua, rangos plegados, compactación reciente, composición memoria, índice mensajes, curva costes, borrado suave, cadena auditoría yéetel exportación JSON
- Presupuesto duro: jump'éel inyección recall única ku limita a 1200 tokens yéetel 4000 ms; ti' le tiempo límite, ma' u inyectado nada y solo se registra el tiempo límite de la llamada

## Inicio rápido

Instalar (npm, paquete delgado): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Wa a través de Marketplace -> Añadir Índice -> Context Hub; también se admiten directorios locales yéetel archivos.tgz con dependencias.
Recargar después de editar fuente sin reinstalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comand `/context-hub compact` o `/context-hub status` s:, `/context-hub review`, TZP `/context-hub forget/supersede/audit/log/export` 2Z, T3Z.

## Requisitos

DeepSeek Arnés yéetel apoyo a paquete; Node.js / npm utia'al u instalación; vectores locales requieren `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` en ctx.tools.register debe ser esquema JSON estándar (array `required: [...]`).
- Le documentación yéetel le especificaciones completas están disponibles ti' chino simplificado yéetel inglés bajo docs/ y docs /i18n/.

## Licencia & Créditos

Le repositorio ku ts'o'ok publicado ti' npm bey dsh-context-hub.

---

Para u ma'alo'ob detalles, capturas pantalla yéetel documentación completa, consulte le [Chino simplificado completo README](../../../README.md)

