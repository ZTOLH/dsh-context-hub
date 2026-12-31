[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Gooto plugin je ɗon haɓɓii ɓesngu, memory e hakkilantaaku nder go'o DSH: rakki go'o, ESM JavaScript purugo dow host bee walaa laawol maɓɓa, e data ɗo ɗum jaabirta nder SQLite.

## Feddeeji

- Memory: to turn/end, model jooni ɗon ƴetti memoryji je ɗon ɓadi 5 criteriya njannguki ngam ɓe mbinndira to SQLite
- Woni dow: keyword hybrid + FTS5 trigram scoreing be synonym expansion, scope weighting e time decay, optionally combined with vector similarity; injected into the next step as reference only
- Ɓaɗde jaɓɓude: context_hub_probe teski kiita ɓurɗo-k bee ƴamɗe ɗe maaki; context_hub _ explain hokkata ko faati e dow daliila
- Goomu: session/project/global tiers, TTL archiving, capacity eviction and conflict substitution
- Compaction: huutoroo compaction DSH asli; e compactor: hub o wurtina summarize() nden o jaɓɓortoo summarises bana seeki ngam habaru
- Fuligo-ngol fuɗɗam: ɗaɓɓitaama nder goomu seediya fuu hawti e fuɗɗam fuɗɗam, nden o warta defte asli e fuɗɗamu, summarize malla reversible unfold
- Hakkilantaaki e jaaynde: ko'e dowla e jeyaaɗe fuu, jaaynde jeyaade, jawdi jeyaade e jeyaade jiyaaje, watermark, jeyaade jeyaade be jeyaade bee jeyaadeji, ɓesngu jeyaade nder memory, indeese habaru, cost curve, soft delete, audit chain e json export
- Fedde ceede: koɗol go'o nder ɓoyma haɓɓugo ɗum je ɗon haɓɓii 1200 token e 4000 ms; to timeout walaa ko ɓe haɓɓoo, be tan recall-timeout ɗon haɓɓito

## Fedde fuɗɗam

Installation (npm, dun dun bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Koo to Marketplace -> Add Index -> Context Hub; ko'e directories e.tgz arhives bee dependences maa ɗon wallita.
Fuuɗugo caggal nde foondirde fuɗɗoode ɓaawo reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ko'e umrooje: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Kootol

DeepSeek Harness be support bundle; Node.js/npm ngam rakki; vectorji nokkuure ɗon yiɗi `cd embed && npm install --ignore-scripts`.

## Nootaaji

- `parameters` / `output.schema` nder ctx.tools.register fotaaki JSON Schema (array `required: [...]`).
- Fuu defte e haalaji ɗon haandi nder ɗemngal Chinese e English nder docs/ e docs/i18n/.

## License & Credits

Ndaa LICENSE nder deftere; wurtinaama e npm bana dsh-context-hub.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

