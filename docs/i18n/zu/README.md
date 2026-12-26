[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ I-Context Hub

I-plugin eyodwa ehlanganisa ukucindezelwa, imemori nokuqonda ndawonye ku-DSH eyodwa: faka kanye, i-ESM JavaScript ehlanzekile kumgcini ngaphandle kwesinyathelo sokwakha, nedatha egcinwe ku-SQLite yendawo.

## Izici

- Imemori: Ekupheleni/ekupheleni, imodeli yamanje ikhipha imemori ehlelekile edlula izilinganiso ezinhlanu zekhwalithi ngaphambi kokubhala ku-SQLite
- Khumbula: igama elingukhiye elihlanganisiwe + FTS5 trigram score kanye ne-synonym expansion, ububanzi weighting futhi isikhathi ukuwohloka, ngokuzithandela kuhlangene vector ukufana; injected esinyathelweni esilandelayo njengoba reference kuphela
- Ikhwalithi yokuthola: context_hub_probe izivivinyo top-k hit rate imibuzo eyenziwe ngokwakho; context_hub _ explain inikeza amaphuzu item ngamunye
- Ukuphathwa: iseshini/iphrojekthi/izinga lomhlaba, ukufakwa kwe-TLT, ukuqedwa kwamandla kanye nokuqothulwa kwezinxushunxushu
- Ukuhlanganiswa: kusebenzisa kabusha ukuhlanganiswa kwe-DSH okuyisisekelo; nge-compactor: hub ihlanganisa isifinyezo() futhi igcina izifinyezo njengezikhumbuzo ezifunekayo
- Ukubuyiselwa kwebanga eligoqiwe: kusesha ilogi yeseshini ephelele kufaka phakathi amabanga agqokwayo, futhi kubuyisela umbhalo wokuqala nge-seq range, isifinyezo noma ukuvula okuguqukayo
- Ukuqonda nokuhlolwa: indawo yomongo nokukhishwa kwezimpawu eziphelele, ukuhlukaniswa kokwakheka, ukugcinwa kwemikhiqizo, uphawu lwamanzi, amabanga ahlanganisiwe, ukucindezelwa kwakamuva, ukwakheka kwememori, inkomba yomyalezo, ijika lezindleko, ukususwa okufudumele, uchungechunge lokuhlola kanye nokuthekelisa i-JSON
- Imali engenayo: ukufakwa okukodwa kokukhumbula kunqunyelwe kuma-token ayi-1200 nama-4000 ms; ngesikhathi sokuphumula akukho okufakiwe futhi kubhalwa kuphela isikhathi sokukhumbula

## Qala Ngokushesha

Ukufakwa (npm, iqoqo elincane): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Noma nge-Marketplace -> Faka i-Index -> I-Context Hub; izinkomba zendawo kanye nemibhalo ye-.tgz enezinsiza nazo ziyasekelwa.
Ukulayisha kabusha ngemuva kokuhlela umthombo ngaphandle kokufaka kabusha: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Amagama: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Izidingo

I-DeepSeek Harness ngokusekelwa kwebhokisi; Node.js/npm yokufaka; ama-vector endawo adinga i-`cd embed && npm install --ignore-scripts`.

## Amanothi

- `parameters` / `output.schema` ku ctx.tools.register kumele kube JSON Schema standard (array `required: [...]`).
- Idokhumenti ephelele kanye nezincazelo zikhona ngesiShayina esenziwe lula nangesiNgisi ngaphansi kwe-docs/ ne-docs /i18n/.

## Amalayisense Nezikweletu

Bheka i-LICENCE ku-repository; eshicilelwe ku-npm njenge-dsh-context-hub.

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

