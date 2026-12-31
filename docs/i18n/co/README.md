[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Context Hub

Un plugin chì riunisce compattazione, memoria è insights in un unicu bundle DSH: installate una volta, JavaScript ESM puru nantu à l'ospite senza passu di creazione, è dati almacenati in SQLite locale.

## Carattiristichi

- Memoria: à u turnu / a fine, u mudellu attuale estrae memorie strutturate chì passanu 5 criteri di qualità prima di esse scritte in SQLite.
- Ricurdativi: keyword hibrida + FTS5 trigram scoring cù espansione di sinonimu, ponderazione di l'ambitu è decadenza di u tempu, cumminata opzionalmente cù similarità di vettore; injected in u prossimu passu cum'è riferimentu solu
- Qualità di ricuperazione: context_hub_probe teste u top-k hit rate cù dumande autogenerate; context_hub_explain dà spartiti di puntuazione per articulu
- Governanza: sessione / prughjettu / livelli globale, archiviazione TTL, eviction di capacità è cunflittu rimpiazzate
- Compattazione: riutilizza a compattazione DSH nativa; cù compactor: hub chì impacchetta summarize () è almacena riassunti cum'è ricordi ricercabili
- Restaurazione di a gamma plegata: cerca in u logu di sessione cumpletu, cumprese i intervalli piegati, è restaurà u testu originale per intervallu seq, riassuntu o unfold reversibile
- Insights è auditu: superficia di u cuntestu è tokens totali, scomposizione di cumpusizioni, riserva di output, filigrana, intervalli piegati, compattazione recente, cumpusizioni di memoria, indice di messagi, curva di costu, eliminazione dolce, catena di audit è esportazione JSON
- Budget duru: una sola iniezione di ricurdamentu hè capped à 1200 tokens è 4000 ms; nantu à u timeout nunda hè injected è solu recall-timeout hè registratu

## Avviu rapidu

Installa (npm, bundle slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O via Marketplace -> Add Index -> Context Hub; I repertorii lucali è l'archivi.tgz cù dipendenze sò ancu supportati.
Reload after editing source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Cumandamenti: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Riquisiti

Harness DeepSeek cù supportu di bundle; Node.js/npm per a stallazione; i vettori lucali necessitanu `cd embed && npm install --ignore-scripts`.

## Note

- `parameters` / `output.schema` in ctx.tools.register deve esse Schema JSON standard (array `required: [...]`).
- A documentazione cumpleta è e specificazioni sò dispunibuli in cinese simplificatu è in inglese sottu docs/ è docs/i18n/.

## Licenza e crediti

Vede LICENZA in u repository; publicatu in npm cum'è dsh-context-hub.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

