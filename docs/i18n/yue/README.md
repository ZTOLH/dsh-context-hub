[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · **粵語** · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — 上下文樞紐

將上下文壓縮、記憶同洞察三合一嘅單一外掛，畀 DeepSeek Harness（DSH）用：裝一次就夠，主控端純 ESM JavaScript 唔使編譯，資料存喺本機 SQLite。

## 主要特色

- 記憶：turn/end 時當前模型抽出結構化記憶，過 5 項質量準則先存入 SQLite
- 召回：關鍵詞 + FTS5 trigram 混合評分，配同義詞擴展、範圍權重、時間衰減同可選向量相似度；以「僅供參考」注入下一步
- 壓縮：用 DSH 原生壓縮；compactor: hub 包住 summarize()，將摘要存成可搜尋記憶
- 還原：搜尋完整日誌（包已壓縮段落）、按 seq 範圍／摘要還原，或可逆 unfold 最多 N 步
- 洞察同審計：token 消耗、水位線、記憶構成、軟刪除、審計鏈、JSON 匯出、關係圖同訊息索引
- 嚴格預算：每次召回限 1200 token 同 4000 ms；7 語言面板即時切換

## 快速開始

安裝（npm，slim 包）：`plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
或經 Marketplace → Add Index → Context Hub；亦支援本機目錄或連依賴嘅 .tgz。
改完原始碼唔使重裝就重新載入：`plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
指令：`/context-hub compact`、`/context-hub status`、`/context-hub review`、`/context-hub forget/supersede/audit/log/export`。

## 系統要求

支援 bundle 嘅 DeepSeek Harness；安裝需 Node.js/npm；本機向量需 `cd embed && npm install --ignore-scripts`。

## 注意事項

- ctx.tools.register 嘅 `parameters` / `output.schema` 要係標準 JSON Schema（`required: [...]` 陣列）。
- 完整文件同規格喺 docs/ 同 docs/i18n/ 有中文同英文版。

## 授權同致謝

見本庫 LICENSE；已發佈到 npm，名為 dsh-context-hub。

---

更多詳情、截圖同技術說明，請睇 [完整中文文件](../../../README.md)

