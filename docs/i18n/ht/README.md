[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontèks Hub

Yon sèl plugin ki pote konpaksyon, memwa ak konesans ansanm nan yon sèl pake DSH: enstale yon fwa, pi bon kalite JavaScript ESM sou lame a ki pa gen okenn etap konstriksyon, ak done ki estoke nan SQLite lokal yo.

## Karakteristik

- Memwa: nan vire / nan fen, modèl aktyèl la ekstrè memwa estriktire ki pase 5 kritè bon jan kalite anvan yo te ekri nan SQLite.
- Rapèl: mo kle ibrid + nòt trigram FTS5 ak ekspansyon sinonim, ponderasyon dimansyon ak pouri tan, opsyonèlman konbine avèk resanblans vektè; sou fòm piki nan pwochen etap la kòm referans sèlman
- Kalite rekiperasyon: context_hub_probe teste to top-k hit ak rekèt pwòp tèt ou pwodwi; context_hub_explain bay dekonpozisyon nòt pou chak atik
- Gouvènans: sesyon/pwojè/niveau global, achiv TTL, degèpisman kapasite ak konfli ranplase
- konpaksyon: reutilize natif natal konpaksyon DSH; ak konpakteur: mwaye li vlope rezime () ak magazen rezime kòm memwa rechèch
- Retablisman ki plwaye: rechèch plen sesyon an ki gen ladan seri ki plwaye, epi restore tèks orijinal pa seri sek, rezime oswa revèsib.
- Insights ak kontwòl kontèks: sifas kontèks ak siy total, dekonpozisyon konpozisyon, rezèv pwodiksyon, filigran, chenn ki plwaye, konpaksyon resan, konpozisyon memwa, endèks mesaj, koub pri, efase mou, chèn odit ak ekspòtasyon JSON.
- Bidjè difisil: yon sèl piki rapèl limite nan 1200 marqueur ak 4000 ms; sou timeout pa gen anyen sou fòm piki epi sèlman rapèl-timeout konekte

## Kòmanse rapid

Enstale (npm, pake mens): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oswa atravè Marketplace -> Ajoute Endèks -> Kontèks Hub; Anyè lokal yo ak achiv.tgz ak depandans yo sipòte tou.
Rechaje apre koreksyon sous san re-enstale: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kòmandman: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Rechèch

DeepSeek Harness ak sipò pake; Node.js/npm pou enstalasyon; vektè lokal yo mande pou `cd embed && npm install --ignore-scripts`.

## Nòt

- `parameters` / `output.schema` nan ctx.tools.register dwe estanda JSON Schema (etalaj `required: [...]`).
- Dokimantasyon konplè ak espesifikasyon yo disponib nan Chinwa senplifye ak angle anba docs/ ak docs/i18n/.

## Lisans & Kredi

Gade LISANS nan depo a; pibliye sou npm kòm dsh-context-hub.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

