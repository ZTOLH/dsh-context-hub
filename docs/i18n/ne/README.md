[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · **नेपाली** · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — सन्दर्भ केन्द्र

DeepSeek Harness (DSH) का लागि सन्दर्भ संकुचन, मेमोरी र अन्तर्दृष्टिलाई एउटै बन्डलमा जोड्ने एउटा प्लगइन। एकपटक मात्र इन्स्टल गर्ने, होस्टतर्फ बिल्डबिना शुद्ध ESM JavaScript, र डाटा स्थानीय SQLite मा सुरक्षित।

## मुख्य विशेषताहरू

- मेमोरी: turn/end मा हालको मोडेलले संरचित स्मृतिहरू निकाल्छ, जुन SQLite मा सुरक्षित गर्नुअघि 5 गुणस्तर मापदण्ड पार गर्छ
- रिकल: किवर्ड + FTS5 trigram हाइब्रिड स्कोरिङ, समानार्थी विस्तार, दायरा भार र समय क्षय, वैकल्पिक भेक्टर समानतासहित; अर्को चरणमा «केवल सन्दर्भका लागि» भनी इन्जेक्सन
- संकुचन: DSH को मूल कम्प्याक्सन प्रयोग गर्छ; compactor: hub हुँदा summarize() लाई घेर्छ र सारांशलाई खोजयोग्य स्मृति रूपमा सुरक्षित गर्छ
- पुनर्स्थापना: संकुचित खण्डसहित पूरै लगमा खोजी, seq दायरा वा सारांशअनुसार पुनर्स्थापना, वा N चरणसम्म उल्ट्याउन मिल्ने unfold
- अन्तर्दृष्टि र अडिट: टोकन खपत, वाटरमार्क, मेमोरी संरचना, सफ्ट डिलिट, अडिट चेन, JSON निर्यात, सम्बन्ध ग्राफ र सन्देश सूचकांक
- कडा बजेट: प्रति रिकल 1200 टोकन र 4000 ms सीमा; 7 भाषाको प्यानल तुरन्त स्विचयोग्य

## छिटो सुरुवात

इन्स्टल (npm, slim प्याकेज): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
वा Marketplace → Add Index → Context Hub मार्फत; स्थानीय फोल्डर वा निर्भरतासहित .tgz पनि समर्थित।
स्रोत सम्पादनपछि पुनःइन्स्टल नगरी रिलोड गर्न: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
कमाण्डहरू: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`।

## प्रणाली आवश्यकताहरू

बन्डल समर्थन गर्ने DeepSeek Harness; इन्स्टलका लागि Node.js/npm; स्थानीय भेक्टरका लागि `cd embed && npm install --ignore-scripts` आवश्यक।

## नोटहरू

- ctx.tools.register मा `parameters` / `output.schema` मानक JSON Schema (`required: [...]` एरे) हुनुपर्छ।
- पूर्ण कागजात र विशिष्टता docs/ र docs/i18n/ मा चिनियाँ र अङ्ग्रेजीमा उपलब्ध छन्।

## इजाजतपत्र र श्रेय

रिपोजिटरीको LICENSE हेर्नुहोस्; npm मा dsh-context-hub नामले प्रकाशित।

---

पूर्ण विवरण, स्क्रिनसट र प्राविधिक नोटहरूका लागि हेर्नुहोस् [पूर्ण चिनियाँ कागजात](../../../README.md)

