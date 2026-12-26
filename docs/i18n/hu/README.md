[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · **Magyar** · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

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

