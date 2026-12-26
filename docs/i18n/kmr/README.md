[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Pluginek ku kompaktî, bîranîn û têgihîştina di yek paketa DSH de bi hev re tîne: carekê saz bike, JavaScriptê ESM-ê paqij li hostê bêyî gavên avakirina, û daneyên di SQLite ya herêmî de ne.

## Taybetî

- Memorî: di turn/end, model niha ji bîranînên strukturê ku derbas 5 pîvanên kalîteyê berî ku ji bo nivîsandinê SQLite derxîne
- Bîrxistin: keyword hybrid + FTS5 trigram score bi berfirehkirina synonym, giraniya bandorê û demî deca, optionally bi vector similarity tevlihev; di avêtina paşîn de wek referans tenê
- Quality veguhastina: context_hub_probe test top-k hit rêjeya bi lêpirsînên xwe-ji çêkirinê; context_hub _explain dide per item score breakdowns
- Rêveberiya: rûniştin/projekt/bi asta global, arşîvkirina TTL, derxistina kapasîteyan û rakirina pevçûnê
- Compaction: reuses native DSH compaction; bi compactor: hub ew wrapps summate() û depo summaries wek bîranînên lêgerîna
- Restore-range-folded: lêgerîna di logeya rûniştinê de bi temamî, di nav de range-sold, û restores text original ji aliyê range seq, summary an reversible vekirî
- Dîmen û audit: surface context û tokens total, breakdown tevlîhev, reserve encam, watermark, range folded, compaction dawî, composition memory, indeks mesajê, curve cost, soft delete, audit zincîra û JSON export
- Budceya dijwar: yek serlêdana remokê bi 1200 tokens û 4000 ms tê sînor kirin; di timeout de tiştek neyê înjektirkirin û tenê remok-timeout tê tomar kirin

## Destpêkirina Zû

Install (npm, pakêta slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
An jî bi rêya Marketplace -> Add Index -> Context Hub; directories herêmî û.tgz arşîvên bi girêdayî jî piştgirî ne.
Berbijarina piştî guherandinê çavkaniya bêyî ku ji nû ve saz bike: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ferman: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`.

## Pêdiviyên

DeepSeek Harness bi piştgiriya bundle; Node.js / npm ji bo sazkirinê; vectors herêmî pêwîst `cd embed && npm install --ignore-scripts`.

## Notên

- `parameters` / `output.schema` di ctx.tools.register de divê standard JSON Schema (serûnek `required: [...]`) be.
- Belge û taybetmendiyên temam bi Çînî û Îngilîzî ya Simplified di doc/ û doc/i18n/ de amade ne.

## License & Credits

Li License di depoyê de; npm wek dsh-context-hub weşandin.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

