[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · **Русский** · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Контекстовый хаб

Один плагин, объединяющий сжатие контекста, память и аналитику в один bundle для DeepSeek Harness (DSH): установка один раз, чистый ESM JavaScript на стороне хоста без сборки, данные хранятся в локальной SQLite.

## Ключевые возможности

- Память: на turn/end текущая модель извлекает структурированные воспоминания, проходит 5 критериев качества и сохраняется в SQLite
- Отзыв: гибридный поиск по ключевым словам и FTS5 trigram с расширением синонимов, весами области и затуханием по времени, плюс опциональное векторное сходство; внедряется в следующий step с меткой «только для справки»
- Сжатие: использует нативную компактизацию DSH, при compactor: hub оборачивает summarize(); сводки сохраняются в память и доступны для поиска
- Восстановление: поиск по полному журналу включая свёрнутые участки, восстановление по диапазону seq, по сводке или обратимый unfold на N шагов
- Аналитика и аудит: расход токенов, порог заполнения (watermark), состав памяти, мягкое удаление, цепочка аудита, экспорт JSON, а также граф связей и индекс сообщений
- Жёсткий бюджет: лимит 1200 токенов и 4000 мс на отзыв; панель на 7 языков с мгновенным переключением

## Быстрый старт

Установка (npm, slim-пакет): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Или через Marketplace → Add Index → Context Hub; либо из локального каталога / .tgz-пакета с зависимостями.
Перезагрузка после правки исходников без переустановки: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Команды: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Требования

DeepSeek Harness с поддержкой bundle; Node.js/npm для установки; локальные векторы требуют `cd embed && npm install --ignore-scripts`.

## Примечания

- Параметры `parameters` / `output.schema` в ctx.tools.register должны быть стандартным JSON Schema (массив `required: [...]`).
- Полная документация и спецификации доступны на китайском и английском в docs/ и docs/i18n/.

## Лицензия и авторство

См. LICENSE в репозитории; опубликован на npm как dsh-context-hub.

---

Полные детали, скриншоты и технические заметки см. в [Полная документация на китайском](../../../README.md)

