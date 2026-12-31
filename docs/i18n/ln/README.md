[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Esika ya makambo

Plugin moko oyo ezali kosangisa compaction, mémoire mpe ba insights esika moko na DSH: kotia mbala moko, pure ESM JavaScript na hôte sans étape ya construction, mpe data ebombami na SQLite local.

## Bizaleli

- Memorie: na turn/end, modèle ya sika ebendaka memories structurées oyo elekaka 5 critère de qualité avant ba koma na SQLite
- Kobosana te: liloba ya moboko + FTS5 trigram scoring na kobakisama ya maloba, kopesama kilo ya esika mpe kokita ya ntango, ekoki kosangisa yango na bokokani ya ba vecteurs; ekotisami na eteni elandi kaka lokola référence
- Bolingo ya koluka: context_hub_probe emekaka top-k taux ya kozuama na mituna oyo esalemi na moto ye moko; context_hub _explain epesaka ba score ya eloko mokomoko
- Boyangeli: session/projet/niveaux globaux, archivage TTL, éviction ya capacité mpe remplacer ba conflits
- Compaction: ezongela kosalela native DSH compaction; na compacteur: hub yango ekangi résumé (s) mpe ebombi ba résumés lokola souvenirs oyo bakoki koluka
- Kobongisa na esika ya kofungwama: elukaka na kati ya session mobimba ata mpe bisika oyo ekangami, mpe ezongisaka makomi ya ebandeli na kolanda esika ya ko fungwama, na mokuse to na ndenge oyo ekoki kozonga nsima
- Ba insights mpe audit: surface ya contexte mpe ba tokens total, composition breakdown, réserve de sortie, marque d'eau, bandelo oyo ekangami, compaction ya kala mingi te, composition ya mémoire, index ya message, courbe ya coût, suppression soft, chaine d'audit mpe exportation JSON
- Budget makasi: injection moko ya récolte ekomi na 1200 tokens mpe 4000 ms; na timeout eloko moko te ezali ko injecter pe kaka recall-timeout nde ezwami

## Kobanda mbangu

Kotya (npm, liboke ya moke): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
To na nzela ya Marketplace -> Kotia Index -> Context Hub; bakotisi mpe ba archives.tgz oyo ezali na dependance esungaka.
Kozongisa nsima ya kobongisa source kozanga kotia lisusu: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Mibeko: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Masɛngami

DeepSeek Harness na lisungi ya bundle; Node.js/npm mpo na installation; ba vecteurs locaux esengaka `cd embed && npm install --ignore-scripts`.

## Ba notes

- `parameters` / `output.schema` na ctx.tools.register esengeli kozala schéma JSON ya standard (array `required: [...]`).
- Mikanda mpe ba spécifications nyonso ezali na Chinois simplifié mpe Anglais na docs/ mpe docs/ i18n/.

## Licence & Credits

Tala LICENSE na esika ya kobomba; ebimisami na npm lokola dsh-context-hub.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

