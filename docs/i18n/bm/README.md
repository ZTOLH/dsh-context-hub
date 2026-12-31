[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin min bɛ compaction, memory ani insights fara ɲɔgɔn kan DSH bundle kelen kɔnɔ: i bɛ ESM Javascript dɔrɔn sigi senkan siɲɛ kelen ni a ma jɔli kɛ, ani ka dataw mara SQLite la.

## Fɛɛrɛw

- Hakili: a yɛlɛma/a laban na, sisan model bɛ hakilijagabɔ labɛnnenw bɔ minnu bɛ tɛmɛ sariyakolo 5 kan sani u ka sɛbɛn SQLite la
- Hakili: daɲɛ dorokolen + FTS5 trigram scoring ni kɔrɔɲɔgɔnma yiriwali, yɔrɔ lahalaya ani waati tiɲɛni, ka fara ɲɔgɔn kan ni vectoriel bɔlenya ye; a bɛ don ɲɛ nata la i n'a fɔ tali dɔrɔn
- Jiginni cogoya: context_hub_probe bɛ sɛgɛsɛgɛli kɛ top-k sɔrɔ hakɛ ni ɲininkaliw ye minnu dilanna u yɛrɛ ma; context_hub _explain bɛ fɛn o fɛn jatew di
- Sigiyɔrɔko: kalan/baara/dugukolo kan, TTL sɛbɛn marali, selifɛn tiɲɛni ani bɛnbaliya
- Compaction: bɛ ka DSH compaction kɛ; ni compactor: hub a bɛ sumariw kɛ ani ka u mara i n'a fɔ hakilijiginw
- Folded-range restoration: bɛ ɲinini kɛ session log bɛɛ la hali ni ranges folded, ani ka original text sɔrɔ seq range, summary walima reversible unfold
- Kalanw ani sɛgɛsɛgɛli: ɲɛda kɛnɛ ni ɲɔgon hakɛ, labɛncogo jɛlenya, bɔli maraka, ji tagamaseere, yɔrɔlajɛlenw, kɔrɔlen jali, hakilila labɛnni, kunnafoni sɛbɛnni, wariko kurulen, fiɲɛ nɔgɔman, sɛgɛsɛgɛli siratigɛ ani JSON ka bɔ
- Baara gɛlɛnw: jateminɛ kelen bɛ kɛ ni 1200 ye ani 4000 ms; waati min na, foyi tɛ donni kɛ ani jateminɛ-waati dɔrɔn de bɛ mara

## Aw bɛ aw ka baara daminɛ joona

Sigiyɔrɔ (npm, jɛkulu fitini): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Wala Marketplace -> Add Index -> Context Hub; sigida directoryw ani.tgz archive ni dependencyw fana bɛ dɛmɛ.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)` (Kɛnɛbɔyɔrɔ)
Kumandaw: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Kanw ni kanw

DeepSeek Harness ni jɛkulu dɛmɛ; Node.js/npm sigili kama; yɔrɔ ɲatilenw mako bɛ `cd embed && npm install --ignore-scripts` la.

## Fɛɛrɛ min bɛ fɔ

- `parameters` / `output.schema` ctx.tools.register kan ka kè JSON schéma normalisé yé (array `required: [...]`).
- Kunnafoni dafalen ani a ɲɛfɔli bɛ sɔrɔ Sinsinkan ni angilɛkan na docs/ ani docs/ i18n/ kɔrɔ.

## Lisiɛnsi ni juruw

A filɛ LICENSE kɔnɔ; a sɛbɛnna npm kan inafo dsh-context-hub.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

