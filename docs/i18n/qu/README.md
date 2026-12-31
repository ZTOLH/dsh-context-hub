[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Huk plugin, compactacionta, memoriata, yachaykunatapas apamun DSH pakallapi: huk kutilla instalasqa, ESM JavaScript puraq host-pi mana ruwakunchu, hinallataq datos local SQLite-pi waqaychasqa.

## Imaynatan

- Memory: turn/end, kay modeloqa extrae memorias estructuradas 5 criterio de calidad nisqata pasachispa SQLite nisqaman qillqasqa
- Yuyariy: Hybrid keyword + FTS5 trigram scoring synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Recuperación de calidad: context_hub_probe prueba top-k tasa de acierto con consultas generadas por sí mismo; context_hub _explain nisqaqa rikuchin imakunapaq puntapi t'ikrasqanta
- Gobierno: sesion/proyecto/niveles globales, archivo TTL, desalojo de capacidad y conflicto suplente
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories (p'uchukayqa, kaypi t'ikrasqa)
- P'akisqa t'aqa wasikunata allichay: tukuy p'akisqa tiqsimuyuntinpi maskhachin, chaymanta ñawpa qillqasqata allichan.
- Imaynatas qhawanku, imaynatan qhawanku: allpamanta willakuykuna, tukuy willakuykunapas, qillqasqa kaqkuna, imachus qelqakunapi rikhurin chaykunapas, ruwayninmanta willakuykuna.
- Hard budget: huk kutillapi 1200 tokenwan 4000 ms-man chayachin; timeout nisqaqa mana imatapas churakunchu, recall-timeout nisqapim qillqasqa.

## Imaynatataq qallariy

Ruraq kay (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Chayri Marketplace -> Add Index -> Context Hub; local directories y.tgz archives con dependencias nisqaqa yanaparin.
Ruraqpa llamk'apusqanta musuqmanta churay: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kamachiy: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Imaynanchus

DeepSeek Harness nisqa pakallapaq yanapana; Node.js/npm churanapaq; local vectorkuna `cd embed && npm install --ignore-scripts` munasqa.

## Qelqasqa

- `parameters` / `output.schema` en ctx.tools.register kanan tiyan estándar JSON Schema (array `required: [...]`).
- Chaypaqqa, kay documentota, especificaciones nisqakunatapas, chinés simplificado nisqa simipi, inglés simipi ima, docs/ y docs/ i18n/ nisqapi tarinki.

## Licenciakuna & Creditos

Licencia nisqapi qhaway; publicado en npm como dsh-context-hub.

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

