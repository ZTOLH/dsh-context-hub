[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekst Hub

Wan plugin di e tyari kompresi, memre nanga insight kon makandra na ini wan tu DSH bundel: installi wan leisi, pure ESM JavaScript na a host noso server èn no abi build stappi.

## Feiti

- Memre: na a ten/enki, a deige model e teki strukture memori di pasa 5 krintiri fu bun-ati fosi den skrifi na ini SQLite
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Rekursie-kwalitet: context_hub_probe e teki a top-k trefi-rati nanga self-generated queries; context_Hub_Explain gi deki-ati fu den item
- Governance: session/project/global tiers, TTL archiveing, capacity eviction and conflict supersede
- Kompakti: e gebroiki native DSH-kompresi; nanga komprimisi: a hub wrap summarize() èn e lasti sumari leki wan memre di kan hori
- Resa fu a folde-area: e suku na ini den heri sesi-logboki, srefi den folde area, èn e sori a original teks baka nanga seq range, summary noso reversible unfold
- Insights and audit: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Hard budget: wan tra recall injection de na 1200 tokens and 4000 ms; te a timeout e kon, dan nowan sani ben o de injected èn nomo a call-timeout ben o log

## Start

Installeer (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Efu yu wani, dan yu kan teki a waktiman-menu fu di den e sori yu fa fu meki wan wachtwoord.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Den legre-o `/context-hub compact` so f `/context-hub status` u a kon `/context-hub review` tren de: `/context-hub forget/supersede/audit/log/export` Z1, Z2, Z3.

## Reki

DeepSeek Harness nanga bundel-suppoisi; Node.js/npm fu a instalashon; lokale vektoren abi fanowdu `cd embed && npm install --ignore-scripts`.

## Noti

- `parameters` / `output.schema` in ctx.tools.register musu de wan JSON Schema (array `required: [...]`).
- Fu ala den dokumeni nanga spesrutu sani de na ini Simpler Chinees en Ingrisi leki docs/ and docs /i18n/.

## Lisensi & Credits

Si LICENSE na ini a repository; skrifi na npm leki dsh-context-hub.

---

Fu moro deki-ati, screenshots nanga furu tra sani, luku a wiki fu [Futu Simplified Chinese README](../../../README.md)

