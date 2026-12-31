[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekstno središče

En vtičnik, ki združuje stiskanje, pomnilnik in vpoglede v en sam paket DSH: enkratna namestitev, čisti ESM JavaScript na gostitelju brez koraka gradnje in podatki, shranjeni v lokalnem SQLite.

## Značilnosti

- Pomnilnik: na vrsti/koncu trenutni model ekstrahira strukturirane pomnilnike, ki prestanejo 5 meril kakovosti, preden se zapišejo v SQLite
- Odpoklic: hibridna ključna beseda + trigramsko točkovanje FTS5 z razširitvijo sinonimov, ponderiranjem obsega in časovnim upadom, po izbiri v kombinaciji z vektorsko podobnostjo; vbrizga v naslednji korak samo kot referenca
- Kakovost pridobivanja: context_hub_probe testira najvišjo stopnjo zadetkov s samogeneriranimi poizvedbami; context_hub_explain daje razčlenitve rezultatov po elementih
- Upravljanje: seja/projekt/globalne ravni, arhiviranje TTL, izgon zmogljivosti in nadomeščanje konfliktov
- Zgoščevanje: ponovno uporabi izvirno zbijanje DSH; s kompaktorjem: središče ovije summarize() in shrani povzetke kot pomnilnike, ki jih je mogoče iskati
- Obnovitev zloženega obsega: preišče celoten dnevnik seje, vključno z zloženimi obsegi, in obnovi izvirno besedilo glede na obseg zaporedja, povzetek ali povratno razgrnitev
- Vpogledi in revizija: kontekstna površina in skupni žetoni, razčlenitev sestave, izhodna rezerva, vodni žig, prepognjeni obsegi, nedavno zbijanje, sestava pomnilnika, indeks sporočil, krivulja stroškov, mehko brisanje, revizijska veriga in izvoz JSON
- Trd proračun: posamezna injekcija odpoklica je omejena na 1200 žetonov in 4000 ms; ob časovni omejitvi se nič ne vbrizga in zabeleži se le časovna omejitev priklica

## Hitro začetek

Namestitev (npm, tanek paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ali preko Marketplace -> Add Index -> Context Hub; podprti so tudi lokalni imeniki in arhivi.tgz z odvisnostmi.
Znova naloži po urejanju vira brez ponovne namestitve: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ukazi: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Zahteve

Pas DeepSeek s podporo za snop; Node.js/npm za namestitev; lokalni vektorji zahtevajo `cd embed && npm install --ignore-scripts`.

## Opombe

- `parameters` / `output.schema` v ctx.tools.register mora biti standardna shema JSON (matrika `required: [...]`).
- Celotna dokumentacija in specifikacije so na voljo v poenostavljeni kitajščini in angleščini pod docs/ in docs/i18n/.

## Licenca in krediti

Oglejte si LICENCO v skladišču; objavljen na npm kot dsh-context-hub.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

