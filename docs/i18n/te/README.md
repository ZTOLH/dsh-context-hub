[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · **తెలుగు** · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — కాంటెక్స్ట్ హబ్

DeepSeek Harness (DSH) కోసం కాంటెక్స్ట్ కంప్రెషన్, మెమరీ, ఇన్‍సైట్లను ఒకే బండిల్‍గా తెచ్చే ఒకే ప్లగిన్: ఒకసారి ఇన్‍స్టాల్, హోస్ట్‍పై బిల్డ్ లేకుండా స్వచ్ఛమైన ESM JavaScript, డేటా స్థానిక SQLite లో.

## ముఖ్య లక్షణాలు

- మెమరీ: turn/end వద్ద ప్రస్తుత మోడల్ నిర్మాణాత్మక జ్ఞాపకాలు సేకరిస్తుంది, 5 నాణ్యతా ప్రమాణాలు దాటి SQLite లో భద్రపరచబడతాయి
- రిజాల్: కీవర్డ్ + FTS5 trigram హైబ్రిడ్ స్కోరింగ్, పర్యాయపద విస్తరణ, స్కోప్ బరువు, సమయ క్షయం, ఐచ్ఛిక వెక్టర్ సారూప్యత; తదుపరి step లో «కేవలం సూచన కోసం» ఇంజెక్ట్
- కంప్రెషన్: DSH స్థానిక కంపాక్టేషన్ వాడుతుంది; compactor: hub summarize() ను చుట్టి సారాంశాలను వెతుకదగిన మెమరీగా భద్రపరుస్తుంది
- పునరుద్ధరణ: కుంచించిన భాగాలతో సహా పూర్తి లాగ్‍లో వెతకడం, seq పరిధి/సారాంశం ద్వారా పునరుద్ధరణ లేదా N స్టెప్స్ వరకు తిరిగి తీసుకురాగల unfold
- ఇన్‍సైట్లు, ఆడిట్: టోకెన్ ఖర్చు, వాటర్‍మార్క్, మెమరీ కూర్పు, సాఫ్ట్ డిలీట్, ఆడిట్ గొలుసు, JSON ఎక్స్‍పోర్ట్, సంబంధ గ్రాఫ్, సందేశ సూచిక
- కఠిన బడ్జెట్: ప్రతి రిజాల్‍కు 1200 టోకెన్లు, 4000 ms పరిమితి; వెంటనే మారే 7-భాషల ప్యానెల్

## త్వరిత ప్రారంభం

ఇన్‍స్టాల్ (npm, slim ప్యాకేజీ): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
లేదా Marketplace → Add Index → Context Hub; స్థానిక డైరెక్టరీ లేదా డిపెండెన్సీలతో .tgz కూడా పనిచేస్తుంది.
సోర్స్ మార్చిన తర్వాత మళ్లీ ఇన్‍స్టాల్ చేయకుండా రీలోడ్: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
కమాండ్లు: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## సిస్టమ్ అవసరాలు

బండిల్ మద్దతిచ్చే DeepSeek Harness; ఇన్‍స్టాల్‍కు Node.js/npm; స్థానిక వెక్టర్లకు `cd embed && npm install --ignore-scripts`.

## గమనికలు

- ctx.tools.register లో `parameters` / `output.schema` ప్రామాణిక JSON Schema అయి ఉండాలి (`required: [...]` అర్రే).
- పూర్తి డాక్యుమెంటేషన్, స్పెసిఫికేషన్లు docs/, docs/i18n/ లో చైనీస్, ఇంగ్లీష్‍లో అందుబాటులో ఉన్నాయి.

## లైసెన్స్ & కృతజ్ఞతలు

రెపోలో LICENSE చూడండి; npm పై dsh-context-hub గా ప్రచురించబడింది.

---

పూర్తి వివరాలు, స్క్రీన్‌షాట్లు మరియు సాంకేతిక గమనికల కోసం చూడండి [పూర్తి చైనీస్ డాక్యుమెంటేషన్](../../../README.md)

