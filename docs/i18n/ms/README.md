[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hab Konteks

Satu pemalam yang menggabungkan pemampatan konteks, memori dan analitik dalam satu pakej untuk DeepSeek Harness (DSH): pemasangan sekali, JavaScript ESM tulen di pihak hos tanpa binaan, data dalam SQLite setempat.

## Ciri Utama

- Memori: pada turn/end model semasa mengekstrak memori berstruktur yang melalui 5 kriteria kualiti sebelum disimpan ke SQLite
- Dapatkan semula: penilaian hibrid kata kunci + FTS5 trigram dengan pengembangan sinonim, pemberat skop dan pereputan masa, pilihan persamaan vektor; disuntik ke langkah seterusnya sebagai 'untuk rujukan sahaja'
- Pemampatan: menggunakan pemampatan asli DSH; dengan compactor: hub membungkus summarize() dan menyimpan ringkasan sebagai memori boleh cari
- Pemulihan: carian log penuh termasuk bahagian yang dilipat, pulih mengikut julat seq, ringkasan atau unfold boleh balik untuk N langkah
- Analitik dan audit: penggunaan token, watermark, komposisi memori, padaman lembut, rantaian audit, eksport JSON, graf hubungan dan indeks mesej
- Bajet ketat: had 1200 token dan 4000 ms setiap pengambilan; panel 7 bahasa dengan pertukaran segera

## Mula Pantas

Pemasangan (npm, pakej slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Atau melalui Marketplace → Add Index → Context Hub; turut menyokong folder setempat atau .tgz dengan kebergantungan.
Muat semula selepas mengedit sumber tanpa pemasangan semula: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Arahan: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Keperluan Sistem

DeepSeek Harness dengan sokongan pakej; Node.js/npm untuk pemasangan; vektor setempat memerlukan `cd embed && npm install --ignore-scripts`.

## Nota

- `parameters` / `output.schema` dalam ctx.tools.register mesti JSON Schema piawai (`required: [...]`).
- Dokumentasi dan spesifikasi penuh dalam bahasa Cina dan Inggeris di docs/ dan docs/i18n/.

## Lesen & Penghargaan

Lihat LICENSE dalam repositori; diterbitkan di npm sebagai dsh-context-hub.

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](../../../README.md)

