[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-bokao-hub — Bokao Hub

Plugin e le nngwe e e tlisang kgomaretso, segopotso le temogo mmogo mo DSH bundle e le nngwe: tsenya gangwe fela, ESM JavaScript e e itshekileng mo mothong yo o e tsayang mme go sena kgato ya go e aga, le data e e bolokilweng mo SQLite ya selegae.

## Dikarolo

- Memori: kwa go retologang/bofelo, ya jaanong ya sekao e ntsha dikgakologelo tse di rulagantsweng tse di fetisang 5 boleng jo bo maleba pele ga e kwalwa mo SQLite
- Gakologelwa: lefoko la konokono le le kopaneng + FTS5 trigram scoring ka go atolosa ga seane, go lekanyetsa bogolo jwa tiro le go fokotsega ga nako, fa o rata e kopanngwa le go tshwana ga vector; e tsenngwa mo kgatong e e latelang jaaka tshupiso fela
- Boleng jwa go batla: context_hub_probe e leka top-k hit rate ka dipotso tse di itiretsweng; context_hub _ explain e naya dikgala tsa ntlha ya sengwe le sengwe
- Puso: setlhopha/porojeke/dithutokatiso tsa lefatshe, go boloka TTL, go ntshiwa ga bokgoni le go emisediwa ga kgotlhang
- Go gatelelwa: go dirisa gape kgomaretso ya DSH; ka compactor: hub e phuthela summary (() mme e boloka dikakgelo jaaka dikgakologelo tse di ka batliwang
- Go busetsa mo go fologang: e batla log ya kopano yotlhe go akaretsa le go fologa ga mafelo, mme e busetsa mokwalo wa tshimologo ka seq range, summary kgotsa reverse unfold
- Tshedimosetso le tshekatsheko: bokafantle le ditshupo tsa palogotlhe, go kgaoganngwa ga popego, poloko ya kgatiso, letshwao la metsi, dipaka tse di phuthilweng, go patagana ga bosheng, popego ya segopotso, tshupetso ya molaetsa, lekgoro la tlhotlhwa, phimola bonolo, ketane ya tshekatshekô le JSON
- Hard budget: one recall injection is capped at 1200 tokens and 4000 ms; ka nako ya go khutla ga go na sepe se se tsenngwang mme ke fela fa nako ya go tlogela e le teng e e kwadisitsweng

## Simolola ka Bonako

Tsenya (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kgotsa ka Marketplace -> Add Index -> Context Hub; di-directory tsa selegae le.tgz archives tse di nang le dipopego tse di ikaegileng ka tsone le tsona di a tshegediwa.
Tsenya gape fa o sena go fetola motswedi wa gago kwa ntle ga go tsenya sesha: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ditaelo: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Ditlhokego

DeepSeek Harness ka tshegetso ya dikgolagano; Node.js/npm go e tsenya; di-vector tsa selegae di tlhoka `cd embed && npm install --ignore-scripts`.

## Dintlha

- `parameters` / `output.schema` mo ctx.tools.register e tshwanetse go nna JSON Schema ya maemo (motshepe wa `required: [...]`).
- Go na le tshedimosetso e e feletseng ya didirisiwa tseno ka Se-China se se Tlhofofaditsweng le Seesemane mo go docs/ le docs/ i18n/.

## Laesense & Dikadimo

Bona LICENSE mo bobolokelong; e gatisitswe mo npm jaaka dsh-context-hub.

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

