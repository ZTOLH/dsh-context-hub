[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · **Filipino** · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Context Hub

Isang plugin na pinagsasama ang context compaction, memory at insights sa isang bundle para sa DeepSeek Harness (DSH): isang beses na pag-install, purong ESM JavaScript sa panig ng host nang walang build, data sa lokal na SQLite.

## Mga Pangunahing Tampok

- Memory: sa turn/end, kinukuha ng kasalukuyang model ang mga structured na alaala na dumaranas ng 5 pamantayan ng kalidad bago i-save sa SQLite
- Recall: hybrid scoring na keyword + FTS5 trigram na may synonym expansion, scope weights at time decay, opsyonal na may vector similarity; ini-inject sa susunod na step bilang 'para sa sanggunian lamang'
- Compaction: ginagamit ang native compaction ng DSH; sa compactor: hub, binabalot ang summarize() at sine-save ang mga buod bilang masusuring alaala
- Restore: paghahanap sa buong log kabilang ang mga naki-fold na bahagi, pagbabalik ayon sa seq range, buod onabaliktad na unfold ng N hakbang
- Insights at audit: paggamit ng token, watermark, komposisyon ng memory, soft delete, audit chain, JSON export, relationship graph at message index
- Mahigpit na badyet: limitasyong 1200 token at 4000 ms bawat recall; 7-wika na panel na may agarang paglipat

## Mabilis na Pagsisimula

Pag-install (npm, slim package): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O sa pamamagitan ng Marketplace → Add Index → Context Hub; sinusuportahan din ang lokal na folder o .tgz na may dependencies.
I-reload pagkatapos i-edit ang source nang hindi muling ina-install: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Mga utos: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Mga Kinakailangan sa System

DeepSeek Harness na may suporta sa bundle; Node.js/npm para sa pag-install; ang lokal na vector ay nangangailangan ng `cd embed && npm install --ignore-scripts`.

## Mga Tala

- Ang `parameters` / `output.schema` sa ctx.tools.register ay dapat na standard JSON Schema (array `required: [...]`).
- Buong dokumentasyon at detalye sa Tsino at Ingles sa docs/ at docs/i18n/.

## Lisensya at Kredito

Tingnan ang LICENSE sa repository; nailathala sa npm bilang dsh-context-hub.

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](../../../README.md)

