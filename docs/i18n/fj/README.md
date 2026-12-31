[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Na iYaya ni Veitaratara

E dua na plugin e kauta mai na compaction, vakanananu kei na railesuvi vata ena dua na DSH bundle: vakacurumi vakadua, savasava ESM JavaScript ena mataveilawa ka sega ni tara na ikalawa, kei na itukutuku maroroi ena SQLite ni vanua.

## iTuvatuva

- Nanuma: ena gauna ni sausaumi/icavacava, na ivakaraitaki oqo extracts na vakanananu e tuvanaki ka ra lako 5 ivakatagedegede ni ituvaki ni bera ni volai ki na SQLite
- Nanuma lesu: vosa bibi hybrid + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Na ituvaki ni kena vakalesui mai: context_hub_probe vakatovolei top-k na kena isau ena queries e bulia ga vakataki koya; context_hub _ vakamacalataka solia na parokaramu ni sikoa me baleta na iyaya
- Veiliutaki: gauna/tarataravaki/veika e vuravura raraba, maroroi ni TTL, na kena sega ni vakayagataki na kaukauwa ni vakacoko kei na kena sosomitaki na veileti
- Compaction: reuses na nodra compaction ni DSH; vata kei na compactor: hub e vauca na ivakamacala lekaleka (() ka maroroya na ivakamaca me vaka na vakanananu vakasaqaqara
- Vakalesui mai ni folded-range: vakasaqara na taucoko ni gauna ni log oka kina na folded ranges, ka vakalesuya mai na itukutuku taumada ena seq range, iotioti ni ivakamacala se rawa ni unfold
- Na railesu kei na vakadidike: ivolanikalou ni vanua kei na kena taucoko, na kena tuvani na itutu, na iyau maroroi, na waiwai, na iyatu e sa vakacevaruru, na kena cakacakataki ena dua na gauna lekaleka ga oqo, na itutu ni vakanananu, na itukutuku ni itukutuku, na isau ni curve, na bokoci vakamalua, na jeke ni vakadidike kei na JSON.
- Hard budget: e dua na isosomi ni vakananumi e capped ena 1200 tokens kei na 4000 ms; ena gauna ni timeout e sega ni injected ka sa logged ga na nanuma-timeout

## Tekivu totolo

Vakacuruma (npm, na iwiliwili lailai): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Se ena Marketplace -> Add Index -> Context Hub; na ivolavakarau ni vanua kei na.tgz na itukutuku makawa vata kei na dependencies e tokoni talega.
Vakacuruma tale ni oti na kena vakavinakataki na ivurevure ka sega ni vakatikori tale: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Na ivak `/context-hub compact` ar `/context-hub status` o:, `/context-hub review`, ZTF2 `/context-hub forget/supersede/audit/log/export` Z, ZTH3Z.

## Na ka e gadrevi

DeepSeek Harness vata kei na veitokoni ni bundle; Node.js/npm me baleta na kena vakacurumi; vectors ni vanua e gadrevi kina na `cd embed && npm install --ignore-scripts`.

## iVakamacala

- Na `parameters` / `output.schema` ena ctx.tools.register e dodonu me na ivakarau ni JSON Schema (array `required: [...]`).
- E vakarautaki tu na itukutuku taucoko kei na ivakamacala ena vosa vaka- Jaina rawarawa kei na vosa Vakavalagi ena docs/ kei na docs/ i18n/.

## Laivani & iTaukei

Raica na LICENSE ena repository; tabaki ena npm me vaka na dsh-context-hub.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

