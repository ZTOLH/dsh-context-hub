[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · **ಕನ್ನಡ** · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — ಸಂದರ್ಭ ಕೇಂದ್ರ

DeepSeek Harness (DSH) ಗಾಗಿ ಸಂದರ್ಭ ಸಂಕುಚಿತಗೊಳಿಸುವಿಕೆ, ಮೆಮೊರಿ ಮತ್ತು ಒಳನೋಟಗಳನ್ನು ಒಂದೇ ಪ್ಯಾಕ್‌ನಲ್ಲಿ ತರುವ ಒಂದೇ ಪ್ಲಗಿನ್: ಒಮ್ಮೆ ಸ್ಥಾಪಿಸಿ, ಹೋಸ್ಟ್‌ನಲ್ಲಿ ನಿರ್ಮಾಣವಿಲ್ಲದೆ ಶುದ್ಧ ESM JavaScript, ಡೇಟಾ ಸ್ಥಳೀಯ SQLite ನಲ್ಲಿ.

## ಪ್ರಮುಖ ವೈಶಿಷ್ಟ್ಯಗಳು

- ಮೆಮೊರಿ: turn/end ನಲ್ಲಿ ಪ್ರಸ್ತುತ ಮಾದರಿ ರಚನಾತ್ಮಕ ನೆನಪುಗಳನ್ನು ಹೊರತೆಗೆಯುತ್ತದೆ, 5 ಗುಣಮಟ್ಟದ ಮಾನದಂಡ ದಾಟಿ SQLite ನಲ್ಲಿ ಉಳಿಯುತ್ತದೆ
- ಮರಳಿ ಪಡೆಯುವಿಕೆ: ಕೀವರ್ಡ್ + FTS5 trigram ಮಿಶ್ರ ಅಂಕ, ಸಮಾನಾರ್ಥಕ ವಿಸ್ತರಣೆ, ವ್ಯಾಪ್ತಿ ತೂಕ, ಕಾಲ ಕ್ಷಯ ಮತ್ತು ಐಚ್ಛಿಕ ವೆಕ್ಟರ್ ಹೋಲಿಕೆ; ಮುಂದಿನ ಹಂತದಲ್ಲಿ «ಉಲ್ಲೇಖಕ್ಕಾಗಿ ಮಾತ್ರ» ಸೇರಿಸಲಾಗುತ್ತದೆ
- ಸಂಕುಚಿತಗೊಳಿಸುವಿಕೆ: DSH ನ ಸ್ಥಳೀಯ ಸಂಕುಚನೆ ಬಳಸುತ್ತದೆ; compactor: hub summarize() ನ್ನು ಸುತ್ತುವರೆದು ಸಾರಾಂಶಗಳನ್ನು ಹುಡುಕಬಹುದಾದ ಮೆಮೊರಿಯಾಗಿ ಉಳಿಸುತ್ತದೆ
- ಮರುಸ್ಥಾಪನೆ: ಸಂಕುಚಿತ ಭಾಗಗಳೊಂದಿಗೆ ಸಂಪೂರ್ಣ ದಾಖಲೆಯಲ್ಲಿ ಹುಡುಕುವುದು, seq ವ್ಯಾಪ್ತಿ/ಸಾರಾಂಶದಿಂದ ಮರಳಿ ತರುವುದು ಅಥವಾ N ಹಂತಗಳವರೆಗೆ ಹಿಂತಿರುಗಬಹುದಾದ unfold
- ಒಳನೋಟ ಮತ್ತು ಲೆಕ್ಕಪರಿಶೋಧನೆ: ಟೋಕನ್ ವೆಚ್ಚ, ನೀರಿನ ಗುರುತು, ಮೆಮೊರಿ ಸಂಯೋಜನೆ, ಮೃದು ಅಳಿವು, ಲೆಕ್ಕಪರಿಶೋಧನಾ ಸರಪಳಿ, JSON ರಫ್ತು, ಸಂಬಂಧ ಗ್ರಾಫ್ ಮತ್ತು ಸಂದೇಶ ಸೂಚ್ಯಂಕ
- ಕಟ್ಟುನಿಟ್ಟಾದ ಬಜೆಟ್: ಪ್ರತಿ ಮರಳಿ ಪಡೆಯುವಿಕೆಗೆ 1200 ಟೋಕನ್ ಮತ್ತು 4000 ms ಮಿತಿ; ತಕ್ಷಣ ಬದಲಾಗುವ 7-ಭಾಷಾ ಫಲಕ

## ತ್ವರಿತ ಪ್ರಾರಂಭ

ಸ್ಥಾಪನೆ (npm, slim ಪ್ಯಾಕ್): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ಅಥವಾ Marketplace → Add Index → Context Hub; ಸ್ಥಳೀಯ ಫೋಲ್ಡರ್ ಅಥವಾ ಅವಲಂಬನೆಗಳೊಂದಿಗೆ .tgz ಸಹ ಕಾರ್ಯನಿರ್ವಹಿಸುತ್ತದೆ.
ಕೋಡ್ ಬದಲಾಯಿಸಿದ ನಂತರ ಮರುಸ್ಥಾಪನೆಯಿಲ್ಲದೆ ಮರುಲೋಡ್: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
ಆಜ್ಞೆಗಳು: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## ಸಿಸ್ಟಮ್ ಅವಶ್ಯಕತೆಗಳು

ಪ್ಯಾಕ್ ಬೆಂಬಲಿಸುವ DeepSeek Harness; ಸ್ಥಾಪನೆಗೆ Node.js/npm; ಸ್ಥಳೀಯ ವೆಕ್ಟರ್‌ಗಳಿಗೆ `cd embed && npm install --ignore-scripts`.

## ಟಿಪ್ಪಣಿಗಳು

- ctx.tools.register ನಲ್ಲಿ `parameters` / `output.schema` ಪ್ರಮಾಣಿತ JSON Schema ಆಗಿರಬೇಕು (`required: [...]` ರಚನೆ).
- ಸಂಪೂರ್ಣ ದಸ್ತಾವೇಜು ಮತ್ತು ವಿಶೇಷಣಗಳು docs/ ಮತ್ತು docs/i18n/ ನಲ್ಲಿ ಚೀನೀ ಮತ್ತು ಇಂಗ್ಲಿಷ್‌ನಲ್ಲಿ ಲಭ್ಯವಿದೆ.

## ಪರವಾನಗಿ ಮತ್ತು ಕೃತಜ್ಞತೆ

ರೆಪೋದಲ್ಲಿ LICENSE ನೋಡಿ; npm ನಲ್ಲಿ dsh-context-hub ಎಂದು ಪ್ರಕಟಿಸಲಾಗಿದೆ.

---

ಸಂಪೂರ್ಣ ವಿವರ, ಸ್ಕ್ರೀನ್‌ಶಾಟ್ ಮತ್ತು ತಾಂತ್ರಿಕ ಟಿಪ್ಪಣಿಗಳಿಗಾಗಿ ನೋಡಿ [ಸಂಪೂರ್ಣ ಚೀನೀ ದಸ್ತಾವೇಜು](../../../README.md)

