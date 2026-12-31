[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Ny plugin mampiavaka dia nampiditra ny fahana, ny vondrona sy ny fahana amin’ny DSH bundle: famaranana ny fahana, ny ESM JavaScript amin’ny host ary mampiditra ny fahana, ary ny data dia nandritra amin’ny SQLite lokal.

## Endri-javatra

- Vondrona: ny model mampiavaka dia nampiditra ny vondrona mampiavaka sy ny fahana mampiavaka amin’ny 5 fahana mampiavaka, ary ny vondrona dia nandritra amin’ny SQLite.
- Vondrona: ny fahana ny fahana + FTS5 trigram sy ny fahana ny fahana, ny fahana ny fahana ary ny fahana ny fahana, mampiditra ny fahana ny fahana amin’ny fahana ny fahana.
- Ny fahana ny vondrona: ny tany mampiditra ny vondrona ny fahatongavana ny vondrona sy ny fahatongavana ny vondrona amin’ny vondrona
- Ny fahafahana: ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona sy ny vondrona ny vondrona
- Ny fahalalam-baovana: ny fahalalam-baovana ny vondrona; nandritra ny vondrona, ny vondrona amin’ny vondrona ny vondrona amin’ny vondrona
- Ny fahalalam-baovana ny vondrona: ny fahalalam-baovana ny vondrona ny vondrona sy ny vondrona ny vondrona, ary ny vondrona ny vondrona amin’ny vondrona
- Ny fahafahana sy ny vondrona: ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona, ny vondrona ny vondrona
- Ny fahafahana ny vondrona: ny vondrona ny vondrona amin’ny vondrona 1200 sy 4000 ms; nandritra ny vondrona, ary ny vondrona ny vondrona amin’ny vondrona

## Manomboka haingana

Famaranana (npm, vondrona): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Izy ireo mampiditra ny Marketplace -> Famaranana ny Vondrona -> Context Hub; ny vondrona ny vondrona sy ny.tgz amin’ny vondrona amin’ny vondrona amin’ny vondrona
Famaranana ny vondrona ny vondrona nandritra ny vondrona: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ny vondrona: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Fepetra takiana

DeepSeek Harness sy fahalalam-baovana; Node.js/npm amin’ny vondrona; ny vondrona ny vondrona amin’ny vondrona

## Fanamarihana

- `parameters` / `output.schema` an’ny ctx.tools.register dia ny vondrona ny vondrona (ny vondrona ny vondrona)
- Ny fahatongavana sy ny fahalalam-baovana dia tsy maintsy amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baovana amin’ny fahatongavana sy ny fahalalam-baov

## Fahazoan-dàlana sy trosa

Nampiditra ny LICENSE dia anaty ankaparitry ny repository; nampiditra ho npm anaty dsh-context-hub.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

