[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Yon Plugin ki pote compaction, memwa ak Sur ansanm nan yon sèl pake DSH: enstale yon fwa, pi ESM JavaScript sou lame a san yo pa etap bati, ak done ki estoke nan SQLite lokal yo.

## Karakteristik

- Memwa: nan vire / fen, modèl aktyèl la ekstrè memwa estriktire ki pase 5 kritè bon jan kalite anvan yo te ekri nan SQLite
- Sonje: mo kle ibrid + FTS5 trigram nòt ak ekspansyon sinonim, pwa sijè ki abòde lan ak tan dekonpozisyon, opsyonèl konbine avèk vector resanblans; enjekte nan pwochen etap la kòm referans sèlman
- Rekipere bon jan kalite: context_hub_probe tès tèt-k pousantaj frape ak pwòp tèt ou-pwodwi rechèch; context_hub _ eksplike bay pou chak atik nòt pann
- Gouvènans: sesyon/pwojè/nivo mondyal, achiv TTL, evakyasyon kapasite ak konfli ranplase
- Compaction: reuses natif natal DSH compaction; ak compactor: mwaye li vlope rezime (y) ak magazen rezime kòm memwa rechèch
- Folded-ranje restorasyon: rechèch sesyon an plen journaux ki gen ladan ranje plisman, ak restore tèks orijinal pa seq ranje, rezime oswa reversible déplier
- Ensights ak kontwòl kontab: sifas kontèks ak total jeton, pann konpozisyon, rezèv pwodiksyon, filigran, ranje plisman, dènye compaction, konpozisyon memwa, endèks mesaj, koub pri, Soft efase, chèn kontwòl kontab ak JSON ekspòtasyon
- Hard bidjè: yon sèl piki rapèl limite nan 1200 tokens ak 4000 ms; sou tan-finisman pa gen anyen ki enjekte e se sèlman tan-finisyon rapèl anrejistre

## Kòmanse rapid

Enstale (npm, ti boul): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oswa via Marketplace -> Ajoute Index -> Kontèks Hub; anyè lokal yo ak.tgz achiv ak depandans yo tou sipòte.
Reload apre modification sous san réinstaller: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kòmandman: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Rechèch

DeepSeek Harness ak sipò pakèt; Node.js / npm pou enstalasyon; vektè lokal mande `cd embed && npm install --ignore-scripts`.

## Nòt

- `parameters` / `output.schema` nan ctx.tools.register dwe estanda JSON Schema (array `required: [...]`).
- Dokimantasyon konplè ak espesifikasyon yo disponib nan lang Chinwa senplifye ak angle anba dokiman/ ak dokiman/ i18n/.

## Lisans & Kredi

Gade LICENSE nan depo a; pibliye sou npm kòm dsh-context-hub.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

