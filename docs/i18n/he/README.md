[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · **עברית** · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — מרכז הקשר

תוסף יחיד המאחד דחיסת הקשר, זיכרון ותובנות בחבילה אחת עבור DeepSeek Harness (DSH): התקנה חד־פעמית, JavaScript ESM טהור בצד המארח ללא בנייה, נתונים ב־SQLite מקומי.

## תכונות עיקריות

- זיכרון: ב־turn/end המודל הנוכחי מפיק זיכרונות מובנים העוברים 5 קריטריוני איכות לפני שמירה ב־SQLite
- שליפה: ניקוד היברידי מילות מפתח + FTS5 trigram עם הרחבת מילים נרדפות, משקולות היקף ודעיכה בזמן, ואפשרות דמיון וקטורי; מוזרק לשלב הבא כ־'לעיון בלבד'
- דחיסה: משתמש בדחיסה המובנית של DSH; עם compactor: hub עוטף את summarize() ושומר סיכומים כזיכרונות הניתנים לחיפוש
- שחזור: חיפוש ביומן המלא כולל קטעים מכווצים, שחזור לפי טווח seq, לפי סיכום או unfold הפיך ל־N צעדים
- תובנות וביקורת: צריכת token, סמן מים, הרכב הזיכרון, מחיקה רכה, שרשרת ביקורת, ייצוא JSON, גרף קשרים ומפתח הודעות
- תקציב קשיח: מגבלה של 1200 token ו־4000 מ״ש לשליפה; לוח ב־7 שפות עם החלפה מיידית

## התחלה מהירה

התקנה (npm, חבילת slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
או דרך Marketplace → Add Index → Context Hub; נתמכת גם תיקייה מקומית או .tgz עם תלויות.
טעינה מחדש לאחר עריכת המקור ללא התקנה חוזרת: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
פקודות: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## דרישות מערכת

DeepSeek Harness עם תמיכה בחבילות; Node.js/npm להתקנה; וקטורים מקומיים דורשים `cd embed && npm install --ignore-scripts`.

## הערות

- `parameters` / `output.schema` ב־ctx.tools.register חייבים להיות JSON Schema תקני (מערך `required: [...]`).
- תיעוד מלא ומפרטים זמינים בסינית ובאנגלית תחת docs/ ו־docs/i18n/.

## רישיון וקרדיטים

ראו LICENSE במאגר; פורסם ב־npm בשם dsh-context-hub.

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](../../../README.md)

