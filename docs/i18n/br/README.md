[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Un enlugellad a vod ar c'hrouiñ, ar memor hag an titouroù asambles en ur pakad DSH hepken: staliañ ur wech, JavaScript ESM glan war an ostiz hep pazenn sevel ebet, ha roadennoù enrollet e SQLite lec'hel.

## Perzhioù

- Memor: e fin/e fin, ar patrom bremanel a denn memoroù frammet a dremen 5 dezverk kalite a-raok bezañ skrivet e SQLite
- Soñjit: ger-alc'hwez hiron + skor trigramm FTS5 gant astenn ar c'heñveriañ, pouezañ an dachenn ha diskar an amzer, asambles gant heñvelder vektorel dre zibab; enporzhiet er pazenn da heul evel dave hepken
- Kalite an adtapout: context_hub_probe a amprou ar feur tizhout top-k gant goulennoù emgefreek; context_hub_explain a ro disrannoù ar poentoù dre elfenn
- Gouarnamant: liveoù emvod/raktres/hollek, diellaouiñ TTL, skarzhañ ar galloudoù hag an emgannoù a dremen
- Gwaskañ: adimplijout ar c'hompac'hañ DSH orin; gant compactor: hub e vez enrollet summarize() hag e vez enrollet an diverradennoù evel eñvorennoù a c'haller klask
- Adderaouekaat ar rannoù pleget: klask a ra e marilh an emvodoù klok en o zouez ar rannoù pleget, hag adtapout an destenn orin dre rann heuliañ, diverrañ pe digeriñ distro
- Dizoloadennoù ha gwiriadur: gorread an endro hag an tokennoù hollek, disrann ar c'hefluniadur, ar mirva disoc'h, ar filigrenn, ar rannoù pleget, ar c'hrouiñ nevez, ar c'hefluniadur memor, indez ar c'hemennadennoù, ar c'hrommenn goust, an dilemel dous, an enkadenn gwiriañ hag an ezporzhiañ JSON
- Budjed kalet: un ensinkladenn adtapout hepken a zo bevennet da 1200 jedouer ha 4000 ms; pa vez echuet ne vez enlakaet netra ha ne vez enrollet nemet an amzer-dremenet adtapout

## Loc' hañ buan

Staliañ (npm, pakad moan): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Pe dre Marketplace -> Add Index -> Context Hub; skoret eo ivez ar c'havlec'hioù lec'hel hag an dielloù.tgz gant dizalc'hiezhioù.
Adkargañ goude bezañ kemmet ar vammenn hep adstaliañ: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Urzhioù: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Reoù ret

DeepSeek Harness gant skoazell ar pakad; Node.js/npm evit ar staliañ; ar vektoroù lec'hel a c'houlenn `cd embed && npm install --ignore-scripts`.

## Notenn

- `parameters` / `output.schema` e ctx.tools.register a rank bezañ JSON Schema skoueriek (array `required: [...]`).
- Kavout a reer an teulioù hag ar spesadoù klok e sinaeg simplaet ha saozneg dindan docs/ ha docs/i18n/.

## Aotre & titouroù

Gwelet LICENSE en diaz; embannet war npm evel dsh-context-hub.

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

