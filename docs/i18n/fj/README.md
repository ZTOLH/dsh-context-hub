[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

E dua na plugin e kauta mai na compaction, vakanananu kei na railesuvi vata ena dua na DSH bundle: vakacurumi vakadua, savasava ESM JavaScript ena mataveilawa ka sega ni tara na ikalawa, kei na itukutuku maroroi ena SQLite ni vanua.

## iTuvatuva

- Nanuma: ena vuki/ivakataotioti, na ivakaraitaki ni gauna oqo extracts structured memories that pass 5 quality criteria before being written to SQLite
- Nanuma lesu: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Na ituvaki ni kena vakalesui mai: context_hub_probe vakatovotovo top-k na kena isau ena queries ga vakataki ira; context_hub _ explain e solia na parokaramu ni sikoa ena dua na iyaya
- Veiliutaki: gauna/tarataravaki/veitarataravi raraba, TTL archiving, capacity eviction and conflict supersede
- Compaction: reuses na itaukei ni DSH compaction; vata kei na compactor: hub it wraps summarize (() and stores summaries as searchable memories
- Vakalesui mai ni folded-range: vaqaqara na log taucoko ni gauna oka kina na folded ranges, ka vakalesuya mai na itukutuku taumada ena seq range, summary or reversible unfold
- Railesuvi kei na vakadidike: vanua ni veitalanoa kei na iwiliwili taucoko ni ivakatakilakila, kena wasei na ituvatuva, maroroi ni curuiloma, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Hard budget: e dua ga na icurucuru ni vakananumi sa capped ena 1200 tokens kei na 4000 ms; ena gauna ni timeout e sega ni injected ka walega ni vakananumi-timeout e logged

## Tekivu totolo

Vakacuruma (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Se ena Marketplace -> Add Index -> Context Hub; e tokoni tale ga na ivolavakarau ni vanua kei na.tgz archive vata kei na dependencies.
Reload ni oti na kena veisautaki na ivurevure ka sega ni reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Na ivakaro: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Na ka e gadrevi

DeepSeek Harness vata kei na veitokoni ni bundle; Node.js/npm me baleta na kena vakacurumi; vectors ni vanua e gadrevi kina na `cd embed && npm install --ignore-scripts`.

## iVakamacala

- Na `parameters` / `output.schema` ena ctx.tools.register e dodonu me ivakarau ni JSON Schema (array `required: [...]`).
- E vakarautaki tu na itukutuku taucoko kei na ivakamacala ena vosa vakaJaina rawarawa kei na vosa Vakavalagi ena docs/ kei na docs/ i18n/.

## Laivani & iTaukei

Raica na LICENSE ena repository; tabaki ena npm me dsh-context-hub.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

