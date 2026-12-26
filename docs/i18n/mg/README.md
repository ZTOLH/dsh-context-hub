[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin iray izay mampivondrona ny famintinana, ny fitadidiana ary ny fomba fijery ao anaty fonosana DSH tokana: mametraka indray mandeha, JavaScript ESM madio amin'ny mpampiantrano tsy misy dingana fananganana, ary angon-drakitra voatahiry ao amin'ny SQLite eo an-toerana.

## Endri-javatra

- Fahatsiarovana: amin'ny fihodinana / farany, ny maodely ankehitriny dia mamoaka fahatsiarovana voalamina izay mandalo fepetra kalitao 5 alohan'ny hanoratana azy ireo ho SQLite
- Tsarovy: teny fanalahidy hybrid + FTS5 trigram scoring miaraka amin'ny fanitarana synonym, ny lanjan'ny sehatra sy ny fotoana decay, azo atao ny mampifangaro azy io amin'ny fitoviana vector; tsindrona ho an'ny dingana manaraka ho toy ny boky fotsiny
- Kalitaon'ny fitadiavana: context_hub_probe dia manandrana ny tahan'ny hits ambony amin'ny fangatahana namboarina ho azy; contex_hub_explain manome fihenan-danja isaky ny singa
- Fitantanana: fivoriana/tetikasa/filaharana manerantany, fitehirizana TTL, fanesorana ny fahafaha-manao sy fanoloana ny fifandirana
- Compaction: mampiasa indray ny fametahana DSH natiora; miaraka amin'ny compactor: hub dia manisy somary izy io() ary mitahiry famintinana ho fahatsiarovana azo tadiavina
- Famerenana amin'ny laoniny ny sehatra: mikaroka ny rakitsoratry ny fotoam-pivoriana feno, anisan'izany ny faritra voafangaro, ary mamerina ny lahatsoratra tany am-boalohany araka ny halavan'ny sehatra, famintinana na famongorana azo averina
- Fampahalalana sy fanaraha-maso: faritra manodidina ny toe-javatra sy ny famantarana tanteraka, fanaparitahana ny firafitra, tahiry famoahana, marika rano, sehatra voalahatra, fitotoana vao haingana, firafitry ny fahatsiarovana, index hafatra, fiolahana fandaniana, famafana malefaka, rojom-pitsikilovana ary fanondranana JSON
- Fampiasana ara-bola mafy: ny fampidirana fampahatsiahivana tokana dia voafetra amin'ny 1200 tokens sy 4000 ms; tsy misy na inona na inona ampidirina mandritra ny fotoana fohy ary ny fampahatsisàna fotsiny no voarakitra

## Manomboka haingana

Fampidirana (npm, fonosana manify): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Na amin'ny alalan'ny Marketplace -> Add Index -> Context Hub; tohanana ihany koa ny lahatahiry eo an-toerana sy ny tahiry.tgz misy fiankinan-doha.
Famoahana indray aorian'ny fanovana loharanom-baovao tsy misy fametrahana indray: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Fandoavana ny baiko: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`.

## Fepetra takiana

DeepSeek Harness miaraka amin'ny fanohanana ny fonosana; Node.js/npm ho an'ny fametrahana; vector eo an-toerana dia mitaky `cd embed && npm install --ignore-scripts`.

## Fanamarihana

- `parameters` / `output.schema` ao amin'ny ctx.tools.register dia tsy maintsy JSON Standard Schema (filaharana `required: [...]`).
- Misy ny antontan-taratasy sy ny fepetra takiana feno amin'ny teny Shinoa tsotra sy anglisy ao amin'ny docs/ sy docs/i18n/.

## Fahazoan-dàlana sy trosa

Jereo ny LISENSE ao amin'ny tahiry; navoaka tao amin'ny npm ho dsh-context-hub.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

