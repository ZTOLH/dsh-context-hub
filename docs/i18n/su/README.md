[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Hiji plugin nu brings compression, mémori jeung wawasan babarengan dina hiji bundle DSH tunggal: masang sakali, murni ESM JavaScript dina host tanpa hambalan ngawangun, sarta data disimpen di SQLite lokal.

## Fitur-fitur

- Mémori: di turn/end, modél ayeuna extracts memori terstruktur nu lulus 5 kriteria kualitas saméméh ditulis ka SQLite
- Émut: kecap konci hibrid + FTS5 trigram scoring kalawan ékspansi sinonim, weighting ruang lingkup jeung waktu decay, optionally digabungkeun jeung kasamaan vektor; disuntik kana hambalan saterusna salaku rujukan wungkul
- Kualitas recovery: context_hub_probe nguji laju hit top-k kalawan queries timer dihasilkeun; context_hub _explain méré breakdowns skor per item
- Pamaréntahan: sési/proyék/tingkat global, arsip TTL, penggusuran kapasitas jeung panggantian konflik
- Compaction: ngagunakeun ulang DSH compaction asli; kalawan compactor: hub eta wraps summate() jeung nyimpen ringkesan salaku memori searchable
- Pamulihan jangkauan dilipat: milarian log sési lengkep kalebet rentang dilipat, sareng mulangkeun téks aslina ku rentang seq, ringkesan atanapi ngabareuhkeun anu tiasa dibalikkeun
- Wawasan jeung audit: permukaan kontéks sarta total tokens, breakdown komposisi, cadangan kaluaran, watermark, range ditunda, compaction anyar, komposisi mémori, indéks pesen, kurva biaya, soft delete, ranté audit jeung ékspor JSON
- Budget teuas: hiji injection recall tunggal diwatesan dina 1200 token jeung 4000 ms; dina timeout nanaon disuntik sarta ngan recall-timeout anu logged

## Mimiti Gancang

Pasang (npm, bundel sempit): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Atawa via Marketplace -> Tambahkeun Indéks -> Kontéks Hub; direktori lokal jeung arsip.tgz kalawan kagungan ogé dirojong.
Reload sanggeus ngedit sumber tanpa reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Paréntah: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Syarat

DeepSeek Harness kalawan pangrojong bundle; Node.js/npm pikeun instalasi; vektor lokal merlukeun `cd embed && npm install --ignore-scripts`.

## Catetan

- `parameters` / `output.schema` dina ctx.tools.register kudu standar JSON Schema (baris `required: [...]`).
- Dokuméntasi lengkep jeung spésifikasi aya dina basa Cina jeung Inggris anu disederhanakeun di docs/ jeung docs/i18n/.

## Lisénsi & Kredit

Tingali Lisensi dina repositori; diterbitkeun dina npm salaku dsh-context-hub.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

