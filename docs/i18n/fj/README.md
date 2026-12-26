[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

E dua na plugin e dau vakasoqoni vata kina na compression, nanuma kei na rai ena dua ga na DSH: vakaduria vakadua, ESM JavaScript savasava ena host ka sega ni tara na ikalawa, kei na itukutuku maroroi ena SQLite vakavanua.

## iTuvatuva

- iVakananumi: ena gauna ni veisau/icavacava, na ivakaraitaki e vakayagataki tiko oqo e dau kauta mai na ivakananumi e tuvai tu me ra rawata kina e 5 na ivakatagedegede ni vinaka ni bera ni volai ki na SQLite
- Vakamacalataka: na vosa bibi ni hybrid + FTS5 trigram scoring kei na vakalevutaki ni matanivola, na kena bibi na iwiliwili ni vanua kei na gauna ni sa yali, e rawa ni vakatikori vata kei na vector similarity; vakakina ena ikalawa tarava me vaka na ivakadinadina ga
- Na kena vinaka: na context_hub_probe e vakatovolei kina na iwiliwili ni kena isau mai cake ena kena vakayagataki na vakatataro e caka vakataki koya; na context_Hub_explain e solia na veisemati ni isausau ena dua na tikina
- Na veiliutaki: na veitaratara/ivakarau/iwiliwili ni veika e yaco, maroroi ni TTL, vakawabokotaki ni iyaya kei na kena vakatikori na veileti
- Compaction: e vakayagataka tale na DSH compaction; ena compactor: hub e vauca kina na ivolanikalou ni itukutuku (summary) kei na maroroi ni kena ivakamacala me vaka na vakanananu
- Vakalesui ni vanua: e dau vakasaqara na ivolatukutuku taucoko ni gauna, wili kina na vanua e vakatikori, qai vakalesui na itukutuku taumada ena kena veisemati, itikina se vakalesui
- Na kena kilai kei na vakadidike: na vanua ni veitaratara kei na iwiliwili taucoko ni tokeni, wasea na iwiliwai, maroroi ni ivoli, wai, iwiliwili ni kena vakavoutaki, sa oti ga e dua na gauna, iwiliwai ni itukutuku, isau ni itukutuku, curve ni isau, bokoci rawarawa, katakata ni vakadidike kei na JSON mai
- Na ilavo dredre: e dua na icurucuru ni dau nanumi e yalani ena 1200 na tokeni kei na 4000 na ms; ena gauna ni kena biubiu, e sega ni vakakina e dua na ka, ia na gauna ni kena kau mai e volai ga

## Tekivu totolo

Vakayagataki (npm, na ivoli ni sipi): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Se ena Marketplace -> Vakacuruma na Index -> Context Hub; e tokoni tale ga na ivolatukutuku ni vanua kei na.tgz archives kei na veitokani.
Vakacuruma tale na iyaya ni vakadikeva ni oti na kena lavetaki: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Na ivakaro: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZTH3Z.

## Na ka e gadrevi

DeepSeek Harness kei na veitokoni ni ivoli; Node.js/npm me vakatikori; vectors ena vanua e gadrevi kina na `cd embed && npm install --ignore-scripts`.

## iVakamacala

- Na `parameters` / `output.schema` ena ctx.tools.register e dodonu me kena ivakarau na JSON Schema (array ni `required: [...]`).
- E vakarautaki na ivolatukutuku taucoko kei na ivakamacala ena vosa vaka-Valagi kei na vosa vaka-Sina rawarawa ena ruku ni tabana e dua na itukutuku/ kei na dua tale na itukutuku/i18n/.

## Laivani & iTaukei

Raica na LICENSE ena vanua ni maroroi itukutuku; e tabaki ena npm me dsh-context-hub.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

