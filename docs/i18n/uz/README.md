[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekst Markazi

DeepSeek Harness (DSH) uchun kontekst siqish, xotira va tahlilni bitta paketda birlashtiruvchi yagona plagin: bir marta oʻrnatish, host tomonida qurish talab qilmaydigan sof ESM JavaScript, maʼlumotlar mahalliy SQLite da.

## Asosiy xususiyatlar

- Xotira: turn/end da joriy model 5 sifat mezonidan oʻtgan tuzilgan xotiralarni ajratib oladi va SQLite ga saqlaydi
- Eslash: kalit soʻz + FTS5 trigram gibrid baholash, sinonim kengaytirish, doira ogʻirliklari va vaqt soʻnishi, ixtiyoriy vektor oʻxshashligi; keyingi qadamga «faqat maʼlumot uchun» deb kiritiladi
- Siqish: DSH ning mahalliy kompaktlashidan foydalanadi; compactor: hub boʻlsa summarize() ni oʻraydi va xulosalarni qidiriladigan xotira sifatida saqlaydi
- Tiklash: siqilgan qismlar bilan toʻliq jurnalda qidirish, seq oraligʻi, xulosa boʻyicha tiklash yoki N qadamga qaytariladigan unfold
- Tahlil va audit: token sarfi, suv belgisi, xotira tarkibi, yumshoq oʻchirish, audit zanjiri, JSON eksporti, aloqa grafi va xabar indeksi
- Qatʼiy byudjet: har eslash uchun 1200 token va 4000 ms cheklov; 7 tillik panel, darhol almashish

## Tez boshlash

Oʻrnatish (npm, slim paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Yoki Marketplace → Add Index → Context Hub orqali; mahalliy papka yoki bogʻliqliklar bilan .tgz ham qoʻllab-quvvatlanadi.
Manbani tahrirlagandan keyin qayta oʻrnatmasdan yuklash: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Buyruqlar: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Tizim talablari

Paketni qoʻllab-quvvatlaydigan DeepSeek Harness; oʻrnatish uchun Node.js/npm; mahalliy vektorlar `cd embed && npm install --ignore-scripts` talab qiladi.

## Izohlar

- ctx.tools.register dagi `parameters` / `output.schema` standart JSON Schema (`required: [...]` massivi) boʻlishi kerak.
- Toʻliq hujjatlar va tavsiflar docs/ va docs/i18n/ da Xitoy va Ingliz tillarida mavjud.

## Litsenziya va eʼtirof

Repozitoriyadagi LICENSE ga qarang; npm da dsh-context-hub nomi bilan eʼlon qilingan.

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](../../../README.md)

