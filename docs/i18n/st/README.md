[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Context Hub

Plugin e le 'ngoe e kopanyang ho kopanya, memori le temohisiso hammoho ka har'a sephutheloana se le seng sa DSH: kenya hanngoe, ESM JavaScript e hloekileng moamoheli ntle le mohato oa kaho, le data e bolokiloeng sebakeng sa SQLite.

## Likarolo

- Memory: ka ho retelehela / qetellong, ea hona joale ea mohlala extracts hlophisitsoeng hopola lintho tse feta 5 boleng ditekanyetso pele e ngotsweng ho SQLite
- Hopola: lentsoe la sehlooho le kopaneng + FTS5 trigram scoring e nang le katoloso ea mantsoe a tšoanang, boima ba boholo le ho senyeha ha nako, ka boikhethelo e kopantsoe le ho tšoana ha vector; e kenngoa mohatong o latelang e le litšupiso feela
- Boleng ba ho lata: liteko tsa context_hub_probe top-k hit rate ka lipotso tse iketselitseng; context_hub _ explain e fana ka lintlha tsa lintlha ka ntlha
- Tsamaiso: seboka/morero/maemo a lefatše, ho boloka TTL, ho leleka matla le ho tlosa likhohlano
- Compaction: reuses letsoalloa DSH compaction; le compactor: setsi e wraps akaretsa (() le mabenkeleng kakaretso ka searchable hopola lintho
- Ho khutlisetsa sebaka se koahetsoeng: ho batla lenane la mananeo a felletseng ho kenyeletsoa libaka tse koahetsoeng, le ho khutlisa mongolo oa mantlha ka sekhahla sa seq, kakaretso kapa ho pheta-pheta
- Lintlha le tlhahlobo: bokaholimo ba moelelo le li-tokens tse felletseng, ho aroloa ha sebopeho, polokelo ea tlhahiso, watermark, mekhahlelo e petsohileng, compaction ea morao tjena, sebopeho sa memori, index ea molaetsa, lekhalo la litšenyehelo, ho hlakola bonolo, ketane ea tlhahlobo le JSON
- Hard budget: e 'ngoe ea ho hopola ente e capped ka 1200 tokens le 4000 ms; ka nako ea ho qetela ha ho letho le kenngoa' me feela hopola-nako ea ho fela e tlalehiloe

## Qala ka Potlako

Kenya (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Kapa ka Marketplace -> Add Index -> Context Hub; di-directory tsa sebaka le.tgz archives tse nang le dependencies le tsona lia tšehetsoa.
Reload ka mor'a ho fetola mohloli ntle le reinstalling: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Litaelo: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Litlhoko

DeepSeek Harness le tšehetso ea bundle; Node.js/npm bakeng sa ho kenya; li-vector tsa lehae li hloka `cd embed && npm install --ignore-scripts`.

## Litokomane

- `parameters` / `output.schema` ho ctx.tools.register e tlameha ho ba JSON Schema e tloaelehileng (array `required: [...]`).
- Litokomane tse feletseng le litlhaloso li fumaneha ka Senyesemane le Sechaena se Nolofalitsoeng tlas'a docs/ le docs/ i18n/.

## Laesense & Likoloto

Bona LICENSE polokelong; e phatlalalitsoe ho npm joalo ka dsh-context-hub.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

