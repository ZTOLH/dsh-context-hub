[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Umxholo weHubhu

I-plugin enye ezisa ukudibanisa, inkumbulo kunye nokuqonda ndawonye kwibhanti enye ye-DSH: faka kanye, i-ESM JavaScript ecocekileyo kumamkeli ngaphandle kwesinyathelo sokwakha, kunye nedatha egcinwe kwi-SQLite yendawo.

## Iimpawu

- Imemori: ekujikeni/ekupheleni, imodeli yangoku ikhupha iinkumbulo ezilungelelanisiweyo ezidlula kwiikhrayitheriya zomgangatho ezi-5 ngaphambi kokuba zibhalwe kwi-SQLite
- Khumbula: igama elingundoqo elixubileyo + FTS5 trigram scoring kunye nokwandiswa okuhambelanayo, ukulinganisa umda kunye nokubola kwexesha, ngokuzithandela kudityaniswe nokufana kwe-vector; injected in the next step as reference only
- Umgangatho wokufumana: uvavanyo lwe-context_hub_probe top-k hit rate kunye nemibuzo eyenziwe ngokwayo; i-context _hub_explain inika ukwahlula amanqaku ngento nganye
- Ulawulo: iseshoni/iprojekthi/amanqanaba ehlabathi, ukugcinwa kwe-TTL, ukukhutshwa komthamo kunye nokutshintshwa kwengxabano
- Ukudibanisa: kusetyenziswa kwakhona ukudibanisa kwe-DSH; nge-compactor: ihabhu iyasonga isishwankathelo kwaye igcina izishwankathiso njengeenkumbulo ezinokukhangelwa
- Ukubuyiselwa komgama osongiweyo: kukhangela ugcino lweseshoni epheleleyo kubandakanya imida esongiweyo, kwaye ibuyisela isicatshulwa santlandlolo ngokoluhlu lwe-seq, isishwankathelo okanye ukutyhilwa okuguqukayo
- Iinkcukacha kunye nohlolo: umxholo womhlaba kunye neethokheni zizonke, ukwahlula-hlula kokwakhiwa, ugcino lwempumelelo, uphawu lwamanzi, uluhlu olugobileyo, uxinzelelo lwamva nje, ukwakheka kwememori, isalathiso somyalezo, ijika leendleko, ukucima ngokulula, ikhonkco lokuhlola kunye nokuthumela ngaphandle kweJSON
- Uhlahlo-lwabiwo mali oluqinileyo: i-injection enye yokukhumbula inqunyanyiswe kwi-1200 yeethokheni kunye ne-4000 ms; ngexesha lokuphelelwa lixesha akukho nto ifakiweyo kwaye kuphela ukukhunjulwa kwexesha lokuphela kwexesha

## Qalisa Ngokukhawuleza

Faka (npm, i-slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Okanye ngeMarketplace -> Yongeza i-Index -> Umxholo weHhabhu; izikhokelo zasekuhlaleni kunye ne.tgz archives ezinokuxhomekeka nazo ziyaxhaswa.
Ukulayisha kwakhona emva kokuhlela umthombo ngaphandle kokufaka kwakhona: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Imiyalelo: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Iimfuno

I-DeepSeek Harness kunye nenkxaso yeebhanti; i-Node.js/npm yokufakelwa; ii-vectors zendawo zifuna i-`cd embed && npm install --ignore-scripts`.

## Amanqaku

- I-`parameters` / `output.schema` kwi-ctx.tools.register kufuneka ibe yiJSON Schema esemgangathweni (i-array `required: [...]`).
- Amaxwebhu neenkcukacha ezipheleleyo ziyafumaneka ngesiTshayina esenziwe lula nangesiNgesi phantsi komxholo othi docs/ no-docs/ i18n/.

## Iilayisensi & iikhredithi

Jonga i-LICENSE kwindawo yokugcina; epapashwe kwi-npm njenge-dsh-context-hub.

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)

