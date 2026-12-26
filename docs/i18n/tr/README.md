[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · **Türkçe** · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — Bağlam Merkezi

DeepSeek Harness (DSH) için bağlam sıkıştırma, bellek ve içgörüleri tek bir pakette birleştiren eklenti: tek kurulum, ana bilgisayarda derlemesiz saf ESM JavaScript, veriler yerel SQLite'da.

## Ana Özellikler

- Bellek: turn/end anında mevcut model yapılandırılmış anılar çıkarır, 5 kalite ölçütünden geçerek SQLite'a kaydedilir
- Geri çağırma: eş anlamlı genişletme, kapsam ağırlığı, zaman azalması ve isteğe bağlı vektör benzerliği ile karma anahtar kelime + FTS5 trigram puanlaması; sonraki adıma «yalnızca referans için» enjekte edilir
- Sıkıştırma: DSH'nin yerel sıkıştırmasını kullanır; compactor: hub summarize() işlevini sarar ve özetleri aranabilir anı olarak kaydeder
- Geri yükleme: sıkıştırılmış bölümler dahil tam günlükte arama, seq aralığına/özetine göre geri yükleme veya N adıma kadar geri alınabilir unfold
- İçgörü ve denetim: token tüketimi, su işareti, bellek bileşimi, yumuşak silme, denetim zinciri, JSON dışa aktarma, ilişki grafiği ve ileti dizini
- Sıkı bütçe: geri çağırma başına 1200 token ve 4000 ms sınırı; anında değişen 7 dilli panel

## Hızlı Başlangıç

Kurulum (npm, slim paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Veya Marketplace → Add Index → Context Hub üzerinden; yerel dizin veya bağımlılıklı .tgz de kabul edilir.
Kodu düzenledikten sonra yeniden kurmadan yükleme: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komutlar: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Sistem Gereksinimleri

Paket destekli DeepSeek Harness; kurulum için Node.js/npm; yerel vektörler için `cd embed && npm install --ignore-scripts`.

## Notlar

- ctx.tools.register içindeki `parameters` / `output.schema` standart JSON Schema olmalıdır (`required: [...]` dizisi).
- Tam belgeler ve özellikler docs/ ve docs/i18n/ içinde Çince ve İngilizce olarak mevcuttur.

## Lisans ve Katkılar

Depodaki LICENSE dosyasına bakın; npm'de dsh-context-hub adıyla yayımlanmıştır.

---

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](../../../README.md)

