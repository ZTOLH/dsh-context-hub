[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Mox-ndza Zzit-ke

Zza plugin: compaction, mox-ndza, ndo-sse DSH bundle gge; zza ke, host pure ESM JavaScript, build ap-dzu, data local SQLite gge.

## Sse-zhybbu

- Mox-ndza: turn/end active model mox-ndza sse lox, 5 ndo-zyx ke, SQLite gge bbu
- Ndo-hxep: keyword + FTS5 trigram, synonym, scope, sha-ex, vector cosine ap-dzu; next step-ot 「reference zza」 zo
- Ndo-hxep ndo: context_hub_probe top-k tso; context_hub_explain ndo
- Ndo-zyx: session/project/global, TTL, gga-zyx, supersede
- Compaction: DSH native compaction, compactor: hub summarize() ke, summary kind=summary gge bbu
- Folded-range oz: session log hxep, seq, summary ba unfold gge asol zzit oz
- Ndo-sse gge audit: context surface / token, composition, output reserve, watermark, folded range, compaction, memory, message index, cost curve, soft delete, audit chain, JSON ap-lox
- Mox-shex: 1200 token gge 4000 ms; timeout gge ap-zo, recall-timeout bbu

## Hxep-zzit ap-zyx

Ke (npm slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ba Marketplace → Add Index → Context Hub; local directory,.tgz ex.
Source pat gge oz ke: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Mox-ke: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Ap-dzu sse

Bundle dzu DeepSeek Harness; ke Node.js/npm; local vector `cd embed && npm install --ignore-scripts`.

## Zzit-mo

- `ctx.tools.register` `parameters` / `output.schema` standard JSON Schema (`required: [...]`) zza.
- Mox-shex zzit docs/ gge docs/i18n/ gge Zzit-nyi, English zza.

## Bbu-la gge ndo

LICENSE hxep; npm gge dsh-context-hub.

---

Bahu zzit-mo, ap-zo lox gge zzit-hmo, hxep: [Nuosu-ndza Zzit-hmo README](../../../README.md)

