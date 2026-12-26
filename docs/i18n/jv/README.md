[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Salah sawijining plugin sing nggawa kompak, memori lan wawasan bebarengan ing siji bundel DSH: instal sepisan, JavaScript ESM murni ing host tanpa langkah pambangunan, lan data sing disimpen ing SQLite lokal.

## Fitur

- Memori: ing giliran / pungkasan, model saiki extracts memori terstruktur sing lulus 5 kriteria kualitas sadurunge ditulis kanggo SQLite
- Elinga: tembung kunci hibrida + skor trigram FTS5 kanthi ekspansi sinonim, bobot ruang lingkup lan penurunan wektu, kanthi pilihan dikombinasikake karo kemiripan vektor; disuntikake menyang langkah sabanjure mung minangka referensi
- Kualitas retrieval: context_hub_probe tes tingkat hit top-k kanthi pitakon sing digawe dhewe; context_hub _ explain menehi pecahan skor saben item
- Pamaréntahan: sesi/proyek/tingkat global, arsip TTL, pengusiran kapasitas lan ngganti konflik
- Compaction: nggunakake ulang kompaksi DSH asli; karo compactor: hub mbungkus ringkesan() lan nyimpen ringkesan minangka memori sing bisa digoleki
- Restorasi kisaran dilipat: nggoleki log sesi lengkap kalebu kisaran dilipet, lan mulihake teks asli kanthi kisaran seq, ringkesan utawa mbukak sing bisa diowahi
- Wawasan lan audit: permukaan konteks lan total token, pecahan komposisi, cadangan output, watermark, kisaran sing dilipat, kompaksi anyar, komposisi memori, indeks pesen, kurva biaya, ngilangi lunak, rantai audit lan ekspor JSON
- Anggaran sing angel: injeksi recall siji diwatesi ing 1200 token lan 4000 ms; nalika wektu jeda ora ana sing disuntikake lan mung wektu jeda sing direkam

## Wiwit cepet

Instal (npm, bundel ramping): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Utawa liwat Marketplace -> Tambah Index -> Hub Konteks; direktori lokal lan arsip.tgz kanthi gumantung uga didhukung.
Reload sawise editing sumber tanpa nginstal maneh: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komando: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Syarat

DeepSeek Harness kanthi dhukungan bundel; Node.js/npm kanggo instalasi; vektor lokal mbutuhake `cd embed && npm install --ignore-scripts`.

## Cathetan

- `parameters` / `output.schema` ing ctx.tools.register kudu standar JSON Schema (sistem `required: [...]`).
- Dokumen lan spesifikasi lengkap kasedhiya ing basa Cina sing disederhanakake lan Inggris ing docs/ lan docs/i18n/.

## Lisensi & Kredit

Deleng Lisensi ing repositori; diterbitake ing npm minangka dsh-context-hub.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

