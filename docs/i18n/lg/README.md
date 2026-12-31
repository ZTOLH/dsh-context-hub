[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin emu ereeta okukungaanya, okujjukira n'okumanya awamu mu kibinja kya DSH kimu: yassaamu omulundi gumu, ESM JavaScript entuufu ku wooteeri awatali kutandika kuzimba, n'ebiwandiiko ebikuumibwa mu SQLite eya bulijjo.

## Ebintu

- Okujjukira: ku nkomerero, enkola y'omulembe eggyamu eby'okujjukira ebitegekeddwa ebisukka mu mitindo 5 egy'omutindo nga tebinnawandiikibwa mu SQLite
- Jjukira: ekigambo ekikulu eky'enjawulo + FTS5 trigram okubala n'okweyongera okw'ekigera, obuzito bw'ebitundu n'okukendeera kw'ekiseera, okusinziira ku kye mwagala nga mukwataganyizibwa n'obwenkanankana bwa vector; kitwalibwa mu mutendera oguddako ng'eky'okujuliza kyokka
- Obulungi bw'okunoonya: context_hub_probe ageza top-k hit rate n'ebibuuzo ebyakolebwa; context_hub _explain ewa obuwumbi bw'ebitundu
- Obufuzi: olukiiko/pulojekiti/ebifo by'ensi yonna, okutereka TTL, okusengula obusobozi n'okuggyawo obukuubagano
- Compaction: reuses native DSH compaction; with compactor: hub it wraps summarize ((() and stores summaries as searchable memories
- Okuzza obuggya ekifo ekikubiddwa: anoonya mu biwandiiko by'olukuŋŋaana byonna nga mw'otwalidde n'ebifo ebikubiddwa, era azzaawo ebyawandiikibwa ebyasooka okusinziira ku kifo ekiddako, ebifundikira oba okubikkula okw'enjawulo
- Okutegeera n'okwetegereza: obuwangwa bw'embeera n'obubonero bwonna, okwawulwamu kw'ebitundu, ebyuma ebivaamu, akabonero k'amazzi, ebitundu ebikubiddwa, okusaanyaawo gye buvuddeko awo, enkola y'okujjukira, ennondekero y'obubaka, ekkubo ly'ebbeeyi, okuggyawo mu ngeri ey'obukkakkamu, olunyiriri lw'okukebera n'okufulumya JSON
- Embalirira enkalubo: okujjumbirwa omulundi gumu kukomekkerezebwa ku 1200 tokeni ne 4000 ms; ku kiseera eky'okumalako tewali kijjumbiddwa era okukajjumbirwa kwokka kwe kussibwako

## Okutandika Amangu

Teekawo (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oba ng'oyita mu Marketplace -> Add Index -> Context Hub; amadirekitori ag'omu kitundu n'ebiwandiiko bya.tgz nga birina ebyekuusa nabyo biwagirwa.
Ddamu okuyiiya oluvannyuma lw'okutereeza ensibuko nga teweeteekeddemu: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ebiragiro: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Ebisaanyizo

DeepSeek Harness n'obuyambi bw'omugatte; Node.js/npm okuteekawo; ebitundu eby'omu kitundu byetaaga `cd embed && npm install --ignore-scripts`.

## Ebimu ku byo

- `parameters` / `output.schema` mu ctx.tools.register erina okuba JSON Schema eya bulijjo (array `required: [...]`).
- Obuwandiike bwonna n'ebyetaago biri mu lulimi Olukyayina n'Olungereza wansi wa docs/ ne docs/ i18n/.

## License & Credits

Laba LICENSE mu buwandiike; eyafulumizibwa ku npm nga dsh-context-hub.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

