[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · **বাংলা** · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — কনটেক্সট হাব

DeepSeek Harness (DSH)-এর জন্য কনটেক্সট সংকোচন, মেমরি ও ইনসাইট এক বান্ডলে আনার একক প্লাগইন: একবার ইনস্টল, হোস্টে বিল্ড ছাড়াই বিশুদ্ধ ESM JavaScript, ডেটা স্থানীয় SQLite-এ।

## মূল বৈশিষ্ট্য

- মেমরি: turn/end-এ বর্তমান মডেল কাঠামোবদ্ধ স্মৃতি বের করে, 5টি মানের মাপকাঠি পেরিয়ে SQLite-এ সংরক্ষিত হয়
- রিক্যাল: কীওয়ার্ড + FTS5 trigram হাইব্রিড স্কোরিং, সমার্থক বিস্তার, স্কোপ ওজন ও সময়-ক্ষয়, ঐচ্ছিক ভেক্টর সাদৃশ্য; পরবর্তী step-এ «কেবল রেফারেন্সের জন্য» ইনজেক্ট
- সংকোচন: DSH-এর নেটিভ কম্প্যাক্টেশন ব্যবহার; compactor: hub summarize() মোড়ায় ও সারাংশ খোঁজার যোগ্য মেমরি হিসেবে রাখে
- পুনরুদ্ধার: সংকুচিত অংশসহ সম্পূর্ণ লগে খোঁজা, seq সীমা/সারাংশ দিয়ে ফিরিয়ে আনা বা N step পর্যন্ত পূর্বাবস্থায় ফেরানো
- ইনসাইট ও অডিট: টোকেন খরচ, ওয়াটারমার্ক, মেমরি গঠন, সফ্ট ডিলিট, অডিট চেইন, JSON এক্সপোর্ট, সম্পর্ক গ্রাফ ও বার্তা সূচক
- কঠোর বাজেট: প্রতি রিক্যাল 1200 টোকেন ও 4000 ms সীমা; তাৎক্ষণিক বদলানো 7-ভাষার প্যানেল

## দ্রুত শুরু

ইনস্টল (npm, slim প্যাকেজ): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
অথবা Marketplace → Add Index → Context Hub; স্থানীয় ডিরেক্টরি বা নির্ভরতাসহ .tgz-ও চলে।
সোর্স বদলানোর পর পুনরায় ইনস্টল ছাড়াই রিলোড: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
কমান্ড: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`।

## সিস্টেম প্রয়োজনীয়তা

বান্ডল-সমর্থিত DeepSeek Harness; ইনস্টলে Node.js/npm; স্থানীয় ভেক্টরের জন্য `cd embed && npm install --ignore-scripts`।

## নোট

- ctx.tools.register-এ `parameters` / `output.schema` আদর্শ JSON Schema হতে হবে (`required: [...]` অ্যারে)।
- সম্পূর্ণ ডকুমেন্টেশন ও স্পেসিফিকেশন docs/ ও docs/i18n/-এ চীনা ও ইংরেজিতে আছে।

## লাইসেন্স ও কৃতিত্ব

রেপোতে LICENSE দেখুন; npm-এ dsh-context-hub নামে প্রকাশিত।

---

বিস্তারিত, স্ক্রিনশট ও প্রযুক্তিগত তথ্যের জন্য দেখুন [সম্পূর্ণ চীনা ডকুমেন্টেশন](../../../README.md)

