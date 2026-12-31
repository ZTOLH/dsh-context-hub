[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un plugin que pòrta compactacion, memòria e coneissenças ensems dins un sol bundle DSH: installar un còp, pur ESM JavaScript sus l'òste sens pas de construccion, e donadas servadas dins SQLite local.

## Caracteristicas

- Memòria: al virar/fin, lo modèl actual extrach las memòrias estructuradas que passan 5 critèris de qualitat abans d'èsser escrichas a SQLite
- Recòrdi: mot clau ibrid + FTS5 trigramacion amb espandiment sinonim, ponderacion de l'espandiment e degradacion del temps, combinat opcionalament amb vector similaritat; injectat dins la fasa seguenta coma referéncia sonque
- Qualitat de recuperacion: testes context_hub_probe percentatge de succès top-k amb de requèstas auto-generadas; context_hub _explain dona per item una despartida dels punts
- Governança: sesilha/projècte/nivèus globals, archivi TTL, deslocalizacion de la capacitat e remplaçament dels conflictes
- Compactacion: utiliza la compactacion nativa de DSH; amb compactor: enròda resumís e garda los resumits coma memòrias que se pòdon cercar
- Restauracion de l'interval dobèrt: recèrca lo jornal complet de la sesilha comprenent los intervals dobèrt, e restaura lo tèxte original per interval seq, resumit o desvolopament reversible
- Informacions e auditoria: superfícia de contèxte e totals, desagregacion de composicion, resèrva d'exportacion, marca d'aiga, intervals doblats, compactacion recenta, composicion de memòria, indici de messatge, corba de còst, supression suau, cadena d'auditoria e exportacion JSON
- Hard budget: una sola injeccion de remembrament es plafonada a 1200 tokens e 4000 ms; al temps d'arrèst res es pas injectat e solament lo temps d'interrupcion es registrat

## Començament rapid

Installar (npm, gropament prim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O via Marketplace -> Add Index -> Context Hub; los directòris locals e archius.tgz amb las dependéncias son tanben suportats.
Cargar de nòu après aver modificat la font sens tornar installar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Las comandas: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Requèstas

DeepSeek Harness amb lo supòrt de bundle; Node.js/npm per l'installacion; los vectors locals exigisson `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` dins ctx.tools.register deu èsser l'esquema JSON estandard (array `required: [...]`).
- La documentacion completa e las especificacions son disponiblas en chinés simplificat e anglés jos docs/ e docs/ i18n/.

## Licéncia e credits

Vejatz LICENÇA dins lo repertòri; publicat sus npm coma dsh-context-hub.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

