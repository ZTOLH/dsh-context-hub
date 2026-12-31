[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un plugin que pòrta compactacion, memòria e coneissenças dins un sol paquet DSH: installa una sola vegada, pur ESM JavaScript sus l'òste sens pas de construccion, e donadas estocadas en SQLite local.

## Caracteristicas

- Memòria: a la fin, lo modèl actual extrach las memòrias estructuradas que passan 5 critèris de qualitat abans d'èsser escrichas a SQLite
- Recòrds: mot clau ibrid + FTS5 trigramacion amb expansion sinonima, ponderacion de l'escop e decadéncia del temps, combinat opcionalament amb semblança vectoriala; injectat dins la fasa seguenta coma referéncia sonque
- Qualitat de recuperacion: testes context_hub_probe taux de succès top-k amb requèstas auto-generadas; context_hub _explain dona per item despartit dels punts
- Governança: session/projècte/nivèus globals, archivi TTL, deslocalizacion de la capacitat e remplaçament dels conflictes
- Compactacion: utiliza la compactacion nativa de DSH; amb compactor: enròda resumís e garda los resumits coma memòrias que se pòdon cercar
- Restauracion de la portada doblada: cerca lo jornal de session complet, e restaure lo tèxte original per portada, resumit o desvolopament reversible
- Indicacions e audit: superfícia de contèxte e totalas, desagregacion de composicion, resèrva d'exportacion, marca d'aiga, intervals doblats, compactacion recenta, composicion de memòria, indici de messatge, corba de còst, supression suau, cadena d'audit e exportacion JSON
- Hard budget: una sola injeccion de remembrament es plafonada a 1200 tokens e 4000 ms; al temps d'arrèst res es pas injectat e solament lo temps d'arribada es enregistrat

## Començament rapid

Installar (npm, gropament prim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O via Marketplace -> Ajustar Index -> Context Hub; los directòris locals e archius.tgz amb las dependéncias son tanben sostenguts.
Cargar de nòu après aver modificat la font sens tornar installar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comanda: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Requèstas

DeepSeek Harness amb supòrt de bundle; Node.js/npm per l'installacion; los vectors locals exigisson `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` dins ctx.tools.register deu èsser l'esquema JSON estandard (array `required: [...]`).
- La documentacion e las especificacions complèxas son disponiblas en chinés simplificat e anglés jos docs/ e docs/ i18n/.

## Licéncia e credits

Vejatz LICENÇA dins lo repositori; publicat sus npm coma dsh-context-hub.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

