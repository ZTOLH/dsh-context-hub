[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Ien plugin dy't kompaktering, ûnthâld en ynsjoch byinoar bringt yn ien inkele DSH-bondel: ienris ynstallearje, suver ESM JavaScript op 'e host sûnder boustap, en gegevens opslein yn lokale SQLite.

## Funksjes

- Unthâld: by beurt/ein ekstrakt it hjoeddeistige model strukturearre oantinkens út dy't 5 kwaliteitskritearia passe foardat se nei SQLite skreaun wurde
- Recall: hybride kaaiwurd + FTS5 trigram skoare mei synonym útwreiding, omfang gewicht en tiid ferfal, opsjoneel kombinearre mei vector oerienkomst; ynjeksje yn 'e folgjende stap allinich as referinsje
- Retrieval kwaliteit: context_hub_probe tests top-k hit rate mei sels-generearre queries; context_hub_explain jout per-item skoare ôfbraak
- Bestjoer: sesje/projekt/globale tiers, TTL-argivearring, kapasiteitsútsetting en konflikt ferfange
- Kompakt: werbrûkt native DSH-kompaksje; mei compactor: hub it wraps summarize () en bewarret gearfettings as sykjen oantinkens
- Restauraasje fan foldberik: trochsykje it folsleine sesjelogboek ynklusyf foldbere berik, en herstelt orizjinele tekst per folchoarderberik, gearfetting of omkearber ûntfold
- Ynsjoch en kontrôle: kontekst oerflak en totale tokens, gearstalling ferdieling, útfier reserve, wettermerk, foldbere berik, resinte kompaktering, ûnthâld gearstalling, berjocht yndeks, kosten kromme, sêft wiskjen, kontrôle keten en JSON eksportearje
- Hurde budzjet: in inkele recall ynjeksje wurdt capped op 1200 tokens en 4000 ms; op time-out wurdt neat ynstutsen en allinich recall-timeout wurdt oanmeld

## Snelstart

Ynstallearje (npm, slim bondel): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Of fia Marketplace -> Add Index -> Context Hub; lokale mappen en.tgz-argiven mei ôfhinklikens wurde ek stipe.
Ferfarskje nei it bewurkjen fan boarne sûnder opnij te ynstallearjen: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kommando's: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Fersiken

DeepSeek Harness mei bondel stipe; Node.js/npm foar ynstallaasje; lokale vectors fereaskje `cd embed && npm install --ignore-scripts`.

## Notysje

- `parameters` / `output.schema` yn ctx.tools.register moat standert JSON Schema (array `required: [...]`) wêze.
- Folsleine dokumintaasje en spesifikaasjes binne beskikber yn ferienfâldige Sineesk en Ingelsk ûnder docs/ en docs/i18n/.

## Lisinsje en tankbewiis

Sjoch LICENSE yn 'e repository; publisearre op npm as dsh-context-hub.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

