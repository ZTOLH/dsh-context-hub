[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Mä plugin ukax compactación, memoria ukatx amuyt'awinak mayacht'i mä paquete DSH ukaru: mä kutiw instalatäni, JavaScript ESM purak host ukan jan luräwimpi, ukatx datos almacenados en SQLite local.

## Características

- Amtaña: tukuyawi/ tukusiwinxa, jichha modelox amtanak apsuwimpiwa, ukax 5 aski amtawinak phuqhi SQLite ukaru qillqañat nayrjaxa
- Amuyasiñataki: Keyword híbrido + FTS5 trigram puntuación expansión sinónima, peso de alcance y tiempo de desintegración, opcionalmente combinado con similitud vectorial; ukjamasti akax mä referencia ukjamakiw qhipïr pasaruxa
- Qhipürutxa, akax mä aski wakichäwiwa: may maya chiqanak uñakipañataki.
- Gobierno: sesion/proyecto/niveles globales, TTL archivado, desalojo de capacidad ukatx conflicto ukanaka
- Compactación: reutiliza nativa compactación DSH; con compactador: hub sumariza (sumazamiento) y almacena resúmenes como memorias de búsqueda
- Qhiptaña: qillqata uñakipawi, qhiptaña qillqawinaka uñakipawina.
- Uñt'awinaka ukat uñakipawinaka: uñakipañanaka, uñakipañanakata, uñakipawi t'aqanuqaña, mistuñ wakichäwi, uma chimpu, p'akintat ayllunaka, jichhapach ch'ullqhichaña, amtatayäwi, yatiyäwi index, qhawqha qullqisa, k'achachaña, uñakipaña ukat JSON apsuña
- Jakañ yänaka: maya mayt'asiwixa 1200 token ukat 4000 ms ukhawja; pachax tukuski ukhax janiw kunas mayt'asiti, ukatx pachanakakiw amtasiski

## Inicio Rápido

Instalar (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Jan ukax Marketplace -> Add Index -> Context Hub; directorios locales ukat archivos.tgz ukanakamp dependencias ukanakar yanapt'atarakiwa.
Jani wakichata wakichäwi qhipatxa wasitat jist'araña: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kamachinakax akanakawa: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Requerimientos

DeepSeek Harness ukamp yanapt'äwimp chinthapit; Node.js/npm wakichata instalación; vectores locales `cd embed && npm install --ignore-scripts` wakisiri.

## Nota

- `parameters` / `output.schema` ukanx ctx.tools.register ukax JSON Schema estándar ukjamäñapawa (array `required: [...]`).
- Taqi documentonakampi, especificaciones ukanakampix chino simplificado ukat inglés arunakanw utji: docs/ ukat docs/ i18n/.

## Licencia & Créditos

Uñt'ama LICENCIA ukanxa; npm ukan uñt'ayata dsh-context-hub.

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

