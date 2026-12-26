[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · **لہندا پنجابی** · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — کانٹیکسٹ ہب

DeepSeek Harness (DSH) واسطے کانٹیکسٹ کمپریشن، یادداشت تے بصیرت نوں اک ہی بنڈل وچ لیاؤن والا اکلا پلگ اِن: اک وار انسٹال، ہوسٹ اُتے بنا بلڈ خالص ESM JavaScript، ڈیٹا مقامی SQLite وچ۔

## اہم خصوصیتاں

- یادداشت: turn/end اُتے موجودہ ماڈل ساختہ یاداں کڈھدا اے، 5 معیار پار کر کے SQLite وچ محفوظ
- ری کال: کلیدی لفظ + FTS5 trigram ملا سکورنگ، ہم معنی ودھاؤ، دائرہ بھار تے وقتی گھٹاؤ، اختیاری ویکٹر مشابہت؛ اگلے step وچ «صرف حوالے واسطے» انجکشن
- کمپریشن: DSH دی اصل کمپیکٹیشن ورتدا اے؛ compactor: hub summarize() نوں لپیٹدا اے تے خلاصے نوں لبھن یوگ یادداشت وچ رکھدا اے
- بحالی: کمپریس حصےآں سمیت پورا لاگ لبھن، seq حد/خلاصے نال بحالی یا N step تک مڑاؤن یوگ unfold
- بصیرت تے آڈٹ: ٹوکن خرچ، واٹر مارک، یادداشت دی بنتر، نرم مٹاؤ، آڈٹ زنجیر، JSON ایکسپورٹ، رشتہ گراف تے پیغام انڈیکس
- سخت بجٹ: ہر ری کال 1200 ٹوکن تے 4000 ms حد؛ فوری بدلن والا 7 بولی پینل

## جلدی شروعات

انسٹال (npm، slim پیکج): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
یا Marketplace → Add Index → Context Hub؛ مقامی فولڈر یا انحصاراں سمیت .tgz وی چلدا اے۔
سورس بدلن مگروں مڑ انسٹال کیتے بغیر ری لوڈ: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
کمانڈ: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`۔

## سسٹم دیاں لوڑاں

بنڈل دی حمایت کرن والا DeepSeek Harness؛ انسٹال واسطے Node.js/npm؛ مقامی ویکٹر واسطے `cd embed && npm install --ignore-scripts`۔

## نوٹس

- ctx.tools.register وچ `parameters` / `output.schema` معیاری JSON Schema ہوݨے چاہیدے (`required: [...]` لسٹ)۔
- پوری دستاویزات تے تفصیل docs/ تے docs/i18n/ وچ چینی تے انگریزی وچ موجود نيں۔

## لائسنس تے شکریہ

ریپو وچ LICENSE ویکھو؛ npm اُتے dsh-context-hub دے ناں نال چھاپیا گیا۔

---

مکمل تفصیل، سکرین شاٹ تے تکنیکی نوٹس واسطے ویکھو [مکمل چینی دستاویزات](../../../README.md)

