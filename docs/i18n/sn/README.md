[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Imwe plugin inounza compaction, memory uye nzwisiso pamwe chete muDSH bundle imwechete: isa kamwe, pure ESM JavaScript pane inomiririra isina nhanho yekuvaka, uye data rakachengetwa muSQLite yemuno.

## Zvinhu

- Memory: panguva dzokai / magumo, ano womuenzaniso extracts yakarongeka ndangariro kuti vapfuure 5 unhu zvinodiwa vasati akanyorwa kuna SQLite
- Yeuka: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- Kudzorera unhu: context_hub_probe anoedza pamusoro-k kubudirira mwero pamwe self-inokonzerwa queries; context_hub _ tsanangura anopa pa-chinhu zvibodzwa breakdowns
- Kutonga: musangano/chirongwa/zvikamu zvepasi rose, TTL archiving, capacity eviction and conflict supersede
- Compaction: reuses chizvarwa DSH compaction; pamwe compactor: nomusimboti nayo rinoputira pfupikisa (() uye zvitoro pfupiso sezvo searchable ndangariro
- Akapetwa-range kudzorerwa: anotsvaka yose purogiramu Log kusanganisira akapetwa siyana, uye anodzorera chepakutanga rugwaro kubudikidza seq siyana, pfupiso kana reversible unfold
- Insights uye ongororo: mamiriro epamusoro uye akazara matokeni, kuumbwa kupatsanurwa, kuburitsa chengetedzo, watermark, yakapetwa renji, ichangoburwa compaction, ndangariro kuumbwa, meseji indekisi, mutengo curve, nyoro bvisa, ongororo ketani uye JSON kunze kwenyika
- Hard bhajeti: imwe chete recall jekiseni iri capped pa 1200 zviratidzo uye 4000 ms; pamusoro nguva yakatarwa hapana injected uye chete recall-nguva yakatarwa iri Logged

## Kutanga Nokukurumidza

Isa (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kana kuti kuburikidza neMarketplace -> Wedzera Index -> Context Hub; madhairekitori emunharaunda uye.tgz zvinyorwa zvine zvinoenderana zvinotsigirwawo.
Reload pashure rokugadziridza kunobva pasina reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Mirairo: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZP3Z.

## Zvinodikanwa

DeepSeek Harness nekutsigirwa kwe bundle; Node.js / npm yekuisa; vector yemuno inoda `cd embed && npm install --ignore-scripts`.

## Mashoko

- `parameters` / `output.schema` mu ctx.tools.register inofanira kuva standard JSON Schema (array `required: [...]`).
- Zvinyorwa zvizere nezvinodikanwa zvinowanikwa muChinese Chakareruka neChirungu pasi pe docs/ uye docs/ i18n/.

## Zviremera & Credits

Ona LICENSE mu repository; yakabudiswa pa npm se dsh-context-hub.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

