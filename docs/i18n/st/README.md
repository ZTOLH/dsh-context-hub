[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin e 'ngoe e kopanyang ho panya ha leihlo, mohopolo le leseli ka har'a sehlopha se le seng sa DSH: kenya hang, JavaScript ea ESM e hloekileng ho host ntle le mohato oa kaho, le data e bolokiloeng sebakeng sa SQLite.

## Likarolo

- Memori: qetellong ea phetoho, mohlala oa hona joale o ntša mehopolo e hlophisitsoeng e fetisang litekanyetso tse 5 tsa boleng pele e ngoloa ho SQLite
- Hopola: lentsoe la sehlooho le kopaneng + FTS5 trigram scoring e nang le katoloso ea li-synonym, boima ba boholo le ho senyeha ha nako, ka boikhethelo e kopantsoe le ho tšoana ha vector; e kenngoa mohatong o latelang e le tšupiso feela
- Boleng ba ho fumana: context_hub_probe e etsa liteko tsa top-k hit rate ka lipotso tse hlahisoang ke motho; context_hub _ explain e fana ka lintlha tse arohaneng ka ntlha
- Puso: seboka/morero/litekanyo tsa lefatše, ho boloka TTL, ho qhalana ha bokhoni le ho felisoa ha likhohlano
- Compaction: e sebelisa bocha compaction ea DSH; ka compactor: hub e phutha kakaretso() mme e boloka kakaretso e le mehopolo e ka batloang
- Ho tsosolosa sebaka se phuthetsoeng: ho batla log ea kopano e feletseng ho kenyeletsa libaka tse phuthetsoe, le ho khutlisa mongolo oa pele ka sekhahla se latelang, kakaretso kapa ho phutholoha ho ka khutlisetsoang
- Lintlha le tlhahlobo: bokaholimo ba maemo le li-token tse felletseng, ho aroloa ha sebopeho, polokelo ea tlhahiso, letšoao la metsi, mefuta e phuthetsoeng, ho hatelloa ha morao tjena, sebopeho sa memori, index ea molaetsa, sekhahla sa litšenyehelo, ho hlakola bonolo, ketane ea tlhahlobo le JSON kantle ho naha
- Tekanyetso e thata: ho kenngoa ha khopotso e le 'ngoe ho na le moeli oa li-token tse 1200 le 4000 ms; nakong ea nako ea ho qetela ha ho letho le kenngoang mme ke nako ea ho hopola feela e tlalehiloeng

## Qala ka Potlako

Ho kenya (npm, sephutheloana se tšesaane): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kapa ka Marketplace -> Add Index -> Context Hub; li-directory tsa lehae le li-archives tsa.tgz tse nang le litlamorao le tsona lia tšehetsoa.
Reload ka mor'a ho hlophisa mohloli ntle le ho kenya hape: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Taelo: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Litlhoko

DeepSeek Harness e nang le tšehetso ea li-bundle; Node.js/npm bakeng sa ho kenya; Li-vector tsa lehae li hloka `cd embed && npm install --ignore-scripts`.

## Litokomane

- `parameters` / `output.schema` ho ctx.tools.register e tlameha ho ba JSON Schema ea standard (lerata la `required: [...]`).
- Litokomane le litlhaloso tse feletseng li fumaneha ka Sechaena se nolofalitsoeng le Senyesemane tlas'a docs/ le docs/i18n/.

## Laesense & Likoloto

Sheba LICENSE ho polokelo; e hatisitsoeng ka npm e le dsh-context-hub.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

