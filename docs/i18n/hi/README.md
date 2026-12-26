[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · **हिन्दी** · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — कॉन्टेक्स्ट हब

DeepSeek Harness (DSH) के लिए कॉन्टेक्स्ट संपीड़न, मेमोरी और इनसाइट्स को एक बंडल में लाने वाला एकल प्लगिन: एक बार इंस्टॉल, होस्ट पर बिना बिल्ड के शुद्ध ESM JavaScript, डेटा स्थानीय SQLite में।

## मुख्य विशेषताएँ

- मेमोरी: turn/end पर वर्तमान मॉडल संरचित स्मृतियाँ निकालता है, 5 गुणवत्ता मानदंड पार कर SQLite में सहेजी जाती हैं
- रिकॉल: कीवर्ड + FTS5 trigram हाइब्रिड स्कोरिंग, सिनोनिम विस्तार, स्कोप भार और समय-क्षय, वैकल्पिक वेक्टर समानता; अगले step में «केवल संदर्भ के लिए» इंजेक्ट
- संपीड़न: DSH की नेटिव कॉम्पैक्टेशन का उपयोग; compactor: hub summarize() को लपेटता है और सारांश को खोज योग्य मेमोरी में सहेजता है
- पुनर्प्राप्ति: संपीड़ित खंडों सहित पूर्ण लॉग में खोज, seq सीमा/सारांश से पुनर्स्थापना या N step तक उलटने योग्य unfold
- इनसाइट और ऑडिट: टोकन खर्च, वॉटरमार्क, मेमोरी संरचना, सॉफ़्ट डिलीट, ऑडिट चेन, JSON एक्सपोर्ट, संबंध ग्राफ़ और संदेश सूचकांक
- कड़ा बजट: प्रति रिकॉल 1200 टोकन और 4000 ms सीमा; तुरंत बदलने वाला 7-भाषा पैनल

## त्वरित आरंभ

इंस्टॉल (npm, slim पैकेज): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
या Marketplace → Add Index → Context Hub; स्थानीय निर्देशिका या निर्भरताओं सहित .tgz भी चलता है।
स्रोत बदलने के बाद बिना रीइंस्टॉल रीलोड: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
कमांड: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`।

## सिस्टम आवश्यकताएँ

बंडल सहित DeepSeek Harness; इंस्टॉल के लिए Node.js/npm; स्थानीय वेक्टर के लिए `cd embed && npm install --ignore-scripts`।

## नोट्स

- ctx.tools.register में `parameters` / `output.schema` मानक JSON Schema होने चाहिए (`required: [...]` सरणी)।
- पूर्ण दस्तावेज़ और विनिर्देश docs/ व docs/i18n/ में चीनी और अंग्रेज़ी में उपलब्ध हैं।

## लाइसेंस और श्रेय

रेपो में LICENSE देखें; npm पर dsh-context-hub के नाम से प्रकाशित।

---

पूर्ण विवरण, स्क्रीनशॉट और तकनीकी जानकारी के लिए देखें [पूर्ण चीनी दस्तावेज़](../../../README.md)

