[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Benn plugin bi di indi benn coppite, xët ak xam-xami ci benn benn jëfandikukat DSH: jële ko benn yoon, ESM JavaScript bu bees ci host bi amul benn wàllu jëfekaay, ak data yu ñu sàkk ci SQLite lokal.

## Xët yi ci wàll gi

- Xët wu ne: ci àgg/ñàmbaar, moduu bi nekk di jël xët yu ñu tëj yi gën a gëna 5 njariñu njariñu ngir bind leen ci SQLite
- Xamal: baat bu bind ci njariñ gi + FTS5 trigram scoreing ak diggug làkk, diggug àdduna ak wàllu jamonoy, lu moytu ànd ak ñakk yu nexe; ñu tëj ci diggante yoon wi rekk ngir tekki
- Jëfandikukat gi: context_hub_probe tes top-k hit rate ak laaj yu ñu génne ci boppam; context_hub _ explain di jox ay xët yi ci benn téere
- Jëfandikukat: ñeeñal/projeet/géej yu mag, arxiwi TTL, dëkku ci kapasite ak wàccug xeex
- Compaction: di jëfandikoowaat kompaction DSH; ak compactor: hub dafa daal summarise() te sàmm ay sammbaay yu nekk ci xët yi ñu mën a seet
- Jëfandikukat bu ñu dajale: dafa seetlu diiwaanu jamono gi yépp, ci biir loolu am na ay jaare yu ñu dajale, te di delloo téksu wàll gi ci séq, summaris walla réerbéeyu
- Xët yi ci wàll gi: suuf si nekk ci ndaje bi ak total tokens yi, diggug jëmm bi, reserwu génn-yëf, njiit, àdduna yu ñu daanu, coobare bu réer, jëmm ci xàmmu, indix xibaar, kurbu mbugal, soppi dëddu, séentu jégge ak export JSON
- Jëfandikukat bu metti: benn xët ci jëlluwaat bi dafa am 1200 tokens ak 4000 ms; ci jamonoy jamonoy, dara du nekk ci jëlliwaat bi te jamonoy jujjul rekk la ñu sàmm

## Jëfandikukat bu mucc

Fëpp (npm, xët wu néew): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Walla ci Marketplace -> Add Index -> Context Hub; di wàll yuy dëkk ak.tgz arxiw yi ànd ak ay xët yi ñu koy topp.
Jëfandikukat bi ñu koy jëfandikoo ci wàll: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Jëfandikukat: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Yëfandikukat yi

DeepSeek Harness ak toppitu bundle; Node.js/npm ngir tëj; vectéra yi nekk ci lokal yi soxla `cd embed && npm install --ignore-scripts`.

## Xët yi ci wàll gi

- `parameters` / `output.schema` ci ctx.tools.register war na nekk JSON Schema standard (sarxalukaay `required: [...]`).
- Xët yi ci wàll gi di wàll:

## Lisans ak cox-cox

Xët LICENSE ci repository bi; bi ñu bind ci npm, di dsh-context-hub.

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

