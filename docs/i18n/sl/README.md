[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekstni center

En dodatek, ki skupaj zavzema kompaktnost, spomine in analize v enem paketu DSH: namesti enkrat, čist ESM JavaScript na gostilcu brez koraka za izgradnjo, podatki shranjeni v lokalnem SQLite.

## Značilnosti

- Spomin: pri prehodu ali koncu, trenutni model izvaja strukturirane spomine, ki prehajajo 5 kriterijev kakovosti, pred tem, da jih shranijo v SQLite
- Površina: hibridna kombinacija ključnih besed in FTS5 trigramov s širjenjem sinonimov, težo območja in časovno zmanjševanje, lahko povezana s vektorjem podobnosti; vstavljena kot referenca le za naslednji korak
- Kakovost izvoda: testi kontekstnega centra (context_hub_probe) preverjajo stopnjo uspeha pri pridobivanju podatkov s samopreverjajočimi vprašanji; context_hub_explain ponuja razporeditev ocen za vsako predmetno vrednost
- Upravljanje: razreda sesije/projekta/globalnih, TTL arhiviranje, izguba kapacitete in konfliktni nadzor prevzame
- Zavrtanje: uporablja nativno DSH zavrtanje; s kompaktorjem: centra vsebuje funkcijo summarize() in shranjuje skupine kot iskalne spomine
- Ponovna izvedba zaklenjenih razponov: preiskava celotnega dnevnika sesije vključno z zaklenjenimi razponi in ponavadi izvajanje originalnega besedila po vrstniških razponih, skupinah ali obrnljivem razporejanju
- Analize in preverjanje: površina konteksta in skupno število tokenov, razporeditev sestavine, rezervacija izhodnih podatkov, vodnik, zaklenjeni razponi, zadnja kompakcija, sestava spomina, indeks sporočil, krivulja stroškov, mišljenje, preverjalna nizka in izvoz v JSON
- Tvrdo ogranicenje: ena vstavljena vsebina je omejena na 1200 tokenov in 4000 ms; pri prekoračenju časa ni vstavljene vsebine in se zabeleži samo prekoračenje časa

## Hitro začetek

Instalacija (npm, majhen paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ali preko Marketplace -> Dodaj indeks -> Kontekstni centar; lokalne mapne in.tgz arhivne datoteke z odvisnostmi so tudi podprte.
Ponovno nalaganje po urejanju izvornih podatkov brez ponovne instalacije: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ukazi: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Zahteve

Profil za razširjeni vnos z podporo paketov; Node.js/npm za namestitev; lokalni vektorji zahtevajo `cd embed && npm install --ignore-scripts`

## Opombe

- `parameters` / `output.schema` v ctx.tools.register morajo biti standardni JSON shema (niz `required: [...]`)
- Popolna dokumentacija in specifikacije so na voljo v pojedinoj enostavni kineski in angleški jeziku pod docs/ in docs/i18n/.

## Licenca in krediti

Počasi LICENSE v repozitoriju; objavljena na npm kot dsh-context-hub.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

