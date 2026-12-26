[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · **Română** · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Centrul de Context

Un singur plugin care reunește compactarea contextului, memoria și analizele într-un pachet pentru DeepSeek Harness (DSH): instalare unică, JavaScript ESM pur pe partea gazdei fără build, date în SQLite local.

## Funcții principale

- Memorie: la turn/end modelul curent extrage amintiri structurate care trec prin 5 criterii de calitate înainte de salvarea în SQLite
- Recuperare: scor hibrid cuvinte-cheie + FTS5 trigram cu extindere de sinonime, ponderi de domeniu și atenuare temporală, opțional cu similaritate vectorială; injectat în pasul următor ca «doar de referință»
- Compactare: folosește compactarea nativă DSH; la compactor: hub învelește summarize() și salvează rezumatele ca amintiri căutabile
- Restaurare: căutare în jurnalul complet inclusiv segmentele pliate, restaurare pe interval seq, pe rezumat sau unfold reversibil pentru N pași
- Analize și audit: consum de token, watermark, compoziția memoriei, ștergere blândă, lanț de audit, export JSON, graf de relații și index de mesaje
- Buget strict: limită de 1200 token și 4000 ms per recuperare; panou în 7 limbi cu schimbare instantanee

## Pornire rapidă

Instalare (npm, pachet slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Sau prin Marketplace → Add Index → Context Hub; se acceptă și dosar local sau .tgz cu dependențe.
Reîncărcare după editarea sursei fără reinstalare: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comenzi: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Cerințe de sistem

DeepSeek Harness cu suport pentru pachete; Node.js/npm pentru instalare; vectorii locali necesită `cd embed && npm install --ignore-scripts`.

## Note

- `parameters` / `output.schema` în ctx.tools.register trebuie să fie JSON Schema standard (tablou `required: [...]`).
- Documentația completă și specificațiile sunt în chineză și engleză în docs/ și docs/i18n/.

## Licență și credite

Vezi LICENSE în depozit; publicat pe npm ca dsh-context-hub.

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](../../../README.md)

