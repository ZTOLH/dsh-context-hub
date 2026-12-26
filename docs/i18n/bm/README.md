[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin dɔ min bɛ ka ɲɛtaga, hakiliɲagami ani dɔnniya lajɛ ɲɔgɔn fɛ DSH jɛkulu kelen na: install siɲɛ kelen, ESM JavaScript saniyalen sɔrɔna a tigi la ni sen tɛ a kan, ani kunnafoniw mara yɔrɔ SQLite kɔnɔ.

## Fɛɛrɛw

- Hakili: a daminɛ/laban, modɛli sisanlama bɛ hakili jakabɔw bɔ minɛn 5 ka kan ka tɛmɛ o kan sani u ka sɛbɛn SQLite la
- Hakili: hybrid keyword + FTS5 trigram scoring ni synonym expansion, range weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Kɔrɔtaaya: context_hub_probe bɛ ɲɛtaga hakɛ sɛgɛsɛgɛ ni ɲininkali minnu kɛra u yɛrɛ ye; context_hub _ explain bɛ pikiri kɛcogow jira
- Mara: session/projet/global tiers, TTL archive, capacity eviction and conflict substitution
- Compaction: a bɛ DSH compaction nataw ta tuguni; ni compactor: hub a bɛ summarize wrappiled() ani a bɛ sumariw mara i n'a fɔ ɲinini kɛlenw
- Fanga-faralen la: a bɛ session bɛɛ lakana yɔrɔ ɲini, o ni a ye a ka faralenw fara ɲɔgɔn kan, ani a bɛ sɛbɛn ɲɛ fɔlɔw bila sira minnu na, u ka jatiminɛ kɛcogo, u ka sumaya wala u ka yɛlɛmabali jira
- Kɛnɛya ni sɛgɛsɛgɛli: yɔrɔ ni tagamasiɲɛ bɛɛ, danfarali, bɔyɔrɔ sɔrɔ, ji dabɔ, danfaraw, a ma mɛn, hakili jakabɔ, kunnafoniw ka sɛbɛn ɲɛ, warijigin, nɔgɔya, JSON feere
- Bajeti farati: weleli kelen kɛlen bɛ se ka kɛ 1000 ni 4000 ms ye; waati min na, foyi tɛ se ka kɛ ani weleli dɔrɔn de bɛ sɛbɛn

## Aw bɛ aw ka baara daminɛ joona

Fɛɛrɛ min bɛ sɔrɔ yɔrɔ bɛɛ:
Wala Marketplace -> Add Index -> Context Hub; sigida sɛbɛn ɲɛw ni.tgz sɛbɛnw ni laadaliw fana bɛ dɛmɛ don.
Ka segin ka taa yɔrɔ wɛrɛ la, o tɛ se ka yɛlɛma: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Fanga: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Kanw ni kanw

DeepSeek Harness ni bundle support; Node.js/npm ka sigi yɔrɔ la; sigida kɔnɔ fɛtiriw mako bɛ `cd embed && npm install --ignore-scripts` la.

## Fɛɛrɛ min bɛ fɔ

- `parameters` / `output.schema` ctx.tools.register kɔnɔ, o ka kan ka kɛ JSON schema standard ye (zTP2Z jatikalan).
- Sɛbɛn ɲɛci ni fɔcogo dafalen bɛ sɔrɔ sinsin kɛnɛyalen ani anglɛkan na dokisiw/ ani dokisiw /i18n/.

## Lisiɛnsi ni juruw

A filɛ LICENSE kɔnɔ; a dafara npm kan i ko dsh-context-hub.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

