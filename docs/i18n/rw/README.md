[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Icyerekezo cy'ibivugwa

Plugin imwe ihuza guhuza, kwibuka no gusobanukirwa hamwe mu gikapu kimwe cya DSH: gushiraho rimwe, ESM JavaScript isukuye kuri nyirubwite nta ntambwe yo kubaka, kandi amakuru abitswe muri SQLite ya hano.

## Imirimo

- Kwibuka: mu guhinduranya / kurangiza, igishushanyo gihari gikuraho kwibuka byateguwe binyuze mu bipimo 5 byiza mbere yo kwandikwa muri SQLite
- Kwibutsa: ijambo ry'ingenzi rya hybrid + FTS5 trigram amanota hamwe no kwagura ibigereranyo, gupima urwego n'igihe cyo kugabanuka, bishobora guhuzwa no kumera kimwe kwa vector; byinjijwe mu ntambwe ikurikira nk'icyerekezo gusa
- Ubwiza bwo gushaka: context_hub_probe igerageza hejuru-k hit rate hamwe n'ibibazo byakozwe; context_hub _ explain itanga amanota kuri buri kintu
- Imiyoborere: icyiciro/umushinga/urwego rwisi yose, kubika TTL, kwimura ubushobozi no gusimbura amakimbirane
- Kwiyunga: ikoresha kwihuza kwa DSH kavukire; hamwe na compactor: hub irapfukirana mu magambo ahinnye kandi ibika imyirondoro nk'ibintu bishobora gushakishwa
- Gushushanya-gushushanya kugarura: gushakisha inyandiko yuzuye yigihe cyose harimo n'ibice bishushanya, no gusubiza inyandiko yumwimerere na seq range, incamake cyangwa gusobanura bidasubirwaho
- Ibisobanuro n'igenzura: imiterere y'urubuga n'ibimenyetso byose, gutandukanya igipimo cy'umurongo, ibikabyo byoherezwa, watermark, intera yagabanijwe, guhuza vuba, igipimo cyo mu bwenge, indangamuntu y'ubutumwa, igiciro cy'ibiciro, gusiba byoroshye, umuyoboro wo kugenzura no kohereza JSON
- Ingengo y'imari ikomeye: ishakishwa rimwe ryibutsa rifite imipaka kuri 1200 tokens na 4000 ms; mugihe cyo guhagarika nta kintu cyinjijwe kandi gusa igihe cyo kwibuka-cyararangiye kirandikwa

## Gutangira vuba

Shyiraho (npm, igitereko gito): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Cyangwa ukoresheje isoko -> Ongeraho Index -> Context Hub; ibitabo byibanze n'ububiko bwa.tgz hamwe n'ibishingiraho nabyo birashyigikiwe.
Ongera ufungure nyuma yo guhindura isoko udashyizeho: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amabwiriza: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Ibyo usabwa

DeepSeek Harness hamwe no gushyigikira igiteranyo; Node.js / npm yo kwishyiriraho; vectors zo mukarere zisaba `cd embed && npm install --ignore-scripts`.

## Ibimenyetso

- `parameters` / `output.schema` muri ctx.tools.register igomba kuba Standard JSON Schema (urutonde `required: [...]`).
- Inyandiko zose n'ibisobanuro birambuye biboneka mu rurimi rw'igishinwa cyoroshye no mu cyongereza ku mpapuro/ na docs/ i18n/.

## Imirimo y'ubucuruzi

Reba LICENSE mu bubiko; yasohotse kuri npm nka dsh-context-hub.

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

