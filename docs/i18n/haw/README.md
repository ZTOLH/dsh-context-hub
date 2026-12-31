[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Ke kikowaena Context

He plugina kahi e lawe ai i ka compaction, ke komo a me nā ʻike pū kekahi i loko o kahi pahu DSH: hoʻonohonoho wale nō, ESM JavaScript ma ka mea hoʻokipa me ka hana ʻole, a mālama ʻia ka ʻikepili i SQLite pae.

## Nā Hiʻohiʻona

- Memory: ma ka turn / end, ka hoʻoulu hou o nā hōʻailona i kēia manawa e hoʻonui ana i nā moʻolelo hanauna e hala ai 5 mau kūlana maikaʻi ma mua o ke kākau ʻana iā SQLite
- Hoʻomanaʻo: ka hua'ōlelo hybrid + FTS5 trigram scoring me ka hoʻonui synonym, ka hāpai ʻana i ke kūlana a me ka wā o ka manawa, e hui pū ana me ka likelike vector; injected i ka hana hope loa ma ke ʻano he hōʻike wale nō
- Ka maikaʻi o ka hoʻihoʻi: context_hub_probe nā hōʻike kiʻekiʻe-k hit rate me nā nīnau i hana ʻia; hāʻawi ʻo context_Hub_Explain i nā pōmaikaʻi pālahalaha no kēlā me kēia mea
- Hoʻokele: nā papa o ka manawa / papahana / honua, TTL hoʻoili, ka hoʻokuʻu ʻana i ke kapa a me ka kūkākūkā
- Compression: hoʻohana hou i ka compaction DSH native; me ka compactor: hub e kāwili ana ia summarize () a mālama i nā hōʻuluʻulu he mau moʻolelo hulina
- Hoʻihoʻi i ka papa inoa: e huli ana i ka hōʻike hoʻonohonoho piha me nā papa kuhikuhi pālua, a hoʻouka hou i ka hua'ōlelo ma o ka papa kuhikuhi seq, summary or reversible unfold
- Nā ʻike a me ka hoʻokolokolo: nā hōʻailona o ke kūlana a me nā hōkū āpau, ka ho'āʻo ʻana i ka hana, ka mālama ʻana o ka hopena, ka inoa wai, nā pae i hui pū ʻia, ka compaction hou aku, ka hana kolamu, ka helu leka uila, ka kikokikona kumukūʻai, ka wehe maʻalahi, ka laina kālailai a me JSON export
- Ka hoʻolālā kālā: ʻo ka injectable recall single i kapa ʻia ma 1200 mau hōʻailona a me 4000 ms; ma ka manawa pau, ʻaʻole ia e inu ʻia a ua lohi wale nō ka wā pae

## Ka hoʻomaka wikiwiki

Hoʻonohonoho (npm, ʻōpū liʻiliʻi): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
A i ʻole ma o Marketplace -> Add Index -> Context Hub; nā papa kuhikuhi pae a me.tgz nā waihona me nā mea e pili ana hoʻi.
Hoʻouka hou i ka hoʻoponopono ʻana o ka mea kākau me ka ho'āʻo ʻole e hoʻonohonoho hou: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Nā k `/context-hub compact` `/context-hub status` ā `/context-hub review` nāwai `/context-hub forget/supersede/audit/log/export`:,,,

## Nā pono

DeepSeek Harness me ka kākoʻo bundle; Node.js / npm no ka hoʻonohonoho ʻana; pono nā vector pae pūnaewele `cd embed && npm install --ignore-scripts`.

## Nā Mana

- `parameters` / `output.schema` i ctx.tools.register pono e paʻa JSON Schema (array `required: [...]`).
- Hiki ke loaʻa nā palapala a me nā kiko'ī piha i ka Chinese Simplified a me ka ʻōlelo Pelekānia ma lalo o docs / a me docs/i18n /.

## Kaʻana like & Credits

E nānā i ka LICENSE ma ke kikowaena; hoʻokuʻu ʻia ma npm e like me dsh-context-hub.

---

No nā kiko'ī hou aʻe, screenshots a me ka palapala piha, e nānā i [Full Chinese hoʻohālike README](../../../README.md)

