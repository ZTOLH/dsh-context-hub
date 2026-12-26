[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · **मराठी** · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — कॉन्टेक्स्ट हब

DeepSeek Harness (DSH) साठी कॉन्टेक्स्ट संक्षेपण, मेमरी व इनसाइट्स एकाच बंडलात आणणारा एकल प्लगिन: एकदा इन्स्टॉल, होस्टवर बिल्ड न करता शुद्ध ESM JavaScript, डेटा स्थानिक SQLite मध्ये.

## मुख्य वैशिष्ट्ये

- मेमरी: turn/end वर सध्याचा मॉडल रचनात्मक आठवणी काढतो, 5 गुणवत्ता निकष पार करून SQLite मध्ये जतन
- रिकॉल: कीवर्ड + FTS5 trigram हायब्रिड स्कोअरिंग, समानार्थी विस्तार, क्षेत्र भार व कालक्षय, ऐच्छिक वेक्टर साम्य; पुढील step मध्ये «फक्त संदर्भासाठी» इंजेक्ट
- संक्षेपण: DSH चे नेटिव्ह कॉम्पॅक्टेशन वापरते; compactor: hub summarize() ला गुंडाळतो व सारांश शोधता येणारी मेमरी म्हणून ठेवतो
- पुनर्प्राप्ती: संक्षिप्त भागांसह संपूर्ण लॉगमध्ये शोध, seq श्रेणी/सारांशानुसार पुनर्संचयन किंवा N step पर्यंत उलटता येणारा unfold
- इनसाइट व ऑडिट: टोकन खर्च, वॉटरमार्क, मेमरी रचना, सॉफ्ट डिलीट, ऑडिट साखळी, JSON निर्यात, संबंध आलेख व संदेश निर्देशिका
- कठोर बजट: प्रति रिकॉल 1200 टोकन व 4000 ms मर्यादा; त्वरित बदलणारे 7-भाषा पॅनल

## झटपट सुरुवात

इन्स्टॉल (npm, slim पॅकेज): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
किंवा Marketplace → Add Index → Context Hub; स्थानिक निर्देशिका किंवा अवलंबित्वांसह .tgz ही चालते.
स्रोत बदलल्यानंतर पुन्हा इन्स्टॉल न करता रीलोड: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
कमांड: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## सिस्टम आवश्यकता

बंडल समर्थन असलेले DeepSeek Harness; इन्स्टॉलसाठी Node.js/npm; स्थानिक वेक्टरसाठी `cd embed && npm install --ignore-scripts`.

## टिपा

- ctx.tools.register मधील `parameters` / `output.schema` मानक JSON Schema असले पाहिजे (`required: [...]` सरणी).
- संपूर्ण दस्तऐवज व विनिर्देश docs/ व docs/i18n/ मध्ये चीनी व इंग्रजीत उपलब्ध आहेत.

## परवाना व श्रेय

रेपोमधील LICENSE पहा; npm वर dsh-context-hub म्हणून प्रकाशित.

---

संपूर्ण तपशील, स्क्रीनशॉट आणि तांत्रिक माहितीसाठी पहा [संपूर्ण चीनी दस्तऐवज](../../../README.md)

