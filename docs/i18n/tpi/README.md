[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Context Hub

Wanpela plugin i save bungim compaction, memori na save wantaim long wanpela DSH bundle: putim wanpela taim tasol, ESM JavaScript stret long host na no gat wok bilong wokim, na data i stap long SQLite lokal.

## Ol samting

- Memori: long taim bilong turn/end, nau model i save kisim ol memori i pas long 5 kain mak pastaim long raitim long SQLite
- Remind: hybrid keyword + FTS5 trigram scoring wantaim synonym expansion, scope weighting na time decay, optional i bungim wantaim vector similarity; injected into the next step as reference only
- Gutpela wok bilong painim ol tok: context_hub_probe test top-k hit rate wantaim ol askim em yet i kamapim; context_hub _explain i givim score long wanwan item
- Gavman: ol sesi/project/global lain, TTL arkim, rausim kapasiti na senisim pait
- Compaction: yusim gen DSH compaction; wantaim compactor: hub em i save raunim sumarize (() na putim ol sumari olsem memori we yu ken painim long en
- Folded-range restoration: i save painim long olgeta log bilong sesi wantaim ol folded ranges, na restore original teks long seq range, summary or reversible unfold
- Ol save na audit: ol tokens bilong sait na total, komposisen, output reserv, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain na JSON export
- Hard budget: wanpela recall injection i gat cap long 1200 tokens na 4000 ms; taim timeout i no gat wanpela samting i stap na em tasol recall-timeout i log

## Kisim Wok hariap

Instal (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O yu ken yusim Marketplace -> Add Index -> Context Hub; ol lokol direkta na.tgz arkip wantaim ol samting i stap aninit long en tu.
Loadim gen bihain long editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ol kome `/context-hub compact` d `/context-hub status`:, `/context-hub review`, ZTF2 `/context-hub forget/supersede/audit/log/export` Z, ZT3Z.

## Ol samting ol i mas mekim

DeepSeek Harness wantaim bundle sapotim; Node.js/npm bilong instalim; ol lokal vector i nidim `cd embed && npm install --ignore-scripts`.

## Ol not

- `parameters` / `output.schema` long ctx.tools.register mas stap olsem standard JSON Schema (array `required: [...]`).
- Ol i raitim olgeta pepa na ol spesisen bilong dispela marasin long tokples Saina na Inglis, na yu ken lukim long dok/ na dok/ i18n/.

## Tok Pisin na Ol Kredit

Lukim LICENSE long ples bilong ol; i kamap long npm olsem dsh-context-hub.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

