[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ I-Context Hub

Iplugin enye ehlanganisa ukuxinana, imemori kunye nokuqonda kunye kwi-DSH eyodwa: faka kanye, iJavaScript ye-ESM epheleleyo kumamkeli ngaphandle kwenyathelo lokwakha, kunye nedatha egcinwe kwi-SQLite yendawo.

## Iimpawu

- Imemori: kwi-turn/end, imodeli yangoku ikhupha iinkumbulo ezakhiwe ezidlula kwimigangatho emi-5 esemgangathweni ngaphambi kokuba zibhalwe kwi-SQLite
- Khumbula: igama elingundoqo elidibeneyo + FTS5 trigram scoring kunye synonym ukwanda, ubukhulu ubunzima kunye ixesha ukubola, ngokuzithandela kudityaniswe ne vector ukufana; injected kwi inyathelo elilandelayo njengenqaku kuphela
- Umgangatho wokufumana: context_hub_probe uvavanyo top-k hit rate kunye imibuzo self-izakhiwe; context_hub _ explain inika izaphulelo amaphuzu nganye into
- Ulawulo: iseshoni/iprojekthi/amanqanaba ehlabathi, ukugcinwa kwe-TLT, ukucinywa kwamandla kunye nokutshatyalaliswa kweengxabano
- Ukudibanisa: isebenzisa kwakhona ukudibanisa kwe-DSH; nge-compactor: hub iyazigubungela i-summary() kwaye igcina izifinyezo njengeemememori ezinokukhangela
- Ukubuyiselwa kwebanga elidibeneyo: ikhangela ilog yeseshoni epheleleyo kuquka amabanga alidibeneyo, kwaye ibuyisela umbhalo wokuqala ngokulandelana komgama, isishwankathelo okanye ukuvula okuguqukayo
- Ukuqonda kunye nokuhlolwa: umxholo womhlaba kunye neethokheni zizonke, ukuhluleka kokubunjwa, ukugcinwa kwemveliso, uphawu lwamanzi, amabanga agudiweyo, ukuxinana kutshanje, ukubunjwa kwememori, isalathiso somyalezo, ikona leendleko, ukususwa okucacileyo, uthotho lokuhlola kunye nokuthumela i-JSON
- Uhlahlo-lwabiwo mali olungqongqo: ukungeniswa kokukhumbula okukodwa kunqunyanyiswe kuma-1200 tokens kunye nama-4000 ms; ngexesha lokuphuma kwexesha akukho nto injected kwaye kuphela recall timeout ilogged

## Qalisa Ngokukhawuleza

Ukufakelwa (npm, isiciko esincanyana): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Okanye nge Marketplace -> Yongeza Index -> Context Hub; Iinkcukacha zasekuhlaleni kunye.tgz amagosa ezinxulumene nazo zixhaswa.
Ukulayisha kwakhona emva kokulungiswa Umthombo ngaphandle kokufaka kwakhona: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Imiyalelo: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Iimfuno

Ukujonga okujulile kunye nenkxaso yebhondi; Node.js / npm yokufakelwa; Iivektha zasekuhlaleni zifuna i-`cd embed && npm install --ignore-scripts`.

## Amanqaku

- I-`parameters` / `output.schema` kwi-ctx.tools.register kufuneka ibe yiJSON Schema esemgangathweni (umqolo we-`required: [...]`).
- Amaxwebhu apheleleyo kunye neenkcukacha ziyafumaneka ngesiTshayina eselula nesiNgesi phantsi kweedokhumenti/ kunye nedokhumenti /i18n/.

## Iilayisensi & iikhredithi

Bona i-LICENCE kwiziko; ipapashwe kwi npm njenge dsh-context-hub.

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)

