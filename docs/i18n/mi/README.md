[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

One plugin that brings compaction, memory and insights together in a single DSH bundle: install once, pure ESM JavaScript on the host with no build step, and data stored in local SQLite.

## Ngā āhuatanga

- Memory: at turn/end, the current model extracts structured memories that pass 5 quality criteria before being written to SQLite
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Kī te whakauru: kī te tāwhai kōrero ki te whakamātau hāngai, me te whakapātua o te tāwhai i te whakamātau hāngai
- Kāwanatanga: whakauru o te hāngai, te hāngai o te kōrero, te whakauru o te tīmata, me te whakapātua o te whakapātua
- Whakauru: whakauru te whakauru hāngai i te DSH; i te whakauru, kī te whakauru i te whakamātau me te whakauru o te tāwhai ki te hāngai
- Whakapātua o te whakauru: kī te whakaururuku ki te hāngai o te hāngai, me te whakapātua o te tāwhai i te tāwhai, me te whakapātua o te tāwhai
- Whakapātua me te whakauru: kī te whakapātua o te hāngai, te tāwhai o te tāwhai, te whakapātua o te tāwhai, te whakapātua o te tāwhai, te whakapātua o te tāwhai, te whakapātua o te tāwhai, te whakapātua o te tāwhai, te whakapātua o te tāwhai, te whakapātua o te tāwhai
- Whakauru hāngai: kī te whakauru o te tāwhai i te 1200 tāwhai me te 4000 ms; i te whakauru, kia tūhono te whakauru me te whakauru o te whakauru

## Te Tīmata Tere

Whakauru (npm, whakauru hāngai): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
I te whakauru ki te Marketplace -> Kī te Hāngai -> Context Hub; kia tūhono te hāngai o te hāngai me te.tgz i te hāngai
Whakauru i te whakauru o te hāngai, me te whakauru o te hāngai: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kōrero: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Ngā whakaritenga

DeepSeek Harness me te tāwhai o te hāngai; Node.js/npm i te whakauru; kia tūhono te hāngai o te tāwhai ki `cd embed && npm install --ignore-scripts`

## Ngā mōhiohio

- `parameters` / `output.schema` i te ctx.tools.register kei te whakauru o te JSON Schema (tāwhai `required: [...]`)
- Kī ake te whakapua mō te tāwhai me te tūhono i te docs/ me te docs/i18n/

## Raihana & Ngā Kaupapa

Kī ana te LICENSE i te whare; kī ana i npm ki dsh-context-hub

---

Mō ētahi atu taipitopito, pikitia me te tuhinga katoa, tirohia te [TE Pānui Kīngari Whakapaipai](../../../README.md)

