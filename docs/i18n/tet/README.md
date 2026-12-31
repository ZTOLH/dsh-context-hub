[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontestu

Uma ne'ebé iha uma ida, ho fatin no kondisaun hanesan, maibé la iha sistema eletrisidade ka bee-moos; ema barak mak hela de’it iha uma laran.

## Karakterístika

- Memória: iha turn/end, modelu atual extrai memória estruturadu ne'ebé pasa kritéria 5 antes atu hakerek ba SQLite
- Recall: palavra-chave híbrida + pontuasaun trigrama FTS5 ho expansão sinónimu, pesoamentu eskala no decaiente tempu, kombinadu opsionál ho semelhanças vetor; injetada iha etapa tuirmai hanesan referénsia deit
- Kalidade rekuperasaun: context_hub_probe teste taxa hit top-k ho pergunta auto-generadu; context_Hub_explain fó pontuasaun por item
- Governasaun: sesaun/projeitu/nível globál, arkiviamentu TTL, evakuasaun kapásidade no supersede konflitu
- Kompressaun: uza fali kompressaun nativu DSH; ho kompresór: hub nia envolve summarize() no armazena resuméssiu hanesan memóriu ne'ebé bele hetan
- Restaurasaun intervalu-dobradu: troka iha rejimentu sesaun tomak inklui intervalu dobladu, no restabelese testu orijinál ho intervalu seq, rezumu ka desdobramento reversible
- Insights and audit: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- Presupostu di'ak: injesaun recall ida limitadu ba 1200 tokens no 4000 ms; iha tempu ramata lae, buat ruma sei la injetasaun no de'it oras-ramata recall mak bele hetan

## Inísiu Rápidu

Instala (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ka via Marketplace -> Adisiona Índice -> Context Hub; diretór lokál no arkivi.tgz ho dependénsia mós suportadu.
Recarga hafoin edita fonte la'ós reinstala: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komando `/context-hub compact` s `/context-hub status`:, `/context-hub review`, ztp2 `/context-hub forget/supersede/audit/log/export` z, zt3z.

## Requirements

DeepSeek Harness ho suporta bundle; Node.js/npm ba instalasaun; vetores lokál presiza `cd embed && npm install --ignore-scripts`.

## Nota

- `parameters` / `output.schema` iha ctx.tools.register tenke hanesan JSON Schema (array `required: [...]`).
- Dokumentasaun no espesifikasaun kompletu iha chinés simplifikadu no inglés iha docs/ no docs /i18n/.

## Lisensiamentu & Kreditu

Haree LICENSE iha repositoriu; publikadu iha npm hanesan dsh-context-hub.

---

Para hetan de'it detalhes, screenshots no documentasaun kompletu, hare [Full Simplified Chinese README](../../../README.md)

