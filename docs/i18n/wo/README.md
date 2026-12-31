[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Am na benn plug-in bu boole compaction, mémoire ak xam-xam ci benn bundle DSH: installé ko benn yoon, pur ESM JavaScript ci host bi te amul genn tànk ci tabax, ak ay data yu ñu denc ci SQLite.

## Xët yi ci wàll gi

- Ndimbalu: ci tukki bi/ci jeex bi, modil bu mu nekk di génne ay ndimbalu jëfekaay yu ànd ak 5 njàngat yu rafet bala ñu bind ko SQLite
- Rappel: mot-clé hybride + trigram FTS5 avec expansion synonyme, pondération de la portée et décroissance temporelle, combiné en option avec similitude vectorielle; injecté dans l'étape suivante à titre de référence seulement
- Jëfandikukat:context_hub_probe tests top-k hit rate with self-generated queries; context_hub_explain dafay joxe xët yi lëkkalook
- Jëfandikukat: session/project/global tiers, TTL archiving, capacity eviction and conflict supersede
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Jëfandikukat:Jëfandikukaay bu ñu mën a soppi: dafay seet ab téere bu mat sëkk bi, boole ci ay wàll yu ñu mën a sukkandikoo, te dina delloosi mbind mu jëkk gi ci wàll wi, kooku di jottali walla xët wu ñu mën a jubbanti
- Xam-xam ak seetlu (audit): xët yi nekk ci suuf si ak xët yi mu tollu ci, séddale mbindeef mi, dencukaay bi ñu génne, màndargaayu ndox mi, range yi ñu tëddal, bindukaay bu bees bi, mbindeefug fàttaliku gi, indeks xibaar yi, coono yu bari yi, soppi wuññi yi, seetlu (Audit chain) ak jëli JSON
- Jëfandikukat bu dëgër: benn jëtunukaay bu ñu fàttali dañu ko tëdd ci 1200 xëti joxe ak 4000 ms; bi jamono ji wéyul, dara du lajj te jamono ji ñu fàttale rekk lañuy dugal

## Jëfandikukat bu mucc

Jëfandikukat:
Walla ci Marketplace -> Add Index -> Context Hub; téere yi ak.tgz archives yu ànd ak ay dependencies dañu koy jàpple itam.
Dellu ci wii xët Jëfandikukat:
Jëf: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Yëfandikukat yi

DeepSeek Harness ak ndimbalu mbëj; Node.js/npm ngir jëfekaay bi; vektor yi ci seen biir soxla nañu `cd embed && npm install --ignore-scripts`.

## Xët yi ci wàll gi

- `parameters` / `output.schema` ci ctx.tools.register war na nekk JSON Standard Schema (array `required: [...]`).
- Jëfandikoo gu mat sëkk bi ak li ñu ko tëral ci làkku Senegaal yu yomb yi ak angale mooy docs/ and docs/ i18n/.

## Lisans ak cox-cox

Xoolal LICENSE ci dencukaay bi; ñu bind ko ci npm ni dsh-context-hub.

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

