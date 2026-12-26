[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Yon Plugin ki pote konpakasyon, memwa ak insight ansanm nan yon sèl DSH pakè: enstale yon fwa, pye ESM JavaScript sou lame a san yo pa etap bati, ak done ki estoke nan SQLite lokal.

## Karakteristik

- Memwa: nan vire / fen, modèl aktyèl la ekstrè memwa estriktire ki pase 5 kritè kalite anvan yo ekri nan SQLite
- Sonje: mo kle ibrid + FTS5 trigram ponyon ak ekspansyon sinonim, pwa sijè ki abòde lan ak detwi tan, opsyonèlman konbine avèk resanblans vektè; enjekte nan pwochen etap la kòm referans sèlman
- Kalite retrè: context_hub_probe teste to-k pousantaj frape ak pwòp tèt ou-jwenn kesyon; context_hub _explain bay kraze pousan pou chak atik
- Gouvènans: sesyon/ Pwojè/Tier mondyal, TTL achiving, kapasite ekvize ak ranplasman konfli
- Compaction: reutilize natif natal DSH compaction; ak compactor: kouto li vlope rezime() epi magazen rezime kòm memwa rechèch
- Retounen ranje pliye: chache nan tout log sesyon an ki gen ladan ranje plize, ak retabli tèks orijinal pa ranje seksyèl, rezime oswa revèrsib dekouvri
- Enspeksyon ak odit: sifas kontèks ak total tokens, kraze konpozisyon, rezèv pwodiksyon, mak dlo, ranje pliye, kompakasyon resan, konpozisyon memwa, endèks mesaj, koub pri, retire san pwoblèm, chèn odit ak JSON ekspòtasyon
- Biwojè difisil: yon piki rapèl sèl se limite a 1200 tokens ak 4000 ms; sou tanpa pa enjekte anyen epi sèlman rapèl-tanpa yo te anrejistre

## Kòmanse rapid

Enstale (npm, pakè mens): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Oswa atravè Marketplace -> Add Index -> Kontèks Hub; Direktwa lokal ak.tgz achiv ki gen depandans yo sipòte tou.
Reload apre modifikasyon sous san yo pa re-enstale: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kòmandman: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Rechèch

DeepSeek Harness ak sipò pakèt; Node.js / npm pou enstalasyon; vektè lokal mande pou `cd embed && npm install --ignore-scripts`.

## Nòt

- `parameters` / `output.schema` nan ctx.tools.register dwe estanda JSON Schema (zaryè `required: [...]`).
- Dokimantasyon konplè ak espesifikasyon yo disponib nan Chinwa senplifye ak angle anba dokiman / ak dokiman/i18n/.

## Lisans & Kredi

Gade LICENSE nan depo a; pibliye sou npm kòm dsh-context-hub.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

