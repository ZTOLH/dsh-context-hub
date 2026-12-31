[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Salah satu plugin yaitu gabungan kompresi, memori, lan insight di satu paket DSH: pasang sekali, JavaScript murni ESM di host tanpa tahap build, data disimpan di SQLite lokal

## Fitur-fitur

- Memori: pada giliran/akhir, model sahaja mengekstrak memori struktur yaitu lewat 5 kriteria kualitas sebelum disimpan ke SQLite
- Pengingatan: penilaian kombinasi kata kunci + skor FTS5 trigram, ekspansi sinonim, bobot lingkup, dan penurunan waktu, opsional dikombinasikan dengan kesamaan vektor; dimasukkan ke langkah berikutnya sebagai referensi semata
- Kualitas perekaan: test top-k hit rate sareng query otomatis; context_hub_explain ngarepkeun skor per-item
- Pengawasan: tier session/project/global, arsip TTL, penghapusan kapasitas, sareng konflik dianggo
- Kompresi: mangarep kompresi native DSH; ngan kana compactor: hub, ieu mangrupakeun summarize() sareng nampung summary sebaga memorie carita
- Panyimpenan range dihentikkeun: pencarian di luar log sesi lengkap termasuk range dihentikkeun, sareng mewangkeun teks orisinil dina range seq, summary, atawa pengekspresian balik
- Wawasan dan audit: permukaan konteks sareng token total, pembagian komposisi, cadangan output, watermark, range dihentikkeun, kompresi baris, komposisi memorie, indeks pesan, kurva biaya, hapus lemah, rantai audit, sareng ekspor JSON
- Anggaran keras: satu injeksi recall di batas 1200 token sareng 4000 ms; naon timeout, tiang tak diinjeksi sareng cuma dikirim log recall-timeout

## Mimiti Gancang

Instalasi (npm, bundle ringkas): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Atawa melalui Marketplace -> Tambah Index -> Context Hub; direktori lokal sareng arsip.tgz ngan ketergantungan juga didukung
Reload setelah diedit sumber tanpa di-reinstall: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Perintah: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Syarat

DeepSeek Harness ngan dukungan bundle; Node.js/npm pikeun instalasi; vector lokal menehkeun `cd embed && npm install --ignore-scripts`

## Catetan

- `parameters` / `output.schema` di ctx.tools.register mesti standar JSON Schema (array `required: [...]`)
- Dokumen lan spesifikasi paling lengkap bisa ditemukan dalam Bahasa Sederhana Tiongkok sareng Inggris di docs/ lan docs/i18n/.

## Lisénsi & Kredit

Lihat LICENSE di repositori; dipublikasikan di npm sebagai dsh-context-hub.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

