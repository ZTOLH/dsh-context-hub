[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Il-plugin li jkunu jkunu jkunu kompreszjoni, memorija u ġewwa f’ unik DSH bundle: qiegħa b’kun, JavaScript ESM tal-karatter b’kun kien, u il-dati jkunu jkunu f’ SQLite lokal.

## Karatteristiċi

- Memorja: fil-ħajt jew fil-karatter, il-modelli aktar jikbru memorji strukturali li jkunu jkunu f’ 5 kriterji tal-qalitajj, b’kun jkunu jkunu f’ SQLite.
- Rikall: ħajt tal-karatter + FTS5 trigram scoring bil-ġewwa tal-simili, ġewwa tal-ħajt u jkunu jkunu jkunu b’kun il-karatter tal-ġewwa; jkunu jkunu jkunu f’ il-ġewwa tal-karatter b’kun.
- Mħarġa tal-karatter: jikbru il-ħajt ta’ top-k madwar il-karatter jew il-karatter li jgħidu b’kumpanja; context_hub_explain jibbukkja il-karatter li jgħidu b’kumpanja
- Gwewa: tajjeb, proġett jew globali, archivazzjoni TTL, evičjon tal-kapacità u konflikk jikbru
- Kompakżjon: jikbru il-kompakżjon nativ tal-DSH; b’kompaktor: hub jikbru summarize() u jkunu l-ħajt li jgħidu b’kumpanja bil-karatter
- Restituzzjoni tal-ħajt tal-ħajt: jikbru il-log ta’ session kif jkunu il-ħajt tal-ħajt, u jirrestitu l-ħajt oriġinari b’kumpanja, ħajt ta’ seq, summary jew ġieħa b’kumpanja
- Il-ħajt u il-kontroll: il-superfisija tal-karatter, il-karatter totali, il-karatter li jgħidu b’kumpanja, il-karatter li jgħidu b’kumpanja, il-ħajt tal-ħajt, il-karatter li jgħidu b’kumpanja, il-karatter li jgħidu b’kumpanja, il-karatter li jgħidu b’kumpanja, il-karatter li jgħidu b’kumpanja, il-karatter li jgħidu b’kumpanja, il-karatter li jgħidu b’kumpanja
- Budaż tal-karatter: il-karatter li jgħidu b’kumpanja jkunu kappi 1200 karatter u 4000 ms; fil-karatter li jgħidu b’kumpanja, jkunu kappi 1200 karatter u 4000 ms; fil-karatter li jgħidu b’kumpanja, jkunu kappi 1200 karatter u 4000 ms

## Bidu malajr

Installazzjoni (npm, bundle slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
jew b’Marketplace → Add Index → Context Hub; jikkunnu diritti lokal li jkunu.tgz li jkunu kumpilati b’kumpanja
Rikaratter jekk jkunu ħajt li jgħidu b’kumpanja b’kumpanja: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandi: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Rekwiżiti

DeepSeek Harness bil-ġewwa tal-karatter; Node.js/npm li jkunu kappi b’kumpanja; il-vettore lokal jkunu kappi `cd embed && npm install --ignore-scripts`

## Noti

- `parameters` / `output.schema` fil-ctx.tools.register jikbru schema JSON standard (array `required: [...]`)
- Il-karatteristika u spissifikazzjoni jkunu disponibbli fil-Maltesi u Ingliż under docs/ u docs/i18n/.

## Il-liċenzja u l-krediti

Jikbru LICENSE fil-repo; il-karatteristika jikbru fuq npm b’dsh-context-hub.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

