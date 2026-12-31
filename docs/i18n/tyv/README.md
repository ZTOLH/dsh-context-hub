[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Контексттиг чээли

Бир-ле plugin, компактизацияны, сеткилди болгаш бодалды бир DSH бундеге чедирип турар: бир катап хыналда, таза ESM JavaScript хостунче, монтаж чокка, база даталарны локалдыг SQLite-те сактып каан.

## Функциялар

- Мемори: 5-ки шынарлыг критерийлерни чедиишкинниг эрткени дээш, амгы модель структуралыг мемерияларны SQLite-ке бижип бээрге,
- Чагырга: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; inserted into the next step as reference only
- Чадаанның шынарлыг: context_hub_probe тестирлеп көргеш, топ-k деңзиин чедип алыр; context_Hub_Explain бир чүүлге баллды бээр
- _Чаа-биле: сессия/хөреңгини/глобалдыг деңзилер, TTL архиви, күштү эвакуациялаары болгаш чамдыкка шилчип алыры
- Компактизация: нативный DSH компактизацию с compactor: hub it wraps summarize() и хранит резюме как искаемый мемор
- Чадаан-ареалга септелге: чамдыкта чартык сессияның журналын, амгы үеде чартык ареалды база киирер, болгаш оригиналды сеq аралдарже, резюмеге азы катап ажытканга салгаш, шынарлыг кылдыр септеп бээр
- Координаттар
- Күжүктүг бюджет: бир катап үнүп келирге, 1200 токен болгаш 4000 мс-те чеде бээр; үе чокта чүү-даа үнүп келбейн, чүгле часкаашкынның үеден аңгыда, бижиттинген

## Шынжыры-биле эгелей бээр

Чадаанар (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ажыы-биле Marketplace -> Add Index -> Context Hub; локалдыг каталогтар болгаш.tgz архивтер база деткип турар.
Баштапкы кодту септеп алгаш, катап-катап салырга: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
1980 чылд `/context-hub compact` ан `/context-hub status` тура: `/context-hub review` ZTP-2, Z `/context-hub forget/supersede/audit/log/export` TP3, ZT-4.

## Негелделер

DeepSeek Harness with bundle support; Node.js/npm for installation; local vectors require `cd embed && npm install --ignore-scripts` (англ.)

## _Чаа

- `parameters` 198 `output.schema` 0 чылдан тура, «СССР-ниң күрүне шаңналдары» деп аттыг медальдарны (№ 236) база бир ката `required: [...]` п тывыскан.
- Документацияны болгаш спецификацияларны дүргени-биле англи болгаш китай дылдарда docs/ and docs /i18n/ деп адрестерде ап болур.

## Лицензия

LICENSE деп документти көрүп алыңар; ол npm-де dsh-context-hub кылдыр парлалгалыг.

---

Болгаан медээлерни, скриншоттарны болгаш кежигүннерни көрүңерем: [Чаңгыс-даа ажык эвес уннар бар.](../../../README.md)

