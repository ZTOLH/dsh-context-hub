[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · **Italiano** · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Hub del Contesto

Un unico plugin che riunisce compattazione, memoria e insight in un bundle per DeepSeek Harness (DSH): installazione una sola volta, JavaScript ESM puro lato host senza build, dati su SQLite locale.

## Funzionalità principali

- Memoria: a turn/end il modello della sessione estrae memorie strutturate che superano 5 criteri di qualità prima di essere salvate in SQLite
- Richiamo: punteggio ibrido parole chiave + FTS5 trigram con espansione dei sinonimi, peso d'ambito e decadimento temporale, con facoltativa similarità vettoriale; iniettato nel successivo step come «solo riferimento»
- Compattazione: riutilizza la compattazione nativa di DSH; con compactor: hub avvolge summarize() e salva i riassunti come memorie cercabili
- Ripristino: ricerca nel log completo incluse le sezioni compattate, ripristino per intervallo seq, per riassunto o unfold reversibile per N step
- Insight e audit: token di contesto, livello d'acqua, composizione della memoria, cancellazione morbida, catena di audit, export JSON, grafo delle relazioni e indice dei messaggi
- Budget rigido: limite di 1200 token e 4000 ms per richiamo; pannello in 7 lingue con cambio istantaneo

## Avvio rapido

Installazione (npm, pacchetto slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oppure da Marketplace → Add Index → Context Hub; sono supportati anche directory locale o .tgz con dipendenze.
Ricaricare dopo le modifiche senza reinstallare: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comandi: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Requisiti

DeepSeek Harness con supporto bundle; Node.js/npm; per i vettori locali `cd embed && npm install --ignore-scripts`.

## Note

- `parameters` / `output.schema` in ctx.tools.register devono essere JSON Schema standard (array `required: [...]`).
- Documentazione completa e specifiche in cinese e inglese in docs/ e docs/i18n/.

## Licenza e crediti

Vedi LICENSE nel repository; pubblicato su npm come dsh-context-hub.

---

Per dettagli completi, screenshot e note tecniche, consultare [Documentazione completa in cinese](../../../README.md)

