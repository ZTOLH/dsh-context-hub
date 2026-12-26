[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · **مصرى** · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — مركز السياق

إضافة واحدة تجمع ضغط السياق والذاكرة والرؤى في حزمة واحدة لـ DeepSeek Harness (DSH): تثبيت مرة واحدة، JavaScript ESM خالص على المضيف بلا بناء، والبيانات في SQLite محلياً.

## المميزات الرئيسية

- الذاكرة: عند turn/end يستخرج النموذج الحالي ذكريات منظمة تجتاز 5 معايير جودة قبل حفظها في SQLite
- الاسترجاع: تقييم هجين بالكلمات المفتاحية + FTS5 trigram مع توسيع المرادفات ووزن النطاق وتلاشي الزمن، واختيارياً تشابه المتجهات؛ يُحقن في الخطوة التالية كـ «للمرجعية فقط»
- الضغط: يستخدم ضغط DSH الأصلي؛ مع compactor: يلفّ hub دالة summarize() ويحفظ الملخصات كذكريات قابلة للبحث
- الاستعادة: بحث في السجل الكامل بما فيه الأجزاء المضغوطة، واستعادة بنطاق seq أو ملخص أو unfold قابل للعكس حتى N خطوة
- الرؤى والتدقيق: استهلاك الرموز، علامة الامتلاء، تركيبة الذاكرة، الحذف الناعم، سلسلة التدقيق، تصدير JSON، رسم العلاقات وفهرس الرسائل
- ميزانية صارمة: حد 1200 رمز و4000 ms لكل استرجاع؛ لوحة بـ 7 لغات مع تبديل فوري

## البدء السريع

التثبيت (npm، حزمة slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
أو عبر Marketplace → Add Index → Context Hub؛ يقبل أيضاً مجلداً محلياً أو .tgz مع الاعتماديات.
إعادة التحميل بعد تعديل الكود دون إعادة التثبيت: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
الأوامر: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## متطلبات النظام

DeepSeek Harness بدعم الحزم؛ Node.js/npm للتثبيت؛ المتجهات المحلية تتطلب `cd embed && npm install --ignore-scripts`.

## ملاحظات

- يجب أن تكون `parameters` / `output.schema` في ctx.tools.register مخطط JSON قياسياً (مصفوفة `required: [...]`).
- التوثيق الكامل والمواصفات متوفرة بالصينية والإنجليزية في docs/ وdocs/i18n/.

## الترخيص والحقوق

راجع LICENSE في المستودع؛ منشور على npm باسم dsh-context-hub.

---

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](../../../README.md)

