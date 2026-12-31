[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-kontekst-hub — Kontekst Hub

Benn plug-in bu boole compaction, memory ak xam-xam ci benn bundle DSH: installé benn yoon, pur ESM JavaScript ci host bi te amul benn tànk ci tabax, ak data yi ñu denc ci SQLite.

## Xët yi ci wàll gi

- Ndimbalu: ci tukki/muñ, modil bi nekk di génne ay ndimbalu jëfekaay yuy wéy ci 5 xalaat yu am solo bala ñu bind ko SQLite
- Wàll: baat bu am solo + jëfandikoo xët wu nekk ci FTS5 ak ag rëy gu ànd ak yokkute, ay wàllu-wér-gi-yaram ak yàqute gi mu am, man nañoo booleek melokaanu vektore; dañu ko dugal ci toppukaay bi ngir wone rekk
- Jëfandikukat:context_hub_probe test top-k hit rate with self-generated queries; context_hub_explain dafay jox ay xët yu nekk
- Nguur: sémén/projet/niwér yu àdduna bi, archivage TTL, eviction de capacité et remplacement des conflits
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Jëfandikukat:Soppi ak xët wi ci suuf
- Xët yi ñu ràññee ak seetlu: xët yu jëm ci suuf si ak yu jëm ci limu, xëtu jëfandikukat bi, reserwi jëfekaay bi, màndargaayu ndox mi, range yi ñu tëdd, soppi bu mujj bi, xët wu jëm ci fàttaliku, indeks xibaar yi, njàmbaarug xaalis, taskati def, xettli xët yi ak JSON
- Jëfandikoo bu dëgër: benn jël-gi-yaram bi am na 1200 ci ay joxe ak 4000 ci ay milisetar; su amee jamono juy yàq, dara du ko jël te jamono ju mu yàq rekk la ñu def

## Jëfandikukat bu mucc

Fëpp (npm, xët wu néew): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Walla ci Marketplace -> Add Index -> Context Hub; ay téere yu nekk te.tgz ak ay archives yu am ay dependance dañu ko jàpple itam.
Jëfandikukat bi ñu koy jëfandikoo ci wàll: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komànd yi: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Yëfandikukat yi

DeepSeek Harness ak ndimbalu soppi; Node.js/npm ngir dajale ko; ay vektori lokal soxla `cd embed && npm install --ignore-scripts`.

## Xët yi ci wàll gi

- `parameters` / `output.schema` ci ctx.tools.register war na nekk ab JSON Schema bu wóor (array `required: [...]`).
- Téere yu mat sëkk yi ak li ñu leen di wax ci làkku Senegaal ak Inglis, man ngaa gis ci docs/ ak docs/ i18n/.

## Lisans ak cox-cox

Xoolal LICENSE ci dencukaay bi; ñu bind ko ci npm ni dsh-context-hub.

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

