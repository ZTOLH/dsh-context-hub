[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

አንድ አንድ plugin የተመለከተው አንድ አንድ ስር እና አስተያየት እና አስተያየት እንዲሰራ አይደርስም: የተገኙ አስተያየት እንዲሰራ አይደርስም, አንድ አንድ ESM JavaScript እንዲሰራ አይደርስም እና አንድ አንድ ስር እና አስተያየት ያለው ነው

## ባህርያት

- Memory: በመቀበል እና መጨረሻ የሚገኙ መስፈርት እንዲሰራ አይደርስም እና ለ5 እርዳታ እንዲሰራ አይደርስም እና በ SQLite ያለው ነው
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- የተመረጠበት አስተሳሰብ፡ context_hub_probe በሚፈልጉ እና ማስተካከል እንደ አስተሳሰብ አስተሳሰብ መሆን የተመረጠበት አስተሳሰብ እንደ አስተሳሰብ ማስተካከል እንደ አስተሳሰብ መሆን የተመረጠበት አስተሳሰብ እንደ አስተሳሰብ መሆን የተመረጠበት አስተሳሰብ እንደ አስተሳሰብ መሆን
- ስርዓት፡ session/project/global tiers, TTL archiving, capacity eviction እና conflict supersede
- ከተመረጠበት DSH የተመረጠበት አስተሳሰብ፡ compactor የ hub ላይ አስተሳሰብ እንደ አስተሳሰብ መሆን እና አስተሳሰብ እንደ አስተሳሰብ መሆን
- folded-range restoration፡ full session log የተመረጠበት አስተሳሰብ ላይ አስተሳሰብ እንደ አስተሳሰብ መሆን እና original text እንደ seq range, summary እና reversible unfold ላይ አስተሳሰብ እንደ አስተሳሰብ መሆን
- insights and audit፡ context surface እና total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain እና JSON export
- hard budget፡ single recall injection የተመረጠበት 1200 tokens እና 4000 ms ላይ አስተሳሰብ እንደ አስተሳሰብ መሆን; timeout ላይ አስተሳሰብ እንደ አስተሳሰብ መሆን እና only recall-timeout ላይ አስተሳሰብ እንደ አስተሳሰብ መሆን

## ቀልጢፍካ ምጅማር

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ወይም Marketplace -> Add Index -> Context Hub; local directories እና.tgz archives እና dependencies ላይ አስተሳሰብ እንደ አስተሳሰብ መሆን
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Commands: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## ብቕዓታት

DeepSeek Harness የbundle support ላይ; Node.js/npm የinstallation ላይ; local vectors require `cd embed && npm install --ignore-scripts`.

## ትሕዝቶ

- `parameters` / `output.schema` in ctx.tools.register must be standard JSON Schema (array `required: [...]`).
- የተቀጥለው አስተያየት እና ተሳይ ማስገባ አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያ

## ፍቃድ & ክሬዲት

የ LICENSE አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አስተያየት አ

---

ንዝያዳ ዝርዝር ሓበሬታ፡ ስክሪን ምስረታትን ምሉእ ሰነድን፡ ኣብ [ምሉእ ቀሊል ቻይንኛ README](../../../README.md)

