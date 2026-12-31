[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hub Konteks

Satu plugin sing nggabungkan kompresi, memori, lan insight ing satu paket DSH: pasang sekali, JavaScript murni ESM ing host tanpa tahap build, data disimpan ing SQLite lokal

## Fitur

- Memori: ing giliran/akhir, model saiki ekstrak inga memori struktur sing ngalami 5 kriteria kualitas sebelum ditulis ing SQLite
- Pengingatan: penilaian gabungan kata kunci + skor FTS5 trigram, ekspansi sinonim, bobot cakupan, lan penurunan waktu, opsional dikombinasikan karo kesamaan vector; dimasukkan ing langkah setelah jadi referensi sekadar
- Kualitas pengambilan data: test top-k hit rate kanggo pertanyaan sing dibuat sendiri dening context_hub_probe; context_hub_explain ngemot analisis skor per-item
- Pengawasan: tingkat sesi/proyek/global, arsip TTL, pengosongan kapasitas, lan konflik mungkono ditempatake
- Kompresi: mangkono gunakake kompresi native DSH; kanggo compactor: hub, iku mbalikake summarize() lan ngarepkeun ringkasan jadi memorinya sing bisa dicari
- Pemulihan rentang yang dilipat: pencarian ing log sesi lengkap kalebu rentang yang dilipat, lan ngembalikan teks orisinil dening rentang seq, ringkasan, atawa pelipatan balik
- Wawasan lan audit: permukaan konteks lan token total, analisis komposisi, cadangan output, watermark, rentang yang dilipat, kompresi anyar, komposisi memori, indeks pesan, kurva biaya, penghapusan lunak, rantai audit, lan ekspor JSON
- Anggaran keras: satu injeksi pengingatan ditepatake maksimal 1200 token lan 4000 ms; ing kasus timeout, ana sing tak terkirim lan cuma dikiraake timeout pengingatan

## Wiwit cepet

Instalasi (npm, bundle ringkas): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Atau lewat Marketplace -> Tambahkan Index -> Context Hub; direktori lokal lan arsip.tgz kana dependensi uga didukung
Reload setelah diedit sumber tanpa di-reinstall: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Perintah: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Syarat

DeepSeek Harness kanggo dukungan bundle; Node.js/npm kanggo instalasi; vector lokal pentingake `cd embed && npm install --ignore-scripts`

## Cathetan

- `parameters` / `output.schema` ing ctx.tools.register mesti mungkono JSON Schema standar (array `required: [...]`)
- Dokumen lan spesifikasi lengkap ana ing Simplified Chinese lan English di docs/ lan docs/i18n/

## Lisensi & Kredit

Lihat LICENSE ing repositori; dipublikasikan ing npm sebaga dsh-context-hub

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

