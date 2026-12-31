[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin go'o je ɗon wadda jamɗol, koftol be andal hauti nder DSH bundel gootum: nastinugo nde woore, ESM JavaScript laaɓuɗum dow jaɓɓoowo je wala babal nyiɓaaki, be matinolji je ɗon ɗo ɓesda ha SQLite je gal.

## Feddeeji

- Memory: ha turn/end, model je jonta ɗon wurtina memoriesji je mari dabareji 5 hiddeko ɗum winnda nder SQLite
- Yejjitugo: kalimawol maɓɓoore hybrid + FTS5 tigram scoring be ɓesdugo synonym, darnugo babal e nyaɗugo wakkati, je ɗum footi hawta bee nanndal vector; ha nder dabareji feere bana sappinol tan
- Ɗaɗol ɗaɓɓitugo: context_hub_probe foondi top-k hit rate be ƴamɗe je ɓe waɗata hoore maɓɓe; context_hub _explain ɗon hokka darnuki limtol ngam kala kuje
- Governance: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
- Compaction: ɗon huwida be compaction DSH; be compactor: hub it wraps summarize (en) e store summaries bana memories je footi ɗaɓɓita
- Wurtinol dabareji je ɓooyma: ɗon ɗaɓɓita defte hauti be dabareji ɓooymaaje, nden e moftina ɗerewol asli be dabareeji ɓooymanɗe, ko laarata ko bo ɗum wurtinta
- Njamndi e jaangirde: dabareji je ɗon nder babal be jaangirde fuu, feccol jaangirde, resorde ko wurtata, fijirde ndiyam, wakkereji je ɓoornaama, jaangirde kesum, jaangire hautiinde, inde message, curve cost, soft delete, jaangirdu jaangirde be JSON export
- Hard budget: go'o je memmugo je ɗon maɓɓa ha 1200 tokens be 4000 ms; to wakkati timmi wala ko ɗon maɓda be limta tan remmugo-wakkati timmi

## Fedde fuɗɗam

Wurtinugo (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Koo gal Marketplace -> Add Index -> Context Hub; directoryji ha wakkere be.tgz archives je mari ko ɗo mari.
Reload ɓaawo waylugo source bila reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ummaatooje: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Kootol

DeepSeek Harness be wallugo bundle; Node.js/npm ngam nastol; vectorji wakkere yiɗi `cd embed && npm install --ignore-scripts`.

## Nootaaji

- `parameters` / `output.schema` ha nder ctx.tools.register doole laato JSON Schema (array `required: [...]`).
- Binndiji be tinndolji je ɗon nder Chinese e English ha docs/ be docs/ i18n/.

## License & Credits

Yi'e LICENSE ha repository; wurtinaa ha npm bana dsh-context-hub.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

