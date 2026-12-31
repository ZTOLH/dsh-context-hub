[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hub de contexto

Huk plugin, compactación, memoria y datoswan uj DSH pakallapi: huk kutilla instalasqa, ESM JavaScript purina hostpi mana ima ruwaypis kanchu, local SQLite nisqapi ima ima ima waqaychasqa.

## Imaynatan

- Memory: turn/end, kay modeloqa extrae memories estructuradas 5 criterios de calidadta pasaqkunata SQLite-man qelqaspa
- Yuyay: hybrid keyword + FTS5 trigram puntuación sinonim expansión, alcance ponderado y tiempo decaimiento, opcional combinado con vector similaridad; inyectado en el siguiente paso como referencia solamente
- Qhapaq kay: context_hub_probe test top-k hit rate; context_hub _explain nisqaqa ima kaqkunapas puntapi t'ikrasqa
- Gobierno: sesion/proyecto/niveles globales, TTL archivado, capacidad de desalojo y conflicto suplente
- Compactación: DSH compactación nativo; compactadorwan: hub, sumariyta junt'an (y) y almacena resúmenes como memorias buscables
- P'akisqa t'aqana: tukuy qillqata maskan, p'akisqa tarikunatapas, chantá ñawpa qillqasqata kutinmanta kutichin, qhellipi, p'akichisqa tarikunatapis.
- Imaymana yachaykuna, audit: allpa, tukuy tokenkuna, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Hard budget: huk kutillapi 1200 tokenwan 4000 ms nisqawan ch'aqwachin; timeout nisqata mana imapas churakunchu, recall-timeout nisqatallataq qillqasqa.

## Imaynatataq qallariy

Ruraq kay (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Chayri Marketplace -> Add Index -> Context Hub; local directories y.tgz archives con dependencias nisqata yanapanapaq.
Ruraqpa chaninchasqanta mana waskhachispa kutichiy: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kamachiykuna: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Imaynanchus

DeepSeek Harness, paquete yanapaywan; Node.js/npm instalaypaq; local vectores `cd embed && npm install --ignore-scripts` mañakun.

## Qelqasqa

- `parameters` / `output.schema` ctx.tools.register nisqaqa kanan JSON Schema (array `required: [...]`) nisqan.
- Kay documentota, especificacionesta ima, chinés simplificado nisqawan ingles simipi docs/ y docs/ i18n/ nisqapi tarinki.

## Licenciakuna & Creditos

Licencia nisqapi qhaway; npmpi dsh-context-hub nisqawan qillqachisqa.

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

