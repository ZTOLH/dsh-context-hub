[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub - Context Hub

Imwe plugin inounza compaction, memory uye nzwisiso pamwe chete muDSH bundle imwechete: isa kamwe, pure ESM JavaScript pane inomiririra isina nhanho yekuvaka, uye data rakachengetwa muSQLite yemuno.

## Zvinhu

- Memory: panguva dzokai / magumo, ano muenzaniso extracts yakarongeka ndangariro kuti vapfuure 5 unhu zvinodiwa vasati akanyorwa SQLite
- Yeuka: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Kudzorera unhu: context_hub_probe anoedza pamusoro-k yakabudirira mwero pamwe self-inokonzerwa queries; context_hub _ tsanangura anopa pa-chinhu zvibodzwa breakdowns
- Kutonga: musangano/chirongwa/zvikamu zvepasi rose, TTL archiving, kukwanisa kudzingwa uye kupesana kunotsiva
- Compaction: reuses chizvarwa DSH compaction; pamwe compactor: nomusimboti nayo rinoputira pfupikisa (() uye zvitoro pfupiso sezvo searchable ndangariro
- Akapetwa-range kudzorerwa: anotsvaka yose purogiramu Log kusanganisira akapetwa siyana, uye anodzorera chepakutanga rugwaro kubudikidza seq siyana, pfupiso kana reversible unfold
- Kuongorora uye kuongorora: mamiriro epamusoro uye ese matokeni, kugadzirwa kwekugadzirisa, kuburitsa chengetedzo, watermark, yakapetwa renji, ichangoburwa compaction, ndangariro yekugadzira, meseji index, mutengo wekurapa, nyoro bvisa, ongororo ketani uye JSON kutumira kunze
- Hard bhajeti: imwe chete inonzi recall injection inogumira pa1200 tokens uye 4000 ms; panguva yekupera hapana chinoiswa uye chete inonzi call-timeout inopinda

## Kutanga Nokukurumidza

Isa (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kana kuti kuburikidza ne Marketplace -> Wedzera Index -> Context Hub; madhairekitori emunharaunda uye.tgz zvinyorwa zvine zvazvinovimba zvinotsigirwawo.
Reload pashure rokugadziridza kunobva pasina reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Mirairo: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Zvinodikanwa

DeepSeek Harness ne bundle rutsigiro; Node.js/npm yekumisikidza; vector yemuno inoda `cd embed && npm install --ignore-scripts`.

## Mashoko

- `parameters` / `output.schema` mu ctx.tools.register inofanira kuva yakajairika JSON Schema (array `required: [...]`).
- Zvinyorwa zvizere nemashoko anokosha anowanikwa muChinese Chakareruka neChirungu pasi pe docs/ uye docs/ i18n/.

## Zviremera & Credits

Ona LICENSE iri mu repository; yakabudiswa pa npm se dsh-context-hub.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

