[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin moko oyo ezali kosangisa compaction, mémoire mpe ba insights esika moko na DSH bundle moko: installé mbala moko, pure ESM JavaScript na hôte sans étape de construction, mpe ba données ebombami na SQLite local.

## Bizaleli

- Memory: na turn/end, modèle ya sika ebendaka ba souvenirs structurés oyo elekaka 5 critère ya qualité avant bakoma yango na SQLite
- Kobosana te: liloba ya ntina + FTS5 trigram scoring na synonyme expansion, pondération de la portée et décomposition temporelle, optionnellement combiné avec vecteur similarité; injecté dans l'étape suivante comme référence seulement
- Bolingo ya koluka: context_hub_probe emekaka top-k taux ya kozuama na mituna oyo esalemi yango moko; context_hub _explain epesaka ba breakdowns ya score mpo na eloko
- Boyangeli: session/projet/niveaux mondiaux, archivage TTL, éviction ya capacité mpe remplacement ya conflit
- Compaction: esaleli lisusu native compaction ya DSH; na compacteur: hub yango ekangi résumé (() mpe ebombi ba résumés lokola souvenirs oyo bakoki koluka
- Kozongisa na molongo ya kofungwama: elukaka na kati ya session mobimba ata mpe ba ranges oyo ekangami, mpe ezongisaka makomi ya ebandeli na seq range, résumé to déploiement réversible
- Mayele ya kotala mpe botongi: surface contextuelle mpe ba tokens total, bokabwani ya composition, réserve de sortie, marque d'eau, bandelo oyo ekangami, compaction récente, composition ya mémoire, index ya message, courbe ya coût, suppression douce, chaîne d'audit mpe exportation JSON
- Budget ya makasi: injection moko ya bokundoli ekomi na 1200 tokens mpe 4000 ms; na timeout eloko moko te ezali ko injecter pe kaka recall-timeout nde ezwami

## Kobanda mbangu

Kotya (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
To mpe na nzela ya Marketplace -> Add Index -> Context Hub; ba répertoires locaux mpe ba archives.tgz oyo ezali na ba dépendances esungaka mpe.
Kotinda lisusu nsima ya kobongisa liziba kozanga kotia lisusu: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komanda: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Masɛngami

DeepSeek Harness na lisungi ya bundle; Node.js/npm mpo na installation; ba vecteurs locaux esengaka `cd embed && npm install --ignore-scripts`.

## Ba notes

- `parameters` / `output.schema` na ctx.tools.register esengeli kozala schéma JSON ya standard (array `required: [...]`).
- Mikanda nyonso mpe ba spécifications ezali na Chinois simplifié mpe Anglais na docs/ mpe docs/ i18n/.

## Licence & Credits

Talá LICENSE na esika ya kobomba mikanda; ebimisami na npm lokola dsh-context-hub.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

