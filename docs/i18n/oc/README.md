[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Un ensamblador que reünís la compactacion, la memòria e las coneissenças dins un sol paquet DSH: installacion un còp, JavaScript ESM pur sus l'òste sens pas d'estapa de construccion, e de donadas emmagazinadas dins SQLite local.

## Caracteristicas

- Memòria: al torn/fin, lo modèl actual extrach de memòrias estructuradas que passan 5 critèris de qualitat abans d'èsser escrichas sus SQLite
- Remembrar: mot clau ibrid + puntuacion de trigrama FTS5 amb expansion de sinonims, ponderacion de portada e decadéncia del temps, opcionalament combinat amb similitud vectoriala; injectat dins l'estapa seguenta coma referéncia solament
- Qualitat de recuperacion: context_hub_probe tèsta lo taus de capitada top-k amb de requèstas autogeneradas; context_hub_explain dona de descomposicions de las nòtas per element
- Governança: nivèls de sesilha/projècte/global, archivament TTL, deslotjament de capacitat e conflicte remplaçan
- Compactacion: reutiliza la compactacion DSH nativa; amb compactor: hub enrotla summarize() e emmagazina los resumits coma de memòrias cercablas
- Restauracion de gamma plegada: recèrca lo jornal complet de sesilha inclusent las gammas plegadas, e restaura lo tèxte original per gamma de seguida, resumit o desplegament reversible
- Apercebuts e auditoria: superfícia de contèxte e getons totals, descomposicion de composicion, resèrva de sortida, filigrana, intervals plegats, compactacion recenta, composicion de memòria, indici de messatge, corba de còst, supression doça, cadena d'auditoria e exportacion JSON
- Budgèt dur: una sola injeccion de rapèl es limitada a 1200 getons e 4000 ms; al temps d'espèra res es pas injectat e sonque lo temps d'espèra de rapèl es enregistrat

## Començament rapid

Installar (npm, paquet prim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O via Marketplace -> Add Index -> Context Hub; los repertòris locals e los archius.tgz amb de dependéncias son tanben suportats.
Tornatz cargar après modificar la font sens tornar installar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comandas: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Requèstas

Arnès DeepSeek amb supòrt de paquet; Node.js/npm per l'installacion; los vectors locals demandan `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` dins ctx.tools.register deu èsser un esquema JSON estandard (matriç `required: [...]`).
- La documentacion e las especificacions completas son disponiblas en chinés simplificat e en anglés jos docs/ e docs/i18n/.

## Licéncia e credits

Vejatz LICÈNCIA dins lo depaus; publicat sus npm coma dsh-context-hub.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

