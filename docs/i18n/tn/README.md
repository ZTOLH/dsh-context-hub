[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin e le nngwe e e kopanyang go kgokaganyetsa, go gakologelwa le go tlhaloganya dilo mmogo mo sephuthelwaneng se le sengwe sa DSH: tsenya gangwe fela, go dirisa ESM JavaScript ka phepa mo mogaleng o o sa direng sepe, le tshedimosetso e e bolokilweng mo SQLite ya lefelo.

## Dikarolo

- Mogopolo: Kwa bofelong jwa modelo o o mo nakong, o ntsha megopolo e e rulagantsweng e e fetang ditekanyetso tse 5 tsa boleng pele ga e kwalwa go ya kwa SQLite
- Gakologelwa: lefoko la konokono la hybrid + FTS5 trigram scoring le tshwaetso ya go atolosa, kgetsego ya bogolo jwa bokao le go senyega ga nako, fa e le gore go ka dirwa jalo le go tshwana ga vector; tsentse mo kgatong e e latelang jaaka referense fela
- Boleng jwa go bona: context_hub_probe e leka gore go dirwe eng ka dipotso tse di itiretsweng; context_hub _ explain e naya dipalo tsa ntlha nngwe le nngwe
- Puso: dipokano/ditiro/dikgaolo tsa lefatshe, go boloka TTL, go ntshiwa ga bokgoni le go emisediwa ga dikgotlhang
- Compaction: e dirisa DSH compaction ya tlholego; ka compactor: hub e phutha summary() mme e boloka dikakantsho jaaka souvenir tse di ka batlisisiwang
- Go busetsa dilo kwa morago: go senka log ya thulaganyo yotlhe go akaretsa le mafelo a a bofitlha, mme go busetsa mafoko a ntlhantlha ka go latelana ga mafelo, kakaretso kgotsa go phutholola dilo ka tsela e e sa fetogeng
- Go bona le go tlhatlhoba: bogodimo jwa seemo le palo ya matshwao, go kgaoganngwa ga dikwalo, poloko ya dipholo, letshwao la metsi, mefuta e e boletsweng, go kgomaretsa bosheng jaana, go tlhamiwa ga memori, index ya molaetsa, sekgoreletsi sa ditshenyegelo, go phimolwa ka bonolo, ketane ya tlhatlhobo le go romelwa ga JSON
- Tekanyetso e e thata: go tsenngwa ga letshwao la go golola le le lengwe fela go lekanyeditswe mo go 1200 tokens le 4000 ms; ka nako ya go khutla ga tshupo ga go dirisiwe sepe mme go kwalwa fela nako ya go golola

## Simolola ka Bonako

Go tsenya (npm, kgolokwe e tshesane): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kana ka Marketplace -> Add Index -> Context Hub; direkhoto tsa mo lefelong le diarchiviki tsa.tgz tse di nang le dilo tse di ikaegileng le tsone di a tshegediwa.
Tsaya gape fa o sena go fetola motswedi wa tshedimosetso kwantle ga go e tsenya sesha: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Taolo: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Ditlhokego

DeepSeek Harness e na le tshegetso ya kgokagano; Node.js/npm go tsenngwa; di-vector tsa mo lefelong di tlhoka `cd embed && npm install --ignore-scripts`.

## Dintlha

- `parameters` / `output.schema` mo ctx.tools.register e tshwanetse ya nna JSON Schema (array `required: [...]`).
- Ditokomane tse di feletseng le ditlhaka tsa tsone di teng ka Se-China se se Tlhofofaditsweng le ka Seesemane mo go docs/ le docs/i18n/.

## Laesense & Dikadimo

Bona LENTSE mo go rekhoto; e gatisitswe ka npm jaaka dsh-context-hub.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

