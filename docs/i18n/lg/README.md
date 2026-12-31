[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Ekifo ky’embeera

Ekirala ekimu ekileeta okukkakkana, okujjukira n'okumanya awamu mu kibinja kimu ekya DSH: kyateekebwa omulundi gumu, ESM JavaScript entuufu ku wooteeri nga tewali kitambi kya kuzimba, era n'obubaka obuteekeddwa mu SQLite ey'omu kitundu.

## Ebintu

- Okujjukira: ku nkomerero, enkola y'omulembe eggyayo eby'okujjukira ebitegekeddwa ebisukka mu miwendo 5 nga tebinnassibwa mu SQLite
- Jjukira: ekigambo ekikulu eky'enjawulo + FTS5 trigram okusala n'okweyongera okw'ekigera, obuzito bw'ebitundu n'okukendeera mu kiseera, nga kisoboka okugatta n'obwenkanankana bwa vector; kiyingisibwa mu mutendera oguddako ng'eky'okukozesa kyokka
- Obulungi bw'okufuna: context_hub_probe ageza top-k hit rate n'ebibuuzo ebyakolebwa; context_hub _explain ewa ebitundu by'ebikopo ku buli kintu
- Obufuzi: essaawa/omulimu/ebitundu by'ensi yonna, okutereka TTL, okuggya ebikozesebwa n'okuggyawo obutakkaanya
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize (() and stores summaries as searchable memories
- Okuzzaawo ekifo ekikubiddwa: anoonya mu biwandiiko byonna eby'olunaku nga mwotwalidde n'ebifo ebikubiddwa, era azzaawo ebyawandiikibwa ebyasooka okusinziira ku kifo eky'omuddiriŋŋanwa, ebifundikira oba okubikkula okw'okuddamu
- Okutegeera n'okwetegereza: obuwangwa bw'embeera n'obutundu obwa nnamba, okuyiiya mu ngeri ey'enjawulo, ebiteekebwawo, akabonero k'amazzi, ebifo eby'omugaso, okusaanyaawo okw'ebiseera ebiyise, enkola y'okujjukira, ennondeko y'obubaka, ekkubo ly'ebbeeyi, okusangula obutereevu, olunyiriri lw'okwetegeereza n'okutambuza JSON
- Embalirira enkalubo: okujjamu okumu okw'okujjukira kukomekkerezebwa ku 1200 tokeni ne 4000 ms; ku kiseera eky'okumalako tewali kijjako era okujjamu kwokka okw'okumalirawo ddala kwe kuwandiikibwa

## Okutandika Amangu

Yiga (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oba okuyita mu Marketplace -> Add Index -> Context Hub; amadirekitori aga bulijjo n'ebiwandiiko bya.tgz ebirina obwesige nabyo biwagirwa.
Ddamu okuyiiya oluvannyuma lw'okukyusa ensibuko nga teweeteekeddemu: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ebiragiro: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Ebisaanyizo

DeepSeek Harness ng'eyamba ku bubonero; Node.js/npm okuteekawo; ebitundu eby'omu kitundu byetaaga `cd embed && npm install --ignore-scripts`.

## Ebimu ku byo

- `parameters` / `output.schema` mu ctx.tools.register erina okuba nga y'empisa ya JSON (array `required: [...]`).
- Obuwandiike bwonna n'ebiragiro bibeerawo mu Lungereza ne mu Luyonaani olwangu wansi wa docs/ ne docs/ i18n/.

## License & Credits

Laba LICENSE mu kifo eky'okuterekamu; kyafulumiziddwa ku npm nga dsh-context-hub.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

