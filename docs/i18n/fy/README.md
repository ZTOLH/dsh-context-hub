[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekst hub

De organisaasje hat in eigen webside, dy't ek yn it Frysk beskikber is: www.sjoch.nl It bedriuw hat twa haadkantoaren en ien ôfdieling yn Ljouwert.

## Funksjes

- Unthâld: by turn/end, it aktuele model pakt strukturearre ûnthâld út dat 5 kwaliteitskritearia foldoet foardat it nei SQLite skreaun wurdt
- Recall: hybride trefwurd + FTS5 trigramscore mei synonymútwreiding, omfangweging en tiidferfal, opsjoneel kombinearre mei feterlik lykwicht; yn de folgjende stap inkeld as referinsje ynfoege
- Ophaalkwaliteit: context_hub_probe testet top-k treffersnelheid mei sels oanmakke queries; context_Hub_Explain jout per item skoare útsûnderings
- Governance: sesje/projekt/globale lagen, TTL-argivearring, kapasiteitsferwidering en konfliktoerskriuwing
- Kompresje: brûkt de ynboude DSH- kompresje opnij; mei compactor: hub wurdt summarize() omslein en wurde gearfettingen as trochsichtich ûnthâld bewarre
- Werstel fan ynfoege berik: sykje troch it hiele sesjelogboek mei ynfoegde berik, en herstelt de oarspronklike tekst fia in oerienkommende omfang, gearfetting of weromkearbere útfâlding
- Ynsjoch en audit: kontekst oerflak en totale tokens, komponint ûnderferdieling, útfier reserve, wettermerk, foltôge berik, resinte komprimearjen, ûnthâld komponinten, berjochtyndekse, kostenkromme, soft delete, audit chain en JSON eksport
- Hard budget: in ienfâldige weromlûkingsynjeksje is beheind ta 1200 tokens en 4000 ms; by tiidslimyt wurdt neat ynjektearre en allinnich de weromlûkingstiidlimyt wurdt logge

## Snelstart

Ynstallear (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Of fia Marketplace -> Add Index -> Context Hub; lokale mappen en.tgz-archyven mei ôfhinklikens wurde ek stipe.
Opnij lade nei it bewurkjen fan de boarne sûnder op' e nij te ynstallearjen: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
De stêd hat trije spoarstasjons: Z1, Z2 en Z3.

## Fersiken

De namme komt ek foar as: Noard-Súd, N.S. of Noord-Zuid; in doarp yn de gemeente Ljouwerter Krante

## Notysje

- De 100- en de 200 m binne yn it Ingelsk bekend as "the standard" (de standert).
- De folsleine dokumintaasje en spesifikaasjes binne beskikber yn it Ingelsk ûnder docs/.

## Lisinsje en tankbewiis

De namme komt ek foar as: N.P.-Stichting, in stichting yn Ljouwert.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

