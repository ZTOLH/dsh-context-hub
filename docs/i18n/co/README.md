[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hub di Cuntestu

Un plugin chì porta a cumpattazione, memoria è insights tutti assieme in un singulu pacchettu DSH: installà una volta, pura ESM JavaScript nantu à l'host senza compilazione di passu, e dati archiviati in SQLite locale.

## Carattiristichi

- Memoria: à turn / fine, u mudellu attuale estrae memori strutturati chì passanu 5 criteri di qualità prima d'esse scrittu in SQLite
- Ricurdari: parola chiavi ibrida + puntuazione trigram FTS5 cu espansioni di sinonimi, ponderazioni di ambitu e decadenza di tempu, opziunalmenti cumminata cù similitùdini vectoriali; iniettata in u passu succissivu solu comu riferimentu
- Qualità di ripigghiamentu: context_hub_probe testa u tassu di successu top-k cù query auto-generati; context_Hub_Explain dà una suddivisioni per ogni puntuazione
- Governanza: sessione / prugettu / livelli globali, archiviazione TTL, evacuazione di capacità è supersede conflittu
- Compattazione: riutilizza a cumpattazione nativa DSH; cù u compactor: hub, avvolge summarize() e archivia i riassunti comu memorie cercabili
- Ripristinu di l'intervalli pigghiati: cerca u registru interu dâ sessioni, puru li intervalli pigghiuti, e ristabilisce lu testu origiinali cu seq range, summary o reversible unfold
- Insights è audit: superficia di cuntestu e token totali, scomposizione di composizione, riserva di output, filigrana, intervalli piegati, cumpattazione ricenti, composizione di memoria, indici di messaghji, curva di costu, cancellazione soft, catena di auditu è esportazione JSON
- budget hard: una singula iniezzioni di richiamamentu hè limitata à 1200 tokens e 4000 ms; in timeout nudda è iniettata e solu u recall-timeout hè registratu

## Avviu rapidu

Installa (npm, pacchettu slanciatu): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O via Marketplace -> Aggiungi Index -> Context Hub; sò supportati ancu i directory locali è l'archivi.tgz cù dipendenze.
Ricarica dopu a modifica di u sorgenti senza reinstallà: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
I so cumpunenti sò Zn, Zn2O4, Zr, Zb.

## Riquisiti

DeepSeek Harness cù supportu di pacchettu; Node.js / npm per l'installazione; i vettori locali richiedenu `cd embed && npm install --ignore-scripts`.

## Note

- `parameters` / `output.schema` in ctx.tools.register deve esse standard JSON Schema (array `required: [...]`).
- A documentazioni è li specifichi sò dispunibili in cinisi simplificatu e ingrisi sutta docs/ e docs / i18n /.

## Licenza e crediti

Vedi LICENZA ntô ripositoriu; pubblicatu supra npm comu dsh-context-hub.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

