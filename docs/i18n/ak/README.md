[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin baako a ɛde compaction, nkae ne nimdeɛ ba mu wɔ DSH nkokoɔ biako mu: fa to prɛko, ESM JavaScript kronn wɔ ɔfã no so a enni ntoboaseɛ biara, ne data a wɔde sie wɔ SQLite hɔ.

## Nneɛma a ɛwɔ hɔ

- Nkae: wɔ mmirika/awieeɛ no, seesei nhwɛso no twe nkae a wɔahyehyɛ a wɔtɔ so 5 quality criteria ansa na wɔde akyerɛw akɔ SQLite
- Kae: hybrid keyword + FTS5 trigram scoring a ɛne nsɛso extension, scope weighting ne time decay, wɔ apԑde mu a wɔde fa vector resemblance ho; wɔde no hyɛ ɛkwan a edi hɔ so sɛ reference nko
- N'anibereɛ: context_hub_probe yɛ nsɛmmisa a wɔde wɔn ankasa ma no ho nhwehwɛmu a ɛboro so; context_hub _ explain de asɛmti biara mu nsunsuansoɔ a wɔkyekyɛ
- Adwumakuo: nhyiamu/adwuma/ wiase nyinaa asetenam, TTL archiving, tumi a wɔtu firi hɔ ne akyinnyegyeɛ a ɛtwa toɔ
- Compaction: de DSH compaction a wɔde di dwuma foforɔ; wɔ compactor: hub mu no, ɛbobɔ mfatoho mu() na ɛkora mfatoho mu sɛ nkae a wobetumi ahwehwɛ
- Folded-range restoration: hwehwɛ session log no nyinaa a wɔfa folded ranges ka ho, na twe original text no kɔ seq range, summary anaa reversible unfold
- Nhwehwɛmu ne nhwehwɛmu: nsɛm tebea ne nkontaabu mu nhyehyeɛ, nnwom ase a wɔakyekyɛ, output reserve, watermark, folded ranges, nnansa yi na wɔde ayɛ adwuma, nkae adeyɛ, nkrataa index, cost curve, soft delete, audit chain and JSON export
- Ntuaboɔ a emu yɛ den: nsesae baako a wɔde frɛfrɛ no wɔ mfatoho 1200 ne 4000 ms; berɛ a wɔhyɛ da hyɛ da no, biribiara nni hɔ a wɔde hyɛ da na nsesae a wɔhyɛda no nko ara na wɔde kyerɛwtohɔ di dwuma

## Ahyɛase a Ɛtwa Ntɛm

Fa no to hɔ (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Anaa wɔ Marketplace -> Add Index -> Context Hub; ɛwɔ hɔ nso sɛ wɔde nkorɔfo di dwuma ne.tgz archives a ɛne dependencies.
Twerɛtohɔ krataa a ɛwɔ kasahodoɔ no mu no, fa to wo nsa.
Nkyerεkyerεmu: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Nsεm a wɔde di dwuma

DeepSeek Harness a ɛboa nkokoaa; Node.js/npm de si hɔ; local vectors hwehwɛ `cd embed && npm install --ignore-scripts`.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- `parameters` / `output.schema` wɔ ctx.tools.register mu no ɛsɛ sɛ ɛyɛ JSON Schema (array `required: [...]`) de.
- Nhoma ne nkyerɛkyerɛmu a edi mũ wɔ Chinese Simplified ne English mu wɔ docs/ ne docs/i18n/ ase.

## Adwumayɛ ho agyinatuo ne nkontaabu

Hwɛ LICENSE wɔ adwadiebea; wotintim npm sɛ dsh-context-hub.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

