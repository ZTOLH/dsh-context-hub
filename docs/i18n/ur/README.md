[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · **اردو** · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — کانٹیکسٹ ہب

DeepSeek Harness (DSH) کے لیے کانٹیکسٹ کمپریشن، میموری اور بصیرت کو ایک بنڈل میں لانے والا واحد پلگ اِن: ایک بار انسٹال، ہوسٹ پر بغیر بلڈ کے خالص ESM JavaScript، ڈیٹا مقامی SQLite میں۔

## اہم خصوصیات

- میموری: turn/end پر موجودہ ماڈل ساختہ یادداشتیں نکالتا ہے، 5 معیار کے اصول پاس کر کے SQLite میں محفوظ ہوتی ہیں
- ری کال: کلیدی لفظ + FTS5 trigram ہائبرڈ اسکورنگ، ہم معنی توسیع، دائرہ وزن اور وقتی زوال، اختیاری ویکٹر مشابہت؛ اگلے step میں «صرف حوالے کے لیے» انجکشن
- کمپریشن: DSH کی مقامی کمپیکٹیشن استعمال کرتا ہے؛ compactor: hub summarize() کو لپارتا ہے اور خلاصے کو قابلِ تلاش میموری میں رکھتا ہے
- بحالی: کمپریسڈ حصوں سمیت مکمل لاگ میں تلاش، seq حد/خلاصے سے بحالی یا N step تک قابلِ الٹ unfold
- بصیرت اور آڈٹ: ٹوکن خرچ، واٹر مارک، میموری کی ترکیب، نرم حذف، آڈٹ زنجیر، JSON ایکسپورٹ، تعلقات گراف اور پیغام اشاریہ
- سخت بجٹ: فی ری کال 1200 ٹوکن اور 4000 ms کی حد؛ فوری تبدیلی کا 7 زبانی پینل

## فوری آغاز

انسٹال (npm، slim پیکج): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
یا Marketplace → Add Index → Context Hub؛ مقامی ڈائریکٹری یا انحصاروں سمیت .tgz بھی چلتا ہے۔
سورس بدلنے کے بعد دوبارہ انسٹال کیے بغیر ری لوڈ: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
کمانڈز: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`۔

## سسٹم کی ضروریات

بنڈل کی حمایت کرنے والا DeepSeek Harness؛ انسٹال کے لیے Node.js/npm؛ مقامی ویکٹر کے لیے `cd embed && npm install --ignore-scripts`۔

## نوٹس

- ctx.tools.register میں `parameters` / `output.schema` معیاری JSON Schema ہونے چاہئیں (`required: [...]` صف)۔
- مکمل دستاویزات اور تفصیلات docs/ اور docs/i18n/ میں چینی اور انگریزی میں دستیاب ہیں۔

## لائسنس اور سہرا

ریپو میں LICENSE دیکھیں؛ npm پر dsh-context-hub کے نام سے شائع۔

---

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](../../../README.md)

