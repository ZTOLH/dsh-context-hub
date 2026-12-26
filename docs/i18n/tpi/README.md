[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Wanpela plugin i save bungim ol samting bilong kompilasen, memori na save long en wantaim insait long wanpela liklik hap bilong DSH: putim wanpela taim, yusim ESM JavaScript long host na no gat wok long wokim, na kisim data i stap long lokal SQLite.

## Ol samting

- Memori: long taim bilong senis/lain, nau ol i kisim ol memori bilong ol samting ol i bin wokim na ol i winim 5-pela mak bilong gutpela pasin paslain long ol i raitim long SQLite
- Tingim: Hybrid keyword + FTS5 trigram scoring wantaim synonym expansion, scope weighting na time decay, opsional combined with vector similarity; injected into the next step as reference only
- Kwalita bilong kisim bek: kontekst_hub_probe i save traim namba wan seksen long ol askim em yet i kamapim; kontekst_hu_explain i givim displa mak bilong olgeta item
- Ol lain i mekim wok bilong bosim ol samting: ol miting/projek/ol wok bilong helpim ol man long olgeta hap, ol i save putim ol tok bilong TTL long arsip, ol i rausim ol manmeri na pinisim ol hevi
- Compaction: i yusim gen DSH compaction; long compactor: hub em i save pasim summarise() na putim ol summarises olsem ol samting inap painim
- Folded range restoration: i save painim olgeta session log wantaim ol folded ranges, na kisim bek rait bilong pastaim long sekwen range, sumary o reversible unfold
- Ol save na audit: konteksten hap na olgeta token, displa ol tokens, output reserve, watermark, folded ranges, nau tasol i stap long kompilasen, memory composition, message index, cost curve, soft delete, audit chain na JSON export
- Ol samting bilong baim ol toksave i no inap long yu mas kisim taim yu laik lusim wok: wanpela toksave bilong tingim ol tokens bai stap antap long 1200 token na 4000 ms; sapos yu no laik lusim wok, yu no ken putim wanpela toksave long en.

## Kisim Wok hariap

Install (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O long rot bilong Marketplace -> Add Index -> Context Hub; ol i save sapotim tu ol lokal direktori na.tgz arsip wantaim ol dependens.
Reload bihain long edit source without reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ol komed: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZT3Z.

## Ol samting ol i mas mekim

DeepSeek Harness wantaim bunel support; Node.js/npm for installation; local vectors require `cd embed && npm install --ignore-scripts`.

## Ol not

- `parameters` / `output.schema` long ctx.tools.register i mas stap olsem JSON Schema (array `required: [...]`).
- Ol i gat olgeta tok bilong en na ol mak bilong en long Tok Saina na Inglis i No Gat Tok, long as bilong ol tok doc/ na tok doc/i18n/.

## Tok Pisin na Ol Kredit

Lukim LICENSE long repository; ol i wokim long npm olsem dsh-context-hub.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

