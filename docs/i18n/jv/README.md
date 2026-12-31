[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Hub Konteks

Siji plugin sing ndadekke compaction, memori lan wawasan bebarengan ing siji bundel DSH: nginstal sapisan, murni ESM JavaScript ing host tanpa langkah mbangun, lan data disimpen ing SQLite lokal.

## Fitur

- Memori: ing nguripake / mburi, model saiki extracts memori kabentuk sing pass 5 kritéria kualitas sadurunge ditulis kanggo SQLite
- Ngelingake: tembung kunci hibrida + skor trigram FTS5 kanthi ekspansi sinonim, bobot ruang lingkup lan pembusukan wektu, bisa uga digabung karo kesamaan vektor; disuntikake menyang langkah sabanjure minangka referensi mung
- Kualitas retrieval: context_hub_probe tes top-k hit rate karo pitakon sing digawe dhewe; context_hub _ explain menehi rincian skor saben item
- Governance: sesi / proyek / tingkat global, arsip TTL, pengusiran kapasitas lan konflik sing diganti
- Compaction: reuses native DSH compaction; karo kompaktor: hub iku mbungkus ngringkes (() lan nyimpen ringkesan minangka memori sing bisa digoleki
- Restorasi rangkep: nggoleki log sesi lengkap kalebu rangkep, lan mulihake teks asli kanthi range seq, ringkesan utawa unfold reversibel
- Wawasan lan audit: permukaan konteks lan total token, pamisahan komposisi, cadangan output, watermark, kisaran dilipat, kompak anyar, komposisi memori, indeks pesen, kurva biaya, mbusak alus, rantai audit lan ekspor JSON
- Hard budget: siji injeksi recall diwatesi 1200 token lan 4000 ms; ing wektu mati ora ana sing disuntikake lan mung ngelingi-wektu metu

## Wiwit cepet

Instal (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Utawa liwat Marketplace -> Tambah Indeks -> Hub Konteks; direktori lokal lan arsip.tgz kanthi katergantungan uga didhukung.
Reload sawise nyunting sumber tanpa nginstal maneh: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Prentah: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Syarat

DeepSeek Harness kanthi dhukungan bundel; Node.js / npm kanggo instalasi; vektor lokal mbutuhake `cd embed && npm install --ignore-scripts`.

## Cathetan

- `parameters` / `output.schema` ing ctx.tools.register kudu standar JSON Schema (array `required: [...]`).
- Dokumen lan spesifikasi lengkap kasedhiya ing basa Cina Sederhana lan Inggris ing docs / lan docs / i18n /.

## Lisensi & Kredit

Deleng LICENSE ing repositori; diterbitake ing npm minangka dsh-context-hub.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

