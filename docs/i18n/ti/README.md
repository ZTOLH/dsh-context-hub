[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — ዓውደ-ጽሑፍ ማእከል

ሓደ ፕለጊን ኣብ ሓደ DSH ባንድ ኮምፓክሽን፣ ማህደረ ትውስታን መረዳእታን ብሓባር ዘምጽእ፡ ሓንሳብ ምስ ተተኽለ፡ ንጹህ ESM ጃቫስክሪፕት ኣብ ሆስት ብዘይ ዝኾነ ናይ ህንጻ ስጉምቲ፡ ከምኡ'ውን ኣብቲ SQLite ዝተሓዘ ዳታ።

## ባህርያት

- ትዝታ: ኣብ መቐይሮ/መወዳእታ፡ እቲ ናይ ሕጂ ሞዴል ቅድሚ ናብ SQLite ምጽሓፍ 5 ናይ ብቕዓት መስፈርታት ዝሓለፉ ዝተዋደዱ ትዝታታት የውጽእ
- መዘኻኸሪ፡ ናይ ሃይብሪድ ቁልፍ ቃል + FTS5 ትግራም ነጥቢ ምስ ተመሳሰልቲ ዝርጋሐ፡ ክብደት ስኮፕን ግዜን ምውዳቕ፡ ብውክልና ምስ ቬክተር ምምስሳል ዝተሓዋወሰ፡ ኣብ ቀጻሊ ደረጃ ከም መወከሲ ጥራይ እዩ ዚኣቱ
- ናይ ምርካብ ብቕዓት: context_hub_probe tests top-k hit rate with self-generated queries; context_hub _explain ንነፍሲ ወከፍ ንጥፈታት ነጥቢ ዝህብን
- ምምሕዳር: ኣኼባ/ፕሮጀክት/ዓለምለኻዊ ደረጃታት፣ ናይ TTL ኣርካይቪንግ፣ ዓቕሚ ምውጋድን ግርጭት ምትካእን
- Compaction: ዳግመ-ምጥቃም ተወላዲ DSH compaction; ምስ ኮምፓክተር: hub it wraps summarize ((() ከምኡ'ውን ነቲ ሓጺር ሓሳባት ከም መመልከቲ ዝኽሪ ይዕቅቦ
- ምምላስ ናይ ዝተጠምዘዘ-ክልል: ነቲ ሙሉእ ናይ ክፍለ ግዜ መዝገብ፡ እንተላይ ዝተጠማዘዘ ክፋላት ይደሊ፣ ከምኡ'ውን ነቲ መበቆላዊ ጽሑፍ ብ seq range, summary or reversible unfold ይመልሶ
- መረዳእታን ኦዲትን: ናይ ከባቢ ላዕልን ሓፈሻዊ ቶከንን፡ ምድብ ኣሰራርሓ፡ ውፅኢታዊ ረዚን፡ ዋተርማርክ፡ ዝተጠምዘዙ ክልላት፡ ኣብ ቀረባ እዋን ዝተኻየደ ምትእስሳር፡ ትሕዝቶ ማህደረ-ሓሳብ፡ ኢንዴክስ መልእኽትታት፡ ክራይ ዋጋ፡ ልሙድ ምጥፋእ፡ ሰንሰለት ኦዲትን ኤክስፖርት JSON
- ጽኑዕ ባጀት፡ ሓደ ናይ ምዝውታር መርፍእ ኣብ 1200 ቶከንን 4000 ኤምኤስ ይሽፈን፤ ኣብ ግዜ ገደብ ዝኾነ ነገር ኣይዝውትን እዩ ከምኡ'ውን እቲ ናይ ምዝዋር ግዜ ገደብ ጥራይ እዩ ዚመዝገብ።

## ቀልጢፍካ ምጅማር

መትከል (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ወይ ድማ Marketplace -> Add Index -> Context Hub ብምጥቃም፤ ናይ ከባቢ ዳይሬክቶሪታትን.tgz ኣርካይቭን ምስ ዝምልከቶም ነገራት ውን ይድግፉ እዮም።
ነቲ ምንጪ ዳግመ-ምእታው ከይገበርካ ዳግማይ ምምላስ: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
ትእዛዛት፡ `/context-hub compact`፡ `/context-hub status`፡ `/context-hub review`፡ `/context-hub forget/supersede/audit/log/export`።

## ብቕዓታት

DeepSeek Harness ምስ ድጋፍ ጉምሩክ; Node.js/npm ንተቐማጢ; ናይ ከባቢ ቬክተር `cd embed && npm install --ignore-scripts` የድልዮ።

## ትሕዝቶ

- `parameters` / `output.schema` ኣብ ctx.tools.register ስታንዳርድ JSON Schema ክኸውን ኣለዎ (array `required: [...]`) ።
- ሙሉእ ሰነዳትን ዝርዝራትን ብቀሊል ቋንቋ ቻይንኛን እንግሊዝኛን ኣብ docs/ and docs/ i18n/ ይርከብ።

## ፍቃድ & ክሬዲት

ኣብ መዝገብ (repository) License ተመልከት፤ ኣብ npm ከም dsh-context-hub ተሓቲሙ ኣሎ።

---

ንዝያዳ ዝርዝር ሓበሬታ፡ ስክሪን ምስረታትን ምሉእ ሰነድን፡ ኣብ [ምሉእ ቀሊል ቻይንኛ README](../../../README.md)

