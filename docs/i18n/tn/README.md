[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin e le nngwe e e tlisang kgokaganyo, segopodiso le temogo mmogo mo DSH bundle e le nngwe: tsenya gangwe fela, ESM JavaScript e e itshekileng mo mothong yo o e tsayang mme go sena kgato ya go e aga, le data e e bolokilweng mo SQLite ya selegae.

## Dikarolo

- Memori: ka go fetola / bofelo, ya jaanong ya sekao extracts ageletsweng dikgakologelo tse di fetang 5 boleng ditlhoko pele ga e ntse e ngotsweng go SQLite
- Gakologelwa: lefoko la konokono le le kopaneng + FTS5 trigram scoring ka go atolosa se se tshwanang, bokete jwa pharologano le go nyelela ga nako, fa go tlhokega e kopanngwa le go tshwana ga vector; e tsenngwa mo kgatong e e latelang jaaka tshupiso fela
- Boleng jwa go batla: context_hub_probe e leka top-k hit rate ka dipotsiso tse di itiretsweng; context_hub _explain e naya dipharologano tsa maduo a ntlha nngwe le nngwe
- Tsamaiso: mananeo/diporojeke/maemo a lefatshe ka bophara, go bolokiwa ga diakhaefe tsa TTL, go ntshiwa ga bokgoni le go emisediwa ga dikgotlhang
- Compaction: reuses native DSH compaction; ka compactor: hub e phuthela summary (() mme e boloka dikakgelo jaaka dikgakologelo tse di ka batliwang
- Go busetsa mo maemong a a phuthetsweng: e batla log ya kopano yotlhe go akaretsa le maemo a a phutsitsweng, mme e busetsa mokwalo wa tshimologo ka seq range, summary kgotsa unfold e e ka fetolwang
- Tshedimosetso le tshekatsheko: matshwao a bokafantle le palogotlhe, go kgaoganngwa ga popego, poloko ya tlhagiso, letshwaokemetsi, dipaka tse di phuthilweng, go pataganngwa ga bosheng, popego ya segopotso, tshupetso ya molaetsa, lekgoro la tlhotlhwa, phimola ka bonolo, ketane ya tshekatshekô le JSON
- Tekanyetsokabo e e thata: go tsenngwa ga letshwao le le lengwe fela go lekanyeditswe go 1200 tokens le 4000 ms; ka nako ya go khutla ga go na sepe se se tsentsweng mme ke letshwao la go khutla fela le le kwadiwang

## Simolola ka Bonako

Tsenya (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kgotsa ka Marketplace -> Add Index -> Context Hub; di-directory tsa selegae le.tgz archives tse di ikaegileng mo go tsone le tsona di a tshegediwa.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)` [Tlhatlhoba fa o batla go tsenya sesha]
Ditaolo: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Ditlhokego

DeepSeek Harness ka tshegetso ya kgogedi; Node.js/npm go tsenngwa; di-vector tsa selegae di tlhoka `cd embed && npm install --ignore-scripts`.

## Dintlha

- `parameters` / `output.schema` mo ctx.tools.register e tshwanetse go nna tekanyetso ya JSON Schema (setlhopha sa `required: [...]`).
- Go na le ditlankana tse di feletseng tsa tshedimosetso le dintlha ka botlalo ka Se-China se se Tlhofofaditsweng le ka Seesemane mo go docs/ le docs/ i18n/.

## Laesense & Dikadimo

Bona LICENSE mo bobolokelong; e gatisitswe mo npm jaaka dsh-context-hub.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

