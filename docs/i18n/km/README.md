[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · [မြန်မာဘာသာ](../my/README.md) · **ភាសាខ្មែរ** · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — មជ្ឈមណ្ឌលបរិបទ

កម្មវិធីជំនួយតែមួយដែលបញ្ចូលគ្នានូវការបង្រួមបរិបទ ការចងចាំ និងការវិភាគជាកញ្ចប់តែមួយសម្រាប់ DeepSeek Harness (DSH)៖ ដំឡើងតែម្ដង ជា JavaScript ESM សុទ្ធនៅខាង host ដោយមិនចាំបាច់ build ទិន្នន័យរក្សាទុកក្នុង SQLite ក្នុងម៉ាស៊ីន។

## មុខងារសំខាន់ៗ

- ការចងចាំ៖ នៅ turn/end ម៉ូដែលបច្ចុប្បន្នទាញយកការចងចាំមានរចនាសម្ព័ន្ធ ដែលឆ្លងកាត់លក្ខណវិនិច្ឆ័យគុណភាព ៥ មុនរក្សាទុកចូល SQLite
- ការទាញយកវិញ៖ ពិន្ទុចម្រុះពាក្យគន្លឹះ + FTS5 trigram ព្រមទាំងការពង្រីកពាក្យដូចគ្នា ទម្ងន់វិសាលភាព និងការធ្លាក់ចុះតាមពេលវេលា ជម្រើសបន្ថែមភាពដូចគ្នានៃ vector; បញ្ចូលទៅជំហានបន្ទាប់ជា «សម្រាប់ឯកសារយោងតែប៉ុណ្ណោះ»
- ការបង្រួម៖ ប្រើការបង្រួមដើមរបស់ DSH; ពេល compactor: hub រុំ summarize() ហើយរក្សាទុកសង្ខេបជាការចងចាំដែលស្វែងរកបាន
- ការស្ដារវិញ៖ ស្វែងរកក្នុងកំណត់ហេតុពេញលេញរួមទាំងផ្នែកដែលបានបត់ ស្ដារតាមចន្លោះ seq តាមសង្ខេប ឬ unfold ដែលអាចបត់បែនវិញបាន N ជំហាន
- ការវិភាគ និងសវនកម្ម៖ ការប្រើប្រាស់ token សញ្ញាទឹក សមាសភាពនៃការចងចាំ ការលុបទន់ ខ្សែសង្វាក់សវនកម្ម នាំចេញ JSON ក្រាហ្វទំនាក់ទំនង និងសន្ទស្សន៍សារ
- ថវិកាតឹងរ៉ឹង៖ ដែនកំណត់ 1200 token និង 4000 ms ក្នុងមួយដងទាញយក; បន្ទះ ៧ ភាសាដែលប្ដូរបានភ្លាមៗ

## ចាប់ផ្តើមរហ័ស

ដំឡើង (npm, កញ្ចប់ slim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ឬតាម Marketplace → Add Index → Context Hub; ក៏គាំទ្រថតឯកសារក្នុងម៉ាស៊ីន ឬ .tgz ព្រមទាំងអាស្រ័យភាព។
ផ្ទុកឡើងវិញក្រោយកែប្រែប្រភពដោយមិនចាំបាច់ដំឡើងថ្មី៖ `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
ពាក្យបញ្ជា៖ `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`។

## តម្រូវការប្រព័ន្ធ

DeepSeek Harness ដែលគាំទ្រកញ្ចប់; Node.js/npm សម្រាប់ដំឡើង; vector ក្នុងម៉ាស៊ីនត្រូវការ `cd embed && npm install --ignore-scripts`។

## កំណត់ចំណាំ

- `parameters` / `output.schema` ក្នុង ctx.tools.register ត្រូវជា JSON Schema ស្តង់ដារ (អារេ `required: [...]`).
- ឯកសារពេញលេញ និងលក្ខណវិនិច្ឆ័យមានជាភាសាចិន និងអង់គ្លេសនៅ docs/ និង docs/i18n/។

## អាជ្ញាប័ណ្ណ និងការទទួលស្គាល់

មើល LICENSE ក្នុងឃ្លាំង; ចេញផ្សាយលើ npm ក្នុងឈ្មោះ dsh-context-hub។

---

សម្រាប់ព័ត៌មានលម្អិត រូបភាពអេក្រង់ និងកំណត់ចំណាំបច្ចេកទេស សូមមើល [ឯកសារភាសាចិនពេញលេញ](../../../README.md)

