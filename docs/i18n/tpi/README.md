[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Wanpela plugin em i save bungim compaction, memori na save wantaim long wanpela DSH bundle: putim wanpela taim tasol, ESM JavaScript stret long host na no gat wok bilong wokim, na data i stap long SQLite lokal.

## Ol samting

- Memori: long turn/end, nau model i save kisim ol memori we i winim 5 gutpela mak bilong em pastaim na raitim long SQLite
- Remind: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Gutpela pasin bilong painim ol tok: context_hub_probe test top-k hit rate wantaim ol askim em yet i kamapim; context_hub _ explain i givim score long wanwan item
- Gavman: sesen/project/global lain, TTL arkim, kapasiti eviction na kros pait i senis
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Folded-range restoration: i save painim long olgeta log bilong sesi wantaim ol folded ranges, na restore original teks long seq range, summary or reversible unfold
- Insait na audit: ol tokens bilong sait na total, komposisen, output reserv, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain na JSON export
- Hard budget: wanpla recall injection igat cap long 1200 tokens na 4000 ms; taim timeout i kamap, nogat wanpela samting i save go insait na recall-timeout tasol i log

## Kisim Wok hariap

Instal (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O yu ken yusim Marketplace -> Add Index -> Context Hub; ol lokol direktori na.tgz arkip wantaim ol samting i stap aninit long en tu.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komanda: ZTP0, ZTP1, ZTP2, ZTP3.

## Ol samting ol i mas mekim

DeepSeek Harness wantaim bundle sapotim; Node.js/npm bilong instalim; ol lokal vektor i nidim `cd embed && npm install --ignore-scripts`.

## Ol not

- `parameters` / `output.schema` long ctx.tools.register mas stap olsem standard JSON Schema (array `required: [...]`).
- Yu ken lukim olgeta pepa na ol spesisen long tokples Saina na Inglis aninit long docs/ na docs/ i18n/.

## Tok Pisin na Ol Kredit

Lukim LICENSE long ples bilong putim ol tok; i kamap long npm olsem dsh-context-hub.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

