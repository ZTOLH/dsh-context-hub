[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Контекстияб хаб

1980-абилел соназдаго, «Система» абураб программаялда рекъон, гIуцIана ва хIалтIизабулеб букIана «Центральный архив», гьебги буго Дагъистаналъул тарихалъулгун этнографиялъул музей.

## ФункцIиял

- Мемори: SQLite-ялде хъван хадуб, хIалтIи/хIанкIалда, кIвар бугеб модельалъул структурал мемориял 5 даражаялъул критериял тIаде рачине руго
- Recall: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- ТIаде босиялъул сифат: context_hub_probe-ца тестирал топ-k рохелалъул даража хIалтIизарулел руго чIахIиял суалазда; context_Hub_Explain-алъ кьела элементал-цогоял балазул бутIабазде
- ГIуцIи: сессия/проект/глобалиял даражаби, TTL архивирование, потенциальная выселение и конфликтные замены
- Compression: реупотребляет начальное DSH сжатие; с compactor: hub оно обворачивает summarize() и хранит резюме как искаемые памяти
- folded-range restoration: searches the full session log including folded ranges, and restores original text by seq range, summary or reversible unfold
- Информация ва аудит: контексталъул бетIер ва умумузул токенал, композициялъул бутIа, рищиязда жанибе бачун, гIусманияб цIар, тIаде жубан диапазонал, ахираб компактация, хотираялъул композиция, хабаразул индекс, багьаяб кIвар, гъваридаб хIалтIизавизе, аудиториял чIел ва JSON экспорт
- Бухгалтарияб бюджет: цо-цо реципрок инъекционалъул гIоркьохъеб къадар 1200 токен ва 4000 мс; тайм-аутта щибго иньекцион гьечIо, амма реципромутги хъвана

## ЦIикIкIун байбихьи

Устанавить (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ёги Marketplace -> ХIадурай индекса -> Контекст хаб; локалиял каталогал ва.tgz архивал хIалтIизарулел руго.
Пара `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)` л
Команда `/context-hub compact` б `/context-hub status` и:, `/context-hub review`, ZZT2 `/context-hub forget/supersede/audit/log/export` Z, ЗТ3З.

## Требования

DeepSeek Harness bundle-гун; Node.js/npm лъуни; локалиял векторазул мурад буго `cd embed && npm install --ignore-scripts`.

## Нужные заметки

- `parameters` / `output.schema` ctx.tools.register букIине ккола стандартияб JSON Schema (аррей `required: [...]`).
- Цо-цо документация ва спецификациял руго кириллицаялда, руссияб мацIалда ва англиялъулъ docs/ ва docs /i18n/.

## Лицензиял ва сертификациял

ГIемераб информация бук1ана репозиториялда, амма гьеб ц1ализе рес гьеч1о.

---

ГIемераб баянал, скриншоталги ва цоцалъ документацияги цIехезе кколев [Содробненное китайское README](../../../README.md)

