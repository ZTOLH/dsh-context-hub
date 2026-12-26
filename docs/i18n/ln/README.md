[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin moko oyo esangisaka compression, mémoire mpe bososoli na bundle moko ya DSH: kotya mbala moko, JavaScript ya ESM ya peto na host kozanga ete biteni ya kotonga ezala, mpe ba données ebombami na SQLite ya mboka.

## Bizaleli

- Bokanisi: na nsuka ya molɔngɔ, modèle oyo ezali lelo ebimisi bikaniseli oyo etondi na makambo 5 liboso ete ekomama na SQLite
- Kobosana te: liloba ya moboko ya hybride + FTS5 trigram score na kobakisama ya synonym, polemisation ya bokeseni mpe kobeba ya temps, optional combiné na vecteur ya likelelá; injecté na step oyo elandi lokola référence kaka
- Bokeseni ya kozwa: context_hub_probe esali ba tests ya top-k hit rate na mituna oyo ebimi na moto; context_hub _explain epesi ba breakdowns ya score mpo na item
- Boyangeli: likita/mosala/mabele ya mokili mobimba, bokundoli TTL, kobimisa makoki mpe kolongola bitumba
- Compaction: esalelaka lisusu compaction DSH na mboka na yango; na compactor: hub ebombaka résumé() mpe ebombaka ba résumés lokola souvenirs oyo ekoki koluka
- Kobongisa na esika oyo ekangami: ezali koluka na kati ya makambo nyonso, ata mpe na bisika oyo ekangamá, mpe ezali kozongisa na esika ya liboso maloba ya ebandeli na ndenge oyo ekolanda, na ndenge oyo elobeli yango na mokuse to na ndenge oyo ekoki kobongwana
- Makambo ya koyeba mpe kotala: surface ya contexte mpe tokens ya mobimba, bokabwani ya composition, réserve de sortie, watermark, ranges oyo ekangami, compression ya sika, composition ya mémoire, index ya message, curve ya coût, soft delete, audit chain and JSON export
- Mbongo ya makasi: bokabwani moko ya kobenga ezali na ndelo ya 1200 tokens mpe 4000 ms; na ntango ya kobima, eloko moko te ekopesama mpe kaka kobongwana ya kobenga nde ekomama

## Kobanda mbangu

Kotanda (npm, bundle ya moke): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
To na nzela ya Marketplace -> Add Index -> Context Hub; ba directories ya mboka mpe ba archives.tgz oyo ezali na dépendances ezali mpe na lisungi.
Kotumba lisusu nsima ya kobongisa yango source sans réinstaller: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komanda: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Masɛngami

DeepSeek Harness na lisalisi ya bundle; Node.js/npm mpo na installation; ba vecteurs ya mboka esɛngaka `cd embed && npm install --ignore-scripts`.

## Ba notes

- `parameters` / `output.schema` na ctx.tools.register esengeli kozala standard JSON Schema (array `required: [...]`).
- Mikanda nyonso mpe malako ya sikisiki ezali na lokótá chinois et anglais simplifié na nse ya docs/ mpe docs/i18n/.

## Licence & Credits

Talá LIZENSE na esika ya kobomba mikanda; ebimisami na npm lokola dsh-context-hub.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

