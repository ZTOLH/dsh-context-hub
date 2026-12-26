[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · **Nigerian Pidgin** · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Context Hub

One plugin wey put context compaction, memory and insights together as one bundle for DeepSeek Harness (DSH): install once, pure ESM JavaScript for host without build, data dey stay for local SQLite.

## Di Main Thing Dem

- Memory: for turn/end, di current model dey extract structured memories, e go pass 5 quality criteria before e enter SQLite
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weight and time decay, plus optional vector similarity; e dey inject into next step as «reference only»
- Compaction: e use DSH native compaction; with compactor: hub dey wrap summarize() and save summaries as memories wey you fit search
- Restore: search full log including sections wey don compact, restore by seq range, by summary or reversible unfold up to N steps
- Insights and audit: token spend, watermark, memory composition, soft delete, audit chain, JSON export, relation graph and message index
- Strict budget: 1200 token and 4000 ms limit per recall; 7-language panel with instant switch

## How to Start Am Quick

Install (npm, slim package): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Or through Marketplace → Add Index → Context Hub; e also accept local directory or .tgz with dependencies.
Reload after you edit code without reinstall: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Commands: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Wetin You Need

DeepSeek Harness wey support bundle; Node.js/npm for install; local vector need `cd embed && npm install --ignore-scripts`.

## Take Note

- `parameters` / `output.schema` inside ctx.tools.register must be standard JSON Schema (`required: [...]` array).
- Full docs and specs dey for Chinese and English inside docs/ and docs/i18n/.

## License & Credit

Check LICENSE for di repo; e dey publish for npm as dsh-context-hub.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](../../../README.md)

