[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

ሓደ ፕለጊን፡ ውሕስነት፣ ትውስታን ምርኣይን ብሓደ ኣብ ሓደ DSH ባንድል ዘትሕዝ፡ ሓደ ግዜ ምስራሕ፡ ንጹህ ESM JavaScript ኣብ ኣባይ ብዘይ መስርሕ ምህናጽ፡ ከምኡውን ኣብቲ ከባቢ SQLite ዝተሓማቐሩ ዳታታት።

## ባህርያት

- ትዝክሮ: ኣብ መወዳእታ/መወዳእታ፡ እቲ ናይ ሕጂ ሞዴል ናብ SQLite ቅድሚ ምጽሓፍኡ 5 መለክዒታት ጥዕናን ዝሓለፉ ዝተወደቡ ትዝክሮታት ይወስድ
- ትዝክር፡ ሃይብሪድ ቁልፍ ቃል + FTS5 ትግራማ ምቁጽጻር ምስ ስምምዓት ምስፋሕፋሕ፣ ናይ ስክፍታ ክብደት ከምኡ'ውን ግዜ ምውሓስ፣ ብምርጫ ምስ ቬክተር ተመሳሰልነት ዝተኣሳሰር፤ ኣብ ቀጻሊ ስጉምቲ ከም መረዳእታ ጥራይ ይተኽል።
- ናይ ምርካብ ብቕዓት: context_hub_probe ብገዛእ ርእሱ ዝፍጠር ሕቶታት ዝለዓለ-k ናይ ምትእትታው መጠን ይፈትሕ; context_hub _ explain ንነፍሲ ወከፍ ንጥፈታት ነጥቢ የቕርብ
- ምሕደራ: ኣኼባ/ፕሮጀክት/ዓለምለኻዊ ደረጃታት, ትልቲን ኣርክቪጅንግ, ናይ ዓቕሚ ምብታን ምትካኽ ግጭት
- Compaction: ናይ መበቆል DSH compaction ዳግም ይጥቀም; ምስ compactor: hub ድማ ክፋል የዕብልል (summary) ⁇ ) ፡ ሓጺራትን ከም መታን ዝድለ ትዝታታትን ይእከብ።
- ናይ ቀጽሪ ተኻታሊ ምምላስ: ነቲ ምሉእ ናይ ኣኼባ መዝገብ፡ እንተላይ ዝተዓረመ ኣሃዛት ይደሊ፣ ከምኡ'ውን ነቲ ኦሪጅናል ጽሑፍ ብቀጽሪ ተካታሊ፡ ብሓጺሩ ወይ ድማ ብተኸታሊ ክግለጽ ይገብር
- መረዳእታታትን ኦዲት: ከባቢያዊ ገጽን ሓፈሻዊ ቶከናትን፣ ምድብባስ ውህደትን፣ ውፅኢት ኣታዊ፣ ዋተርማርክ፣ ዝተቐየረ ክልል፣ ቀረባ ምስትኽኻር፣ ውህደት ትውስታ፣ ኢንዴክስ መልእኽቲ፣ ኩርባ ወጻኢታት፣ ለጋስ ምጥፋእ፣ ሰንሰለት ኦዲት ከምኡ'ውን JSON ኤክስፖርት
- ከቢድ ባጀት: ሓደ ናይ ምዝውዋር መርፌ ኣብ 1200 ቶክንን 4000 msን ዝተገደበ ኢዩ፣ ኣብ ግዜ ዕረፍቲ ዝኾነ ነገር ኣይግበርን ጥራይ'ዩ ዝዝከር

## ቀልጢፍካ ምጅማር

ምትካል (npm, ስኒም ባንድ): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ወይ ድማ ብመንገዲ ዕዳጋ -> ኢንዴክስ ተወሳኺ -> ኮንቴክስት ሃብ; ናይ ከባቢ ዳይሬክቶሪዎች ከምኡ'ውን ምስ ወሰን ዘለዎም.tgz ኣርክሂቭታት እውን ይድግፉ።
ድሕሪ ምጽናሕ ዳግም ምምላእ ምንጪ ብዘይ ዳግም ምትካል: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
ኣዘዝቲ: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`

## ብቕዓታት

ናይ ጥልቀት ምርካብ ኣጠማምጣ ምስ ምትሕብባር ባንድ; Node.js/npm ንተክኣል; ዞባዊ ቬክተር `cd embed && npm install --ignore-scripts` የድልዮ እዩ።

## ትሕዝቶ

- `parameters` / `output.schema` ኣብ ctx.tools.register ናይ መደበኛ JSON Schema (array `required: [...]`) ክኸውን ኣለዎ።
- ምሉእ ሰነድን ዝርዝር ሓበሬታን ብቀሊል ቻይንኛን እንግሊዝኛን ኣብ ትሕቲ docs/ ከምኡ'ውን docs/i18n/ ይርከብ።

## ፍቃድ & ክሬዲት

ኣብ መዝገብ ዘሎ LICENSE ርአ።

---

ንዝያዳ ዝርዝር ሓበሬታ፡ ስክሪን ምስረታትን ምሉእ ሰነድን፡ ኣብ [ምሉእ ቀሊል ቻይንኛ README](../../../README.md)

