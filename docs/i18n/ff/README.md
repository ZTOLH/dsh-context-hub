[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-konngol-hub — Konngol Hub

Wattam plugin je ɗon wadda jamɗina, be ko hauti be andal nder DSH gootum: nastinol wakkati woore, ESM JavaScript laaɓɗum dow jaɓɓoowo be wala babal nyiɓaago, be matinolji je ɗon ɗo mari ha SQLite je gal.

## Feddeeji

- Memori: ha keerol/aaham, model je jonta ɗon wurtina memoriji je mari darnde 5 hiddeko ɗum winda nder SQLite
- Yejjitol: kalimawol maɓɓowol je hybrid + FTS5 tigram scoring be ɓesdugo, darnugo babal e' sankitol wakkati, je ɗum hawti bee nanndol vector; ha nder dabareji je tokkata ngam anndal tan
- Njaɓɓugo boɗɗum: context_hub_probe foonda top-k hit rate be queries je ɗon taggi hoore; context_hub _ explain hokkata darnde poondol ngam kala kuje
- Laamu: wakkere/kugal/go'oji duniyaru, TTL archiving, capacity eviction e conflict supersede
- Compaction: ɗon huwida be DSH compaction; be compactor: hub it wraps summarize (en) e store summaries bana memories je footi ɗaɓɓita
- Wartol dabareji je ɗon ɓillata: e ɗaɓɓita nder deftere jaangowol fuu hawti be dabareji ɗi ɓe ɓillata, nden bo'o wangina defte asli be dabareeji je ɗon ɓillata, ko hauti be ko ɗum waawata wurtinugo
- Njamndi e jaangirde: dabareji je ɗon nder babal be jaangirde fuu, ko hawti, kujeji wurtinol, tagdi ndiyam, wakkereji je ɗon ɓooyma, jaangirde memorde, inde message, curve cost, soft delete, jaangirdu jaangirde be JSON export
- Hard budget: go'o je memmugo je ɗon mari keerol ha 1200 tokens be 4000 ms; to wakkati timmi wala ko ɗon limta e tan remmugo-wakkati timmi ɗum windi

## Fedde fuɗɗam

Wurtinugo (npm, beeli pamari): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Koo gal Marketplace -> Add Index -> Context Hub; directories je wakkere be.tgz archives be dependencies maa ɗon jaɓa.
Wartinki ɓaawo waylitol aslu bilaa nastinugo: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Yamirooje: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Kootol

DeepSeek Harness be wallugo bundle; Node.js/npm ngam nastol; vectorji je ɗon nder wakkere ɗon mari haaje `cd embed && npm install --ignore-scripts`.

## Nootaaji

- `parameters` / `output.schema` nder ctx.tools.register doole laato JSON Schema (array `required: [...]`).
- Bolleji e bayanuji je ɗon nder Chinese be English ha docs/ be docs/ i18n/.

## License & Credits

Ndaare LICENSE ha nder babal ko ɗum windi; ɗum wurtini ha npm bana dsh-context-hub.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

