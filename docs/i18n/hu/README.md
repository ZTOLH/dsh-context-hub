[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontextusközpont

Egyetlen bővítmény, amely a kontextustömörítést, a memóriát és az elemzéseket egy csomagban egyesíti a DeepSeek Harness (DSH) számára: egyszeri telepítés, tiszta ESM JavaScript a gazdaoldalon build nélkül, adatok helyi SQLite-ban.

## Fő funkciók

- Memória: turn/endkor a jelenlegi modell strukturált emlékeket nyer ki, amelyek 5 minőségi kritériumon mennek át az SQLite-mentés előtt
- Visszakeresés: hibrid pontozás kulcsszavak + FTS5 trigram szinonimabővítéssel, hatókör-súlyokkal és időbeli csengéssel, opcionálisan vektorhasonlósággal; a következő lépésbe «csak tájékoztatásul» injektálva
- Tömörítés: a DSH natív kompaktálását használja; compactor: hub esetén körbeveszi a summarize()-t, és az összefoglalókat kereshető emlékként menti
- Visszaállítás: keresés a teljes naplóban az összecsukott szakaszokkal együtt, visszaállítás seq-tartomány, összefoglaló vagy visszafordítható unfold alapján N lépésre
- Elemzés és audit: tokenfelhasználás, vízjel, memória-összetétel, lágy törlés, auditlánc, JSON-export, kapcsolatgráf és üzenetindex
- Szigorú költségkeret: 1200 token és 4000 ms korlát visszakeresésenként; 7 nyelvű panel azonnali váltással

## Gyors indítás

Telepítés (npm, slim csomag): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Vagy a Marketplace → Add Index → Context Hub úton; helyi mappa vagy .tgz függőségekkel szintén támogatott.
Újratöltés forráskód módosítása után újratelepítés nélkül: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Parancsok: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Rendszerkövetelmények

DeepSeek Harness csomagtámogatással; Node.js/npm a telepítéshez; helyi vektorokhoz `cd embed && npm install --ignore-scripts`.

## Megjegyzések

- A ctx.tools.register `parameters` / `output.schema` mezőinek szabványos JSON Schemának kell lenniük (`required: [...]` tömb).
- Teljes dokumentáció és specifikációk kínaiul és angolul a docs/ és docs/i18n/ mappákban.

## Licenc és köszönetnyilvánítás

Lásd a LICENSE fájlt a tárolóban; npm-en dsh-context-hub néven megjelentetve.

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](../../../README.md)

