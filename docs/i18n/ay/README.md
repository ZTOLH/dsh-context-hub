[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Mä plugin ukax compactación, memoria ukat amuyt'awinak mayacht'i mä sapa DSH paquete ukaru: mä kutiw instalatäni, ESM JavaScript purak host ukan jan luräwimpi, ukatx datos almacenados en SQLite local.

## Características

- Amtaña: turn/end uksanxa, jichha modelox amtanak apst'i, ukax 5 criterios de calidad ukanak apt'i SQLite ukar qillqantayañkama
- Amuyasiñataki: Keyword híbrido + FTS5 trigrama puntuación expansión sinónima, peso del alcance y desintegración temporal, opcionalmente combinada con similitud vectorial; akax mä referencia ukjamakiw qhipa t'aqa tuqirux apkatata
- Qhiptayaña: contex_hub_probe yant'awinaka top-k hit tasa auto generación de consultas ukampi; context_hub_explain uñachayirixa sapa item puntuaciones ukanak churi
- Gobierno: sesion/proyecto/niveles globales, TTL archivado, desalojo de capacidad ukat jan walt'awinakat arxataña
- Compactación: reutiliza la compactación nativa de DSH; con compactador: hub sumariza (suma) y almacena resúmenes como memorias buscadas
- Jisk'achat wakichäwi: taqpacha wakichäw qillqatanak uñakipi, ukjamaraki jisk'achata wakichäwinaka, ukatx nayrïr qillqaw kutkatayasi, juk'achat uñakipäwi jan ukax maysar kutt'ayat uñakipäwirjama
- Uñt'awinaka ukat uñakipawinaka: superficies de contexto ukat tokenes totales, desglose de composición, reserva de salida, marca de agua, rangos plegados, compactación reciente, composición de memoria, índice de mensajes, curva de costos, borrado suave, cadena de auditoría ukat JSON export
- Jark'a qullqi: mä sapa mayt'äwix 1200 fichas ukat 4000 ms ukch'apxiwa; pachanakatx janiw kunas mayt'atäkiti, ukatx pachanakakiw mayt'asixa.

## Inicio Rápido

Wakichata (npm, jisk'a chani): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Jan ukax Marketplace -> Add Index -> Context Hub; directorios locales ukatx archivos.tgz ukanakamp dependencias ukanakax yanapt'atarakiwa.
Jisk'a chimpur wakichata: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amtawinaka: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Requerimientos

DeepSeek Harness ukamp yanapt'äwimpi; Node.js/npm instalación ukataki; vectores locales ukanakax `cd embed && npm install --ignore-scripts` uka mayiña.

## Nota

- Ctx.tools.register ukan `parameters` / `output.schema` ukax JSON Schema estándar ukjamäñapawa (array `required: [...]`).
- Taqpach documentonakampi, especificaciones ukanakampix chino simplificado ukat inglés arunakanw utji: docs/ ukat docs/ i18n/.

## Licencia & Créditos

Uñt'ama LICENCIA ukanxa; npm uksan uñt'ayata dsh-context-hub.

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

