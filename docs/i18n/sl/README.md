[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

En vtičnik, ki združuje kompakcijo, pomnilnik in vpoglede v en sam DSH paket: namestite enkrat, čisto ESM JavaScript na gostitelju brez gradnje koraka in podatkov shranjenih v lokalnem SQLitu.

## Značilnosti

- Spomin: ob obratu/koncu trenutni model izvleče strukturirane spomine, ki izpolnjujejo 5 kakovostnih meril pred pisanjem v SQLite
- Spomin: hibridna ključna beseda + ocenjevanje z trigramom FTS5 s sinonimno širitvijo, uteženjem obsega in časovnim razpadom, po možnosti v kombinaciji z vektorsko podobnostjo; vključena v naslednji korak le kot referenca
- Kakovost iskanja: context_hub_probe testira top-k stopnjo zadetkov s samodejno ustvarjenimi poizvedbami; context_hub _ explain daje razčlenitev rezultatov na posamezno postavko
- Upravljanje: zasedanja/projekti/globalni nivoji, arhiviranje TTL, izselitev zmogljivosti in nadomestitev konfliktov
- Kompakcija: ponovno uporablja izvorno kompakcijo DSH; s kompaktorjem: središče, ki ga zavije, povzamemo in shranjuje povzetke kot iskalne spomine
- Obnova s prepognjenim obsegom: išče celoten dnevnik seje, vključno z prepognjenimi območji, in obnovi izvirno besedilo po razponu sekvenc, povzetku ali reverzibilnem odvijanju
- Vpogled in revizija: kontekstni površinski in skupni žetoni, razčlenitev po sestavi, izhodna rezerva, vodni znak, zloženi obsegovi, nedavna stiskanje, sestava pomnilnika, indeks sporočil, krivulja stroškov, mehko brisanje, veriga revizije in izvoz JSON
- Trd proračun: enotna injekcija opoziva je omejena na 1200 žetonov in 4000 ms; ob časovni razdalji se nič ne vbrizga in le recall-timeout se evidentira

## Hitro začetek

Namestitev (npm, tanek snop): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ali prek Marketplace -> Add Index -> Context Hub; podpirajo se tudi lokalni direktoriji in arhivi.tgz z odvisnostmi.
Ponovna naložba po urejanju vira brez ponovne namestitve: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Zapovedi: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Zahteve

DeepSeek Harness s podporo paketom; Node.js/npm za namestitev; lokalni vektorji zahtevajo `cd embed && npm install --ignore-scripts`.

## Opombe

- `parameters` / `output.schema` v ctx.tools.register mora biti standardna shema JSON (razpon `required: [...]`).
- Celotna dokumentacija in specifikacije so na voljo v poenostavljeni kitajski in angleški jezik pod naslovom docs/ in docs/ i18n/.

## Licenca in krediti

Glej LICENCE v repozitoriju; objavljeno na npm kot dsh-context-hub.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

