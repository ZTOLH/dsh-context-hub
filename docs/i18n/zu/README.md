[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

One plugin that brings compaction, memory and insights together in a single DSH bundle: install once, pure ESM JavaScript on the host with no build step, and data stored in local SQLite.

## Izici

- Memory: at turn/end, the current model extracts structured memories that pass 5 quality criteria before being written to SQLite
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Ukuphela wokuhlala: context_hub_probe amalisa kweni kumthethwa kakhulu kweni kuthi kakhulu; context_hub_explain amabonisa ukwazi wokuhlala kweni kakhulu
- Umgama: umthethwa kweni session/project/global, ukuze kwenza kakhulu, ukuthi kakhulu, ukuthi kakhulu, ukuthi kakhulu
- Ukuphela: amalisa ukuphela wokuhlala kweni DSH; kwenza kakhulu, hub amabonisa summarize() kwesibili esibili kakhulu kwenzelela
- Ukuze kusuka kweni mthethwa: amalisa kweni log kweni session kwenzelela, kwenzelela kweni mthethwa, kwenzelele kweni kakhulu, ukuthi kakhulu
- Ukuphela wokuhlala kwesibili: ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala, ukuphela wokuhlala
- Ukuphela wokuhlala: kakhulu kweni kuthi kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakhulu kakh

## Qala Ngokushesha

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ukuze amalaza kwa Marketplace -> Add Index -> Context Hub; amalaza kweni lokho ya lokho leliphakisa na.tgz amalaza kweni kweni kungakho kweni lokho ya lokho leliphakisa na.tgz
Ukuphela kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakhulu kwenze kakh
Ikhaya: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Izidingo

DeepSeek Harness kwesibili ya bundle; Node.js/npm kwenza kweni; vectors lokho kwenza `cd embed && npm install --ignore-scripts`

## Amanothi

- `parameters` / `output.schema` andlala kweni ctx.tools.register sasika kakhulu JSON Schema (array `required: [...]`)
- Ukwenza wokuphela kwa isiphi kwa Zulu kwa Zulu kwa docs/ kwa docs/i18n/

## Amalayisense Nezikweletu

Ukwenza wokuphela kwa isiphi kwa Zulu kwa Zulu kwa repo; abalaki kwa npm as dsh-context-hub

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

