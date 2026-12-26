[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · **Български** · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Контекстов център

Един плъгин, който обединява компресия на контекста, памет и анализи в един пакет за DeepSeek Harness (DSH): еднократна инсталация, чист ESM JavaScript на хоста без компилация, данни в локална SQLite.

## Основни функции

- Памет: при turn/end текущият модел извлича структурирани спомени, които минават през 5 критерия за качество преди запис в SQLite
- Извличане: хибридно оценяване ключови думи + FTS5 trigram с разширение на синоними, тегла на обхват и времевно затихване, по избор с векторно сходство; инжектира се в следващата стъпка като «само за справка»
- Компресия: използва родната компактизация на DSH; при compactor: hub обвива summarize() и пази обобщенията като търсими спомени
- Възстановяване: търсене в пълния журнал включително свитите части, възстановяване по seq диапазон, по обобщение или обратимо unfold за N стъпки
- Анализи и одит: разход на токени, воден знак, състав на паметта, меко изтриване, одитна верига, JSON експорт, граф на връзките и индекс на съобщенията
- Строг бюджет: лимит 1200 токена и 4000 ms за извличане; панел на 7 езика с мигновено превключване

## Бърз старт

Инсталация (npm, slim пакет): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Или чрез Marketplace → Add Index → Context Hub; поддържа се и локална папка или .tgz с зависимости.
Презареждане след промяна на изходния код без преинсталиране: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Команди: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Системни изисквания

DeepSeek Harness с поддръжка на пакети; Node.js/npm за инсталация; локалните вектори изискват `cd embed && npm install --ignore-scripts`.

## Бележки

- `parameters` / `output.schema` в ctx.tools.register трябва да са стандартна JSON Schema (масив `required: [...]`).
- Пълна документация и спецификации на китайски и английски в docs/ и docs/i18n/.

## Лиценз и признание

Вижте LICENSE в хранилището; публикуван на npm като dsh-context-hub.

---

За всички подробности, екранни снимки и технически бележки вижте [Пълна документация на китайски](../../../README.md)

