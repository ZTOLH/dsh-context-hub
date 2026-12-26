[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un plugin que reünís compactacion, memòria e insights en un sol bundle DSH: installare una sola vegada, pur ESM JavaScript sul host sens pas cap de pas de construccion, e las donadas amagadas dins SQLite local.

## Caracteristicas

- Memòria: al torn/fin, lo modèl actual extrach las memòrias estructuradas que passan 5 critèris de qualitat abans d'èsser escrichas a SQLite
- Recòrda: mot clau ibrida + FTS5 trigrama de puntuacion amb expansion sinonim, ponderacion de l'escala e decadéncia del temps, combinada opcionalament amb similituds vectorialas; injectat dins la passada seguenta coma referéncia solament
- Qualitat de recuperacion: context_hub_probe tèsta la taxa de succès superior-k amb las consultas auto-generatas; context_hub _explain dona de despartiments de puntuacions per element
- Governança: session/projècte/niveaux globals, arquivatge de TTL, desvolopament de la capacitat e substitucion dels conflictes
- Compaccion: utiliza de còps la compactacion nativa DSH; amb compactor: hub empacha resumire() e almacena los resums coma memòrias cercables
- Restauracion de rang doblat: cerca lo registre complet de la session, inclusent d'aire doblat, e restaura lo tèxte original per interval seq, resumit o desvolopament reversibla
- Introduccions e audit: superfícia de contèxte e tokens totals, despartiment de la composicion, reserva de sortida, marca d'aiga, intervals doblats, compactacion recenta, composicion de memòria, index del messatge, corba de cost, borrada soft, cadena d'audit e exportacion de JSON
- Prestacion dura: una sola injeccion de remembrança es limitada a 1200 tokens e 4000 ms; en temps de temps pas d'injeccion e solament lo temps de remembrance es enregistrat

## Començament rapid

Installacion (npm, grop de compausats): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O per Marketplace -> Add Index -> Context Hub; los directòris locals e los archius.tgz amb dependéncias son tanben suportats.
Relòtge après la modificacion font sens reinstalar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Los comandaments: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Requèstas

DeepSeek Harness amb suport de bundle; Node.js/npm per l'installacion; vectors locals requèran `cd embed && npm install --ignore-scripts`.

## Notas

- `parameters` / `output.schema` dins ctx.tools.register deu èsser JSON Schema standard (array `required: [...]`).
- La documentacion complèta e las especificacions son disponiblas en chinés simplificat e anglés jos docs/ e docs/i18n/.

## Licéncia e credits

Veire LICENCE dins lo repositòri; publicat en npm coma dsh-context-hub.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

