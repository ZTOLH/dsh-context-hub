[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Context Hub

Yek plugin ku compaction, bîra û insights bi hev re di yek bundle DSH: sazkirina carekê, saf ESM JavaScript li ser mêvandarê bi tu gavê build, û daneyên li SQLite herêmî veşartin.

## Taybetî

- Bîranîn: li turn / dawiya, modela niha extracts bîranînên ava ku derbas 5 pîvanên quality berî ku ji bo SQLite nivîsandin
- Bîranîn: keyword hybrid + FTS5 trigram scoring bi berfirehkirina hevbeş, weighting qada û têkçûna dem, optionally tevlihev bi wekheviya vector; injected nav pêngavê de li jêr tenê wek referansê
- Quality Retrieval: testên context_hub_probe top-k rêjeya hit bi queries self-generated; context_hub _ explain dide per-item score breakdowns
- Rêveberî: rûniştin / proje / astên gerdûnî, arşîvkirina TTL, derxistina kapasîteyê û şerê li şûna
- Compaction: reuses native compaction DSH; bi compactor: hub ew wrap summarize (() û dikanên summaries wek bîranînên lêgerînê
- Folded-range restoration: lêgerînên di log rûniştinê de bi tevahî di nav wan de cur be cur, û restores text original by seq range, summary or reversible unfold
- Nêrîn û audit: rûyê têgehê û tokên tevahî, dabeşkirina pêkhateyê, rezervên encamê, watermark, rêzeyên hilweşandî, kompakbûna dawî, pêkhatina bîra xwe, endeksê peyamê, qereqola mesrefê, jêbirinê nerm, zincîra audit û JSON export
- Budceya hişk: yek derziyê bîranînê li 1200 tokens û 4000 ms tê girtin; di demjimêrê de tiştek nayê derz kirin û tenê dema bîranîn tê tomarkirin

## Destpêkirina Zû

Install (npm, pakêta slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
An jî bi rêya Marketplace -> Add Index -> Context Hub; navnîşanên herêmî û arşîvên.tgz ên ku girêdayî ne jî tên piştgirîkirin.
Piştî guherandina çavkaniyê bêyî nûvekirinê careke din bar bike: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ferman: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Pêdiviyên

DeepSeek Harness bi piştgiriya bundle; Node.js / npm ji bo sazkirinê; Vectorên herêmî `cd embed && npm install --ignore-scripts` dixwazin.

## Notên

- `parameters` / `output.schema` di ctx.tools.register de divê standard JSON Schema be (array `required: [...]`).
- Belge û taybetmendiyên temam bi Çînî ya hêsankirî û Ingilîzî li jêr docs/ û docs/ i18n/ peyda dibin.

## License & Credits

Li ser npm wek dsh-context-hub hate weşandin.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

