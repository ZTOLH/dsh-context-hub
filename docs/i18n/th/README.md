[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · **ไทย** · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — ศูนย์กลางบริบท

ปลั๊กอินเดียวที่รวมการบีบอัดบริบท ความจำ และข้อมูลเชิงลึกไว้ในแพ็กเก็ตเดียวสำหรับ DeepSeek Harness (DSH): ติดตั้งครั้งเดียว JavaScript ESM ล้วนบนโฮสต์โดยไม่ต้อง build ข้อมูลอยู่ใน SQLite ในเครื่อง

## ฟีเจอร์หลัก

- ความจำ: ที่ turn/end โมเดลปัจจุบันสกัดความจำแบบมีโครงสร้าง ผ่านเกณฑ์คุณภาพ 5 ข้อก่อนบันทึกลง SQLite
- ดึงกลับ: ให้คะแนนผสมคำสำคัญ + FTS5 trigram พร้อมขยายคำเหมือน น้ำหนักขอบเขต การเสื่อมตามเวลา และความคล้ายเวกเตอร์แบบเลือกได้ ฉีดในขั้นถัดไปเป็น «เพื่ออ้างอิงเท่านั้น»
- บีบอัด: ใช้การบีบอัดแบบเนทีฟของ DSH เมื่อ compactor: hub ห่อ summarize() และบันทึกสรุปเป็นความจำที่ค้นได้
- กู้คืน: ค้นในบันทึกเต็มรวมส่วนที่บีบอัด กู้ตามช่วง seq หรือสรุป หรือ unfold ที่ย้อนกลับได้สูงสุด N ขั้น
- เชิงลึกและตรวจสอบ: การใช้ token ระดับน้ำ องค์ประกอบความจำ การลบแบบนุ่ม ห่วงโซ่ตรวจสอบ ส่งออก JSON กราฟความสัมพันธ์ และดัชนีข้อความ
- งบประมาณเข้มงวด: จำกัด 1200 token และ 4000 ms ต่อการดึงกลับ แผง 7 ภาษาสลับได้ทันที

## เริ่มต้นอย่างรวดเร็ว

ติดตั้ง (npm, แพ็กเก็ต slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
หรือผ่าน Marketplace → Add Index → Context Hub รองรับโฟลเดอร์ในเครื่องหรือ .tgz พร้อม dependency ด้วย
โหลดใหม่หลังแก้โค้ดโดยไม่ติดตั้งซ้ำ: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
คำสั่ง: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## ความต้องการของระบบ

DeepSeek Harness ที่รองรับ bundle; Node.js/npm สำหรับติดตั้ง; เวกเตอร์ในเครื่องต้องการ `cd embed && npm install --ignore-scripts`

## ข้อควรระวัง

- `parameters` / `output.schema` ใน ctx.tools.register ต้องเป็น JSON Schema มาตรฐาน (อาร์เรย์ `required: [...]`)
- เอกสารฉบับเต็มและสเปกมีภาษาจีนและอังกฤษใน docs/ และ docs/i18n/

## ใบอนุญาตและเครดิต

ดู LICENSE ในรีโป เผยแพร่บน npm ในชื่อ dsh-context-hub

---

ดูรายละเอียด ภาพหน้าจอ และหมายเหตุทางเทคนิคได้ที่ [เอกสารภาษาจีนฉบับเต็ม](../../../README.md)

