[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Hub y'imiterere

Plugin imwe ihuriza hamwe compaction, ubwibukwa n'ibitekerezo mu gihangano kimwe cya DSH: shyiraho rimwe, JavaScript ya ESM nyayo kuri host nta ntambwe yo kubaka, no kubika amakuru muri SQLite y'aho.

## Imirimo

- Kwibuka: mu gihe cy'ihindukira/irangiza, icyitegererezo gikorerwamo ubu bufasha kivanaho ibyifuzo byateguwe birenga ibipimo 5 by'ubwiza mbere yo kwandikwa muri SQLite
- Kwibuka: ijambo ry'ibanze rya hybrid + FTS5 trigram scoring ifite ibisobanuro by'inyongera, ingano y'ubugari n'igihe cyo gusenyuka, byibuze bifatanyije na vector similarity; injected mu ntambwe ikurikira nk'ihame gusa
- Uburyo bwo kuvana: context_hub_probe igerageza igipimo cyo hejuru-k cy'ibitekerezo hamwe n'ibibazo byakozwe ubwabyo; context_hub _ explain itanga ibice by'ibice ku ngingo
- Ubuyobozi: Gahunda/igishoro/Ibice by'Isi Yose, Kurinda TTL, Guca ubushobozi no gusimbura amakimbirane
- Compaction: ikoresha compaction DSH kavukire; hamwe na compactor: hub irapfuka raporo() kandi ibika raporo nk'ibyibutse
- Kugarura intera yajyanyweho: ashakisha inyandiko yuzuye y'icyumweru harimo n'ibice byajyanye nacyo, kandi agasubiza inyandiko y'umwimerere ku buryo bw'ububiko, mu magambo make cyangwa mu buryo bushobora guhindurwa
- Ibimenyetso by'ibanze n'ibikoresho by'ubushakashatsi: ubuso bw'imiterere n'ibimenyetso byose, gusenya inyandiko, ibisabwa byo gutanga, amazi y'amazi, ibipimo byahindutse, guhuzwa vuba, ibarura ry'ibyibukijwe, indangamuntu y'ubutumwa, igipimo cy'ibiciro, kwihana mu buryo bworoshye, ingufu z'ubugenzuzi no kohereza JSON
- Budget ikomeye: igiteranyo kimwe cyo kwibuka gihabwa 1200 token na 4000 ms; igihe cy'ikiruhuko nta kintu kiyifashishwa kandi igihe cyo kwibuka gusa ni cyo kiba cyaranditswe

## Gutangira vuba

Gushyiraho (npm, igipfunsi gito): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Cyangwa ukoresheje Marketplace -> Add Index -> Context Hub; amabaruwa yo mu karere n'ibikoresho bya.tgz bifite ibyo byigenga nabyo birashyigikiwe.
Kwongera gupakira nyuma yo guhindura isoko utayisubitse: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amategeko: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Ibyo usabwa

DeepSeek Harness ifite inkunga ya bundle; Node.js/npm yo gushyirwamo; vecteurs z'aho bikenera `cd embed && npm install --ignore-scripts`.

## Ibimenyetso

- `parameters` / `output.schema` muri ctx.tools.register igomba kuba ari JSON Schema y'ibanze (urutonde `required: [...]`).
- Ibitabo byose n'amabwiriza byatanzwe biri mu rurimi rw'igishinwa cyoroheje n'icyongereza, biboneka ku rubuga rwa docs/ na docs/i18n/.

## Imirimo y'ubucuruzi

Reba LICENSE mu bubiko; yasohotse kuri npm nk'ikigo cy'imiterere ya dsh.

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

