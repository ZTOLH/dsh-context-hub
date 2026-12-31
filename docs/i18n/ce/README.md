[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Контекст Хаб

Бер плагин, күп җылын, мемори һәм инсайтларны бер DSH бандында бирә: һәм җылын җылын җылын җылын җылын.

## Функции

- Мемори: җылын җылын җылын җылын җылын җылын җылын җылын җылын җылын.
- Үзенә җылын: гибрид җылын + FTS5 триграмм җылын, синонимларны күрәтә, җылын җылын җылын, җылын җылын җылын; җылын җылын җылын җылын.
- Илгаштәр қайта: context_hub_probe төбәк күрсәтмәләр белән сәләт җылынган; context_hub_explain һәм һәр күрсәтмәнең баллларын күрсәтә
- Илгаштәр: сессия/проект/глобаль төбәк, TTL архивлау, күрсәтмәләр һәм конфликтларны җылынган
- Күрсәтмәләр: дәвам итәлән җылынган DSH күрсәтмәләре; компактор булып җылынган, hub-да summarize() һәм күрсәтмәләрне ашыу өчен табигать күрсәтмәләр күрсәтә
- Күрсәтмәләр җылынган күрсәтмәләре: сессияның төбәк күрсәтмәләренә һәм җылынган күрсәтмәләрне күрсәтә, һәм җылынган күрсәтмәләрне сәләт җылынган күрсәтмәләр белән җылынган
- Илгаштәр һәм аудит: контекст үзенә, төбәк күрсәтмәләре, үзенә була, җылынган күрсәтмәләр, җылынган күрсәтмәләр, аудит һәм JSON үзенә
- Төбәк қайта: һәр җылынган күрсәтмә 1200 төбәк һәм 4000 мс күрсәтмәләренә җылынган; җылынган күрсәтмәләрне җылынган күрсәтмәләрне җылынган

## Quick Start

Илгаштәр (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
һәм Marketplace -> Add Index -> Context Hub; локаль директорияләр һәм.tgz архивлары күрсәтмәләре белән дә җылынган
Илгаштәрне үзгәреш була, җылынган күрсәтмәләрне җылынган: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Командалар: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Рекомендации

DeepSeek Harness булып җылынган; Node.js/npm өчен илгаштәр; локаль векторлар җылынган `cd embed && npm install --ignore-scripts`

## Ноты

- `parameters` / `output.schema` ctx.tools.register дә җылынган стандарт JSON Schema (массив `required: [...]`)
- Нэг кэй аркэй таулаш һәм төрлән күрсәтмәләр дәвам итә, docs/ һәм docs/i18n/ күрсәтмәләрдә.

## Licence & Credits

Лайцензияны репозиториенда күрә; npm-та dsh-context-hub күрсәтмәләре булган.

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

