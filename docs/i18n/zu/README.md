[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Ihabhu Lokuqukethwe

I-plugin eyodwa ehlanganisa ukuhlanganiswa, inkumbulo kanye nokuqonda ndawonye kwiphakethe elilodwa le-DSH: faka kanye, i-JavaScript ye-ESM emsulwa kumgcini ngaphandle kwesinyathelo sokwakha, nedatha egcinwe ku-SQLite yendawo.

## Izici

- Memory: at turn / ekupheleni, imodeli wamanje kukhishwa izinkumbulo ihlelwe ukuthi kudlule 5 izinga criteria ngaphambi kokuba ibhalwe ku SQLite
- Ukukhumbula: igama eliyisihluthulelo elihlanganisiwe + FTS5 trigram scoring nge-synonym expansion, i-scope weighting kanye ne-time decay, ngokuzithandela kuhlangene nokufana kwe-vector; kufakwe esinyathelweni esilandelayo njengereferensi kuphela
- Ikhwalithi yokubuyisa: ukuhlolwa kwe-context_hub_probe izinga eliphezulu lokufinyelela nge-top-k nemibuzo ekhiqizwa ngokwakho; i-contex_hub_explain inikeza ukuhlukaniswa kwesilinganiso sento ngayinye
- Ukuphatha: iseshini/iphrojekthi/izinga lomhlaba wonke, ukugcinwa kwe-TTL, ukukhishwa kwamandla kanye nokususwa kokungqubuzana
- Compaction: reuses lwendabuko DSH compaction; nge compactor: hub it wraps ukufingqa (() futhi igcina izifinyezo njengoba izinkumbulo searchable
- Ukubuyiselwa kwebanga eligoqiwe: kusesha i-log yeseshini ephelele kufaka phakathi amabanga agoqiwe, futhi kubuyisela umbhalo wokuqala nge-seq range, isifinyezo noma ukuvuleka okuguqukayo
- Ukuqonda nokuhlola: indawo yokuqukethwe namathokheni aphelele, ukuhlukaniswa kokwakheka, inqolobane yokuphuma, i-watermark, amabanga ahlanganisiwe, ukucindezelwa kwakamuva, ukwakheka kwenkumbulo, inkomba yomyalezo, ijika lezindleko, ukususa okuthambile, uchungechunge lokuhlola nokukhishwa kweJSON
- Ibhajethi eqinile: ukufakwa kokukhumbula okukodwa kunqunyelwe kuma-tokens ayi-1200 nama-ms angama-4000; ngesikhathi sokuphelelwa yisikhathi akukho lutho olufakwayo futhi kuphela ukukhumbula isikhathi sokuphelelwa isikhathi kuyabhaliswa

## Qala Ngokushesha

Faka (npm, iqoqo elincane): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Noma nge-Marketplace -> Engeza Inkomba -> I-Context Hub; izinkomba zasendaweni kanye nezinqolobane ze-.tgz ezinokuxhomekeka nazo ziyasekelwa.
Layisha kabusha ngemuva kokuhlela umthombo ngaphandle kokufaka kabusha: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Imiyalo: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Izidingo

I-DeepSeek Harness enokusekelwa kwe-bundle; i-Node.js/npm yokufakwa; ama-vector endawo adinga i-`cd embed && npm install --ignore-scripts`.

## Amanothi

- I-`parameters` / `output.schema` ku ctx.tools.register kufanele ibe yi-JSON Schema ejwayelekile (i-array `required: [...]`).
- Imibhalo nemininingwane ephelele iyatholakala ngesiShayina Esenziwe Lula nangesiNgisi ngaphansi kwe-docs/ ne-docs / i18n/.

## Amalayisense Nezikweletu

Bheka i-LICENSE esikhungweni; eshicilelwe ku-npm njenge-dsh-context-hub.

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

