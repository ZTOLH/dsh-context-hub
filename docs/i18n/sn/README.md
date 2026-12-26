[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Imwe plugin inounza compaction, ndangariro uye nzwisiso pamwechete mune imwechete DSH bundle: isa kamwe chete, yakachena ESM JavaScript pane inomiririra pasina nhanho yekuvaka, uye data rakachengetwa munzvimbo yeSQLite.

## Zvinhu

- Memory: pakutendeuka/kuguma, muenzaniso unowanika anobvisa ndangariro yakarongwa kuti vapfuure 5 unhu zvinodiwa vasati anyorwa SQLite
- Yeuka: hybrid kiyi izwi + FTS5 trigram zvibodzwa pamwe synonym kuwedzera, kukura huremu uye nguva decay, zvingasarudzwa kuiswa pamwe vector kufanana; jekiseni mune inotevera danho sezvo bhuku chete
- Kudzorera unhu: context_hub_probe anoedza pamusoro-k kurova mwero pamwe pachako akagadzirwa queries; context_hub _ explain anopa per chinhu zvibodzwa kuparara
- Kutonga: chikamu/chirongwa/pasi rose, TTL archiving, capacity eviction uye conflict substitution
- Compaction: anoshandisazve native DSH compaction; pamwe compactor: hub rinoputira summarize() uye anochengeta pfupiso sezvo kutsvaka ndangariro
- Kudzorera-range folded: kunotsvaka yose session log kusanganisira folded ranges, uye anodzora mavambo chinyorwa ne sequ range, pfupiso kana reversible unfold
- Kuziva uye kuongorora: nzvimbo yemamiriro ezvinhu uye zviyero zvenguva dzose, kupatsanurwa kwezvinyorwa, kugadzirwa kwemashoko, mvura yekugadzira, mazinga akapetwa, kuiswa kwakapfupikiswa, kuumbwa kwekuyeuka, mharidzo index, mutengo wekutengesa, kudzima nyore, cheni yekuongorora uye JSON kutumira
- Hard bhajeti: imwe chete call nguva jekiseni riri muganhu 1200 tokens uye 4000 ms; panguva timeout hapana jekiseni uye chete call-timeout iri logged

## Kutanga Nokukurumidza

Kuisa (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kana kuti kuburikidza neMarketplace -> Add Index -> Context Hub; madhairekitori emuno uye.tgz archives ane zvinoenderana zvinotsigirwawo.
Reload pashure pokugadzirisa tsime pasina reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Mitemo: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Zvinodikanwa

DeepSeek Harness ine bundle rutsigiro; Node.js/npm yekumisikidza; vectors yemuno inoda `cd embed && npm install --ignore-scripts`.

## Mashoko

- `parameters` / `output.schema` mu ctx.tools.register inofanira kuva standard JSON Schema (array `required: [...]`).
- Zvinyorwa zvizere uye tsanangudzo zvinowanika muChirungu neChinese chiri nyore pasi pe docs/ uye docs/i18n/.

## Zviremera & Credits

Ona LICENSE mubhuku; rakabudiswa musi npm sezvo dsh-mugariro-hub.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

