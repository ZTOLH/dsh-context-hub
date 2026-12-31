[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Plugin iray izay mampivondrona ny famatrarana, fahatsiarovana ary fomba fijery ao anaty fonosana DSH tokana: mametraka indray mandeha, ESM JavaScript madio amin'ny mpampiantrano tsy misy dingana fananganana, ary angona voatahiry ao amin'ny SQLite eo an-toerana.

## Endri-javatra

- Memory: amin'ny fihodinana / farany, ny maodely amin'izao fotoana izao dia mamoaka fahatsiarovana voarafitra izay mandalo fepetra kalitao 5 alohan'ny hanoratana azy ao SQLite
- Fampahatsiahivana: teny fanalahidy hybrid + FTS5 trigram scoring miaraka amin'ny fanitarana mitovy hevitra, ny lanjan'ny sehatra ary ny fahasimban'ny fotoana, azo ampifandraisina amin'ny fitoviana vector; ampidirina ao amin'ny dingana manaraka ho an'ny referansa ihany
- Ny kalitaon'ny fitadiavana: ny context_hub_probe dia manandrana ny tahan'ny fahombiazan'ny top-k miaraka amin'ireo fangatahana novokarin'izy ireo manokana; ny context_ hub_explain dia manome ny fizarazarana isa isaky ny singa
- Fitantanana: fivoriana / tetikasa / ambaratonga manerantany, arisivan'ny TTL, fandroahana ny fahaiza-manao ary fanoloana fifandonana
- Compaction: mampiasa indray ny compaction DSH natoraly; miaraka amin'ny compactor: hub dia mamintina izy ary mitahiry famintinana ho fahatsiarovana azo karohina
- Famerenana amin'ny laoniny ny elanelan'ny fotoana: mikaroka ao anatin'ny lahatahiry manontolo, anisan'izany ireo elanelana voavalona, ary mamerina indray ny lahatsoratra tany am-boalohany araka ny elanelanà seq, famintinana na fanitarana azo averina
- Fampahalalana sy fanaraha-maso: faritra misy ny tontolon'ny toe-javatra sy ny mari-pamantarana manontolo, ny famolavolana ny firafitra, ny tahiry output, ny marika rano, ny elanelam-potoana mivalona, ny fametahana vao haingana, ny firafitry ny fahatsiarovana, ny endriky ny hafatra, ny fihenan'ny vidiny, ny famafana malefaka, ny rojo fanamarinana ary ny fanondranana JSON
- Hard budget: ny famerenana indray mandeha amin'ny laoniny dia voafetra ho 1200 tokens sy 4000 ms; rehefa tapitra ny fotoana tsy misy na inona na inona no nampidirina ary ny famerenam-potoana ihany no voarakitra

## Manomboka haingana

Ampidiro (npm, fonosana manify): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Na amin'ny alalan'ny Marketplace -> Add Index -> Context Hub; tohanana ihany koa ny lahatahiry eo an-toerana sy ny arisiva.tgz miaraka amin'ireo fiankinan-doha.
Ampidiro indray rehefa avy nanova ny loharano tsy nametraka indray: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Didy: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Fepetra takiana

DeepSeek Harness miaraka amin'ny fanohanana ny fonosana; Node.js / npm ho an'ny fametrahana; Ny vector eo an-toerana dia mitaky `cd embed && npm install --ignore-scripts`.

## Fanamarihana

- Ny `parameters` / `output.schema` ao amin'ny ctx.tools.register dia tsy maintsy ho JSON Schema mahazatra (array `required: [...]`).
- Hita ao amin' ny docs/ sy docs/ i18n/ ny antontan-taratasy feno sy ny fepetra arahana amin' ny teny sinoa tsotra sy anglisy.

## Fahazoan-dàlana sy trosa

Jereo ny LICENSE ao amin'ny tahiry; navoaka tao amin'ny npm ho dsh-context-hub.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

