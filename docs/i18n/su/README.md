[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Hub Konteks

Hiji plugin nu brings compaction, memori jeung wawasan babarengan dina hiji bungkus DSH tunggal: install sakali, murni ESM JavaScript dina host kalawan euweuh lengkah ngawangun, sarta data disimpen di SQLite lokal.

## Fitur-fitur

- Memori: di giliran / ahir, model ayeuna extracts memori terstruktur nu lulus 5 kriteria kualitas saméméh keur ditulis ka SQLite
- Ngingetkeun: kecap konci hibrid + FTS5 trigram scoring sareng ékspansi sinonim, beurat ruang lingkup sareng karusakan waktos, opsional digabungkeun sareng kamiripan vektor; disuntik kana léngkah salajengna salaku rujukan wungkul
- Kualitas retrieval: context_hub_probe tés top-k laju hit jeung queries timer dihasilkeun; context_hub _ explain méré per item peupeus skor
- Governance: sési / proyék / tingkat global, TTL arsip, eviction kapasitas jeung konflik ngaganti
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Pamulihan rangkep: milarian log sési lengkep kaasup rangkep anu dilipat, sareng mulangkeun téks aslina ku seq range, ringkesan atanapi unfold reversibel
- wawasan jeung Inok: permukaan konteks jeung total tokens, komposisi ngarecah, output cadangan, watermark, ranges folded, compaction anyar, komposisi memori, talatah indéks, kurva ongkos, lemes ngahapus, ranté Inok jeung JSON ékspor
- anggaran teuas: hiji injection recall tunggal ieu capped di 1200 tokens na 4000 ms; dina timeout nanaon anu disuntik jeung ngan recall-timeout ieu logged

## Mimiti Gancang

Pasang (npm, iket langsing): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Atawa via Marketplace -> Tambahkeun Index -> Kontéks Hub; diréktori lokal jeung arsip.tgz kalawan dependencies ogé dirojong.
Ngamuat deui sanggeus ngédit sumber tanpa reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Paréntah: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Syarat

DeepSeek Harness kalayan pangrojong bundel; Node.js/npm pikeun instalasi; vektor lokal merlukeun `cd embed && npm install --ignore-scripts`.

## Catetan

- `parameters` / `output.schema` di ctx.tools.register kudu jadi standar JSON Schema (array `required: [...]`).
- Dokuméntasi jeung spésifikasi lengkep aya dina basa Cina Sederhana jeung Inggris di docs/ and docs/ i18n/.

## Lisénsi & Kredit

Tingali LICENSE di gudang; diterbitkeun dina npm salaku dsh-context-hub.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

