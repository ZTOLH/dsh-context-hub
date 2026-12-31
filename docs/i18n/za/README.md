[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Cungjsim Vwnzgingq

Plugin ndeu gemh gizyad, gizgeiq caeuq gizcawx haeh DSH bundle: saeuq ndeu, ESM JavaScript mbouj saeuq build, saeuq SQLite.

## Sawfungz

- Geiq: turn/end model gizgeiq ndei, 5 gizcawx gvaq cingq saeuq SQLite
- Cawx: keyword + FTS5 trigram, sinonim, gizfaenh, mbouj ndaej vektor; cingq gizbouq
- Yad: yungh compaction DSH, compactor: hub saeuq summarize()
- Cawx gizgeiq: gizlog mbouj ndaej, seq, resumen, unfold
- Cawx caeuq giemq: token, watermark, geiq, log, JSON export
- Gizhung 1200 token, 4000 ms; 7 vah gizbengq

## Sijmiz Daegbied

Saisofuongz: `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Roxneix Marketplace → Add Index → Context Hub.
Gengq ginfuenz: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Gizhaeh: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Sawjyauzgiuz

DSH bundle; Node.js/npm; vektor saeuq `cd embed && npm install --ignore-scripts`.

## Cingjgeiz

- `parameters` / `output.schema` saeuq JSON Schema (`required: [...]`).
- Vwnzsaenq youq docs/ caeuq docs/i18n/.

## Cingzsaep caeuq Gunghcienz

Yiemq LICENSE; npm `dsh-context-hub`.

---

Gyawj haeh saedsaeh, dozsiengz caeuq vwnzsaenq daegbied, yiemq [Vahcuengh Genzcienz README](../../../README.md)

