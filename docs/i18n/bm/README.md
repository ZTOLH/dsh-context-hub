[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Context Hub

Plugin min bɛ compaction, memory ani insights fara ɲɔgɔn kan DSH bundle kelen kɔnɔ: a sigi ni siɲɛ kelen ye, ESM JavaScript yɛrɛ yɛrɛ host kan ni jɔli senkan tɛ, ani data marali SQLite la.

## Fɛɛrɛw

- Hakili: a yɛlɛma/a laban na, sisan model bɛ hakilijagabɔ labɛnnenw bɔ minnu bɛ tɛmɛ sariyakolo 5 kan sani u ka sɛbɛn SQLite la
- Hakili: daɲɛ dorokolen + FTS5 trigram scoring ni kɔrɔɲɔgɔnma bonya, yɔrɔ lahalaya ani waati tiɲɛni, ka fara ɲɔgɔn kan ni vectoriel bɔlenya; a bɛ don ɲɛ nata la i n'a fɔ tali dɔrɔn
- Kalan sɔrɔcogo ɲuman: context_hub_probe bɛ sɛgɛsɛgɛli kɛ top-k hit rate ni yɛrɛtaɲinili ɲininkaliw; context_hub _ explain bɛ fɛn o fɛn hakɛya fɔ
- Mara: lajɛ/baara/dugukolo kan, TTL sɛbɛn marali, selifɛn tiɲɛni ani kɛlɛw bɔli
- Compaction: bɛ ka DSH compaction kɛ; ni compactor: hub a bɛ sumariw kɛ (summarize) ani ka u mara i n'a fɔ hakilijiginw
- Folded-range restoration: bɛ ɲinini kɛ session log la ka a fara ranges folded kan, ani ka original text segin ranges, summary walima unfold reversible fɛ
- Kalan ni sɛgɛsɛgɛli: kɛnɛba ani jatew bɛɛ, sɛbɛnni farali, daɲɛ min bɔra, jijali, yɔrɔ labɛnnen, kɔrɔlen jali, hakilila sɛbɛnni, kunnafoni sɛbɛnni, wariko juru, filiyɔrɔ sumalen, suma nɔgɔman, jateminɛ siratigɛ la ani JSON bɔ
- wari min bɛ kɛ ka baara kɛ: hakilila kelen pikiri hakɛ bɛ se 1200 ma ani 4000 ms; waati min na a tɛ foyi la, o dɔrɔn de bɛ don

## Aw bɛ aw ka baara daminɛ joona

Sigiyɔrɔ (npm, jɛkulu fitini): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Wala Marketplace -> Add Index -> Context Hub; sigida directories ani.tgz archives ni dependencies bɛ dɛmɛ fana.
Ka ko kura don kɔ ka bɔyɔrɔ labɛnni bila: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Cikanw: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Kanw ni kanw

DeepSeek Harness ni bundle dɛmɛ; Node.js/npm ka kɛ sigili ye; yɔrɔ ɲɛmaaw bɛ `cd embed && npm install --ignore-scripts` ɲini.

## Fɛɛrɛ min bɛ fɔ

- `parameters` / `output.schema` ctx.tools.register kan ka kɛ JSON Schema misali ye (array `required: [...]`).
- Kunnafoni dafalen ani ɲɛfɔli bɛ sɔrɔ Sinsinkan ni angilɛkan na docs/ ani docs/ i18n/ kɔrɔ.

## Lisiɛnsi ni juruw

A ye LICENSE sɔrɔ a ka yɔrɔ la; a bɔra npm kan i n'a fɔ dsh-context-hub.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

