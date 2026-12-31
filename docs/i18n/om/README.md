[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hubannoo Kontareetii

Plagin tokko kan walqunnamtii, memorii fi yaada walitti qabaa DSH bundle tokkoo keessatti: isa tokko fuula, ESM JavaScript saalaa hostiitti galchuu malee yeroo tokkotti, dataa bakka SQLite keessa jiru.

## Fakkii

- Meemorii: yeroo/gubbaa, modeelli kun meemorii struktuuraa kan galmeessee fi 5 kriteerioota walqunnamtii akka hin jirree
- Akkasumas: mallattoowwan hidda-qabeessa + FTS5 trigram scoreing kan walfakkaatu, fooyya'insa haala fi yeroon daawwatamu, yoo barbaadde walitti qabame vektor simility; injite into the next step as reference only
- Qabeenya galmeessuu: context_hub_probe fooyya'insa k-k ol ta'uu irratti qorannoowwan ofiin of uumanii; context_Hub_Explain bu'aa per-item akka hin qabne agarsiisa
- Mana murtii: seansi/projeektii/tiirawwan addunyaa, TTL arkibeessuu, qabxiilee ba'uu fi walqabatee fuula duraa
- Fakkeenyaaf: DSH fakkii natiiwaa fayyadama; kan faakkeenyaafi: hub'n summarize() fitti qabdu, fakkiin akka yaadaa hin-qabatamne gaddisiisa
- Fuula-ga'ee deebisuuf: hujii seansii log guutuu keessaa fuulaa ga'e, fi teeksta asaltii deebisuu akka seq ga'ee, qindaa'ina ykn hin guutuun
- Intuitiiviyii fi auditii: saffisaa haalaa fi tokkeewwan hunda, bu'iinsa kompaosishinii, reebduu bakkichaa, sillaawwan, daandiin wal-qabatee, ciccimii yeroo ammaa, kompaasiyoon memorii, indirekti mallattoo, kooriifni ittisa, fakkaachuu suukaa, kaayyoo auditii fi JSON dhoowwuu
- Bu'aa-qabeessa: injiinsii callii tokko 1200 tokkee fi 4000 ms; yeroon gaggeeffamu hin jiru, kan callii-gaggeeffame qofatu galmee

## Bituu Fuulaa

Galchi (npm, bu'aa cimee): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ykn karaa Marketplace -> Jijjiirri Indirsii -> Konteksta Hub; dirqii fi.tgz arkiiwwan waliin waldhabdeen ni deeggarama.
Erga madda gulaaltee booda osoo irra deebi'ee hin fe'iin irra deebi'ii fe'i: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`.
Ama `/context-hub compact` `/context-hub status` `/context-hub review` loot `/context-hub forget/supersede/audit/log/export` a:,,

## Filannoo

DeepSeek Harness waliin bundle deeggarsa; Node.js / npm akka fuula; Vektoroota naannoo `cd embed && npm install --ignore-scripts` barbaachisa.

## Xiqqaa

- `parameters` / `output.schema` ctx.tools.register akka ta’e JSON Schema (array `required: [...]`).
- Dokumentoota fi faayidaawwan hundaa'an ni jira Afaan Siiniifi Ingiliizii keessatti docs/fi docs /i18n/.

## Liiziinii fi Bu'aawwan

Arge LISENSE fi'ee; maxxanfame npm akka dsh-context-hub.

---

Akkasumas, akka fuula duraatti, [README dhaan](../../../README.md)

