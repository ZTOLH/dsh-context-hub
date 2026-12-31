[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Контекст центр

Плъыжь плIанитI, зы IэщIагъэлIым и дежкIэ, я фIыщIэр, я щIэныгъэр, я зэфIэкIыр, я гъащIэр яхъумэу, я гулъытэм хуэзыщIа цIыху куэди ябгъэдэлъщ.

## Iэмалхэр

- Мемори: ужькIэ/фэндым, щыIэ Iэмэпсымэм и структурыр къищIыжу мэмырхэр я псор 5-рэ щыхьэт техъуэ купщIафIэхэм ехьэлIауэ SQLite-м къыщащта нэужь
- IуэрыIуатэ: тхыбзэм и псалъэ купщIафIэ + FTS5 триграмм щыхьэт техъуэ синоним зи фIэщхъуныгъэкIэ, мащабым ехьэлIауэ икIи зэманыр зыхищIыкIыу, дамыгъэ зэгухьэныгъэм и лъэныкъуэкIи; къыдыхэта иужьрей лъэбакъуэм референцэу
- IэщIагъэлIхэр
- Iуэху еплъыкIэ: сеанс/ проект/ глобальнэ щIыпIэхэр, TTL архивирование, capacity eviction and conflict supersede
- IуэрыIуатэ: дэнэкIи иужькIэ ис DSH-м я уэрэжыр; Iуэрахъуэ: хабым ехьэлIауэ, summarize () -р щIыпIэу щытщ икIи зыхъумэжрэ сумеркэхэр ищIэн хуейуэ
- IуэрыIуатэм и ужькIэ
- IуэхуфIхэр икIи аудит: контекст бгъуэщIэ, ипэкIэ щыIэ щIыкIэр, зыхагъэкIа Iэмалыр, уитыр, пэжщIыжа лъэныкъуэр, иджырей зэбгрыкIыу, мэжджыт индекс, cost curve, soft delete, audit chain and JSON export
- IэщIагъэлI бюджет: зы реcall инъэсу и кIуэцIыр 1200 токенрэ 4000 мсэ-кIэ; timeout-м деж сытми нэпс щIэт, recall-timeout-мкIэ лIыхъужьщ

## ПIалъэ кIэщIым и щыхьэт

Iуащхьэмах `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")` уэ
Iэмал имыIэу,.tgz-р ипэ къихуэу, ди фIэщ мэхъу а файлыр щIыпIэ купщIафIэхэм я деж щылажьэу щытын хуейуэ.
IуэрыIуатэр здытегъэкIа нэужь, и зыужьыкIэр къэдгъэувэнукъым: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Командэ `/context-hub compact` хэ `/context-hub status` р:, `/context-hub review`, ztp2 `/context-hub forget/supersede/audit/log/export` z, zt3z.

## Iэмалхэр

DeepSeek Harness with bundle support; Node.js/npm for installation; local vectors require `cd embed && npm install --ignore-scripts`.

## НэхъыщIэ

- `parameters` / `output.schema` in ctx.tools.register тщIэ стандарт JSON Schema (array `required: [...]`).
- IэщIагъэлIхэр, лэжьэкIэр, щIэныгъэр, хабзэхэр, нэгъуэщIхэри.

## Лицензэ & Iуэхутхьэбзэхэр

ЩIылъагъу LICENSE репозиторийм; къыщыдэкIащ npm-м дш-контекст-хуб.

---

Iэмал куэдкIэ, щыхьэт техъуэ документацием и здымахуэм папщIэ пхигъэкIын хуейщ [IэщIагъэлIхэр](../../../README.md)

