[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [हिन्दी](../hi/README.md) · [বাংলা](../bn/README.md) · [Bahasa Indonesia](../id/README.md) · [اردو](../ur/README.md) · [Nigerian Pidgin](../pcm/README.md) · [مصرى](../ar/README.md) · [मराठी](../mr/README.md) · [Tiếng Việt](../vi/README.md) · [తెలుగు](../te/README.md) · [Kiswahili](../sw/README.md) · [Hausa](../ha/README.md) · [Türkçe](../tr/README.md) · [لہندا پنجابی](../pa/README.md) · [தமிழ்](../ta/README.md) · [粵語](../yue/README.md) · [吳語](../wuu/README.md) · [فارسی (ایران)](../fa/README.md) · [ไทย](../th/README.md) · [ગુજરાતી](../gu/README.md) · [ಕನ್ನಡ](../kn/README.md) · [Nederlands](../nl/README.md) · [Polski](../pl/README.md) · [Українська](../uk/README.md) · [Čeština](../cs/README.md) · [Svenska](../sv/README.md) · [Dansk](../da/README.md) · [Suomi](../fi/README.md) · [Norsk bokmål](../nb/README.md) · [Ελληνικά](../el/README.md) · [עברית](../he/README.md) · [Română](../ro/README.md) · [Magyar](../hu/README.md) · [Български](../bg/README.md) · [Bahasa Melayu](../ms/README.md) · [Filipino](../tl/README.md) · **မြန်မာဘာသာ** · [ភាសាខ្មែរ](../km/README.md) · [नेपाली](../ne/README.md) · [മലയാളം](../ml/README.md) · [Azərbaycan](../az/README.md) · [Oʻzbekcha](../uz/README.md) · [繁體中文](../zh-TW/README.md)

# dsh-context-hub — အကြောင်းအရာ ဗဟိုချက်

DeepSeek Harness (DSH) အတွက် အကြောင်းအရာ ချုံ့ခြင်း၊ မှတ်ဉာဏ်နှင့် ထိုးထွင်းသိမြင်မှုတို့ကို တစ်စုတည်းအဖြစ် ပေါင်းစပ်ထားသော plugin တစ်ခု။ တစ်ကြိမ်သာ တပ်ဆင်ရပြီး host ဘက်တွင် build မလိုသော သန့်စင်သည့် ESM JavaScript ဖြစ်ကာ ဒေတာကို ဒေသတွင်း SQLite တွင် သိမ်းဆည်းသည်။

## အဓိက လုပ်ဆောင်ချက်များ

- မှတ်ဉာဏ်: turn/end တွင် လက်ရှိမော်ဒယ်က အဆောက်အဦးရှိသော မှတ်သားမှုများကို ထုတ်ယူပြီး အရည်အသွေး စံနှုန်း ၅ ခု ဖြတ်သန်းပြီးမှ SQLite သို့ သိမ်းသည်
- ပြန်လည်ရယူခြင်း: သော့စကားလုံး + FTS5 trigram ပေါင်းစပ်အမှတ်ပေးမှု၊ စကားလုံးတူညီမှု ချဲ့ထွင်မှု၊ နယ်ပယ်အလိုက် အလေးချိန်နှင့် အချိန်လျော့နည်းမှုတို့ ပါဝင်ပြီး ရွေးချယ်စရာ ဗက်တာဆင်တူမှုလည်း သုံးနိုင်သည်။ နောက်တစ်ဆင့်သို့ «ကိုးကားရန်သာ» ဟု ထည့်သွင်းသည်
- ချုံ့ခြင်း: DSH ၏ မူရင်း compaction ကို အသုံးပြုသည်။ compactor: hub ဖြစ်ပါက summarize() ကို ခြုံပြီး အကျဉ်းချုပ်များကို ရှာဖွေနိုင်သော မှတ်သားမှုများအဖြစ် သိမ်းသည်
- ပြန်လည်ရရှိခြင်း: ချုံ့ထားသော အပိုင်းများအပါအဝင် မှတ်တမ်းအပြည့်အစုံကို ရှာဖွေနိုင်ပြီး seq အပိုင်းအခြား၊ အကျဉ်းချုပ် သို့မဟုတ် အပြန်အလှန်ပြန်ဖွင့်နိုင်သော unfold အဆင့် N ဖြင့် ပြန်ရနိုင်သည်
- ထိုးထွင်းသိမြင်မှုနှင့် စာရင်းစစ်: token သုံးစွဲမှု၊ watermark၊ မှတ်ဉာဏ်ဖွဲ့စည်းမှု၊ နူးညံ့သော ဖျက်ခြင်း၊ စာရင်းစစ်ကွင်းဆက်၊ JSON တင်ပို့မှု၊ ဆက်ဆံရေးဂရပ်နှင့် မက်ဆေ့ချ်အညွှန်း
- တင်းကြပ်သော ဘတ်ဂျက်: တစ်ကြိမ်လျှင် token 1200 နှင့် 4000 ms အကန့်အသတ်။ ဘာသာစကား ၇ မျိုးပါ ကိရိယာအကန့်ကို ချက်ချင်းပြောင်းလဲနိုင်သည်

## အမြန်စတင်ရန်

တပ်ဆင်ရန် (npm, slim ပက်ကေ့ချ်): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
သို့မဟုတ် Marketplace → Add Index → Context Hub မှတစ်ဆင့်။ ဒေသတွင်း ဖိုလ်ဒါ သို့မဟုတ် မှီခိုမှုပါ .tgz ကိုလည်း ပံ့ပိုးသည်။
အရင်းအမြစ်ပြင်ဆင်ပြီးနောက် ပြန်လည်မတပ်ဆင်ဘဲ ပြန်လည်ဆွဲချရန်: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
အမိန့်များ: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`။

## စနစ်လိုအပ်ချက်များ

bundle ကို ပံ့ပိုးသော DeepSeek Harness; တပ်ဆင်ရန် Node.js/npm; ဒေသတွင်း ဗက်တာအတွက် `cd embed && npm install --ignore-scripts` လိုအပ်သည်။

## မှတ်ချက်များ

- ctx.tools.register ရှိ `parameters` / `output.schema` သည် စံသတ်မှတ်ထားသော JSON Schema (`required: [...]` array) ဖြစ်ရမည်။
- အပြည့်အစုံ စာရွက်စာတမ်းနှင့် သတ်မှတ်ချက်များကို docs/ နှင့် docs/i18n/ တွင် တရုတ်နှင့် အင်္ဂလိပ်လို ရနိုင်သည်။

## လိုင်စင်နှင့် ကျေးဇူးတင်စကား

သိုက်မှတ်ရှိ LICENSE ကို ကြည့်ပါ။ npm တွင် dsh-context-hub အမည်ဖြင့် ထုတ်ဝေထားသည်။

---

အသေးစိတ်၊ ဖန်သားပြင်ဓာတ်ပုံနှင့် နည်းပညာမှတ်ချက်များအတွက် ကြည့်ပါ [အပြည့်အစုံ တရုတ်စာရွက်စာတမ်း](../../../README.md)

