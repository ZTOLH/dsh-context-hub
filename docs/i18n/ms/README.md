[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · **Bahasa Melayu** · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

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

