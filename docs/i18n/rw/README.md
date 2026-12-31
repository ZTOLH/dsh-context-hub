[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-imiterere-hub - Context Hub

Ikirimo kimwe gihuza guhuza, kwibuka no gusobanukirwa hamwe mu gikapu kimwe cya DSH: shyira rimwe, ESM JavaScript isukuye kuri serivisi nta ntambwe yo kubaka, kandi amakuru abitswe muri SQLite ya hano.

## Imirimo

- Kwibuka: kuhindura / kurangiza, igishushanyo gihari gikuramo kwibuka byateguwe binyuze mu bipimo 5 byiza mbere yo kwandikwa muri SQLite
- Kwibuka: ijambo ry'ingenzi rya hybrid + FTS5 trigram igaragaza amanota hamwe no kwagura imvugo, gupima urwego n'igihe cyo gutakaza igihe, byemewe guhuzwa n'ubusabane bwa vector; yinjijwe mu ntambwe ikurikira nk'icyerekezo gusa
- Ubwiza bwo gushaka: context_hub_probe igerageza hejuru-k hit rate hamwe n'ibibazo byakozwe; context_hub _ explain itanga amanota kuri buri kintu
- Ubuyobozi: icyiciro/umushinga/ibyiciro byisi, kubika TTL, kwimura ubushobozi no gusimbura amakimbirane
- Gucunga: ikoresha guhuza DSH kavukire; hamwe na compactor: hub irafunga mu ncamake kandi ibika mu ncamakuri nk'ibyibuka byo gushakisha
- Gusubizaho-range: ishakisha igitabo cyose cya session harimo n'ibice bifunze, kandi gisubirana inyandiko y'umwimerere muburyo bw'urukurikirane, incamake cyangwa gusobanura bugaruka
- Ibimenyetso by'ibanze n'igenzura: imiterere y'urubuga n'ibimenyetso byose, gutondekanya igipimo, ibikabyo byo gutanga, watermark, intera yagabanijwe, guhuza vuba, igipimo cy'ibyibukwa, indangamuntu y'ubutumwa, igiciro cy'ibiciro, gusiba byoroshye, umuyoboro wo kugenzura no kohereza JSON
- Ingengo y'imari ikomeye: ishakisha rimwe ryibutsa ryakorewe ku bipimo 1200 na 4000 ms; mugihe cyo guhagarika nta kintu cyinjijwe kandi gusa igihe cyo kwibuka kiranditswe

## Gutangira vuba

Shyiraho (npm, igitereko gito): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Cyangwa ukoresheje isoko -> Ongeraho Index -> Context Hub; ibitabo byibanze hamwe na.tgz ububiko hamwe n'ubudehe nabyo birashyigikiwe.
Ongera ufungure nyuma yo guhindura isoko udashyizeho: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amabwiriza: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Ibyo usabwa

DeepSeek Harness hamwe no gushyigikira ibitereko; Node.js / npm yo kwishyiriraho; vectors zo mukarere zisaba `cd embed && npm install --ignore-scripts`.

## Ibimenyetso

- `parameters` / `output.schema` muri ctx.tools.register igomba kuba Standard JSON Schema (urutonde `required: [...]`).
- Inyandiko zose n'ibisobanuro birambuye biboneka mu Gishinwa cyoroshye no mu Cyongereza ku mpapuro zo mu byangombwa/ na docs/ i18n/.

## Imirimo y'ubucuruzi

Reba LICENSE mu bubiko; byasohotse kuri npm nka dsh-context-hub.

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

