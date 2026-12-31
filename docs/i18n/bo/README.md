[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub Context Hub

སྦྲེལ་མཐུད་གཅིག་གིས་སྡེབ་སྦྱོར་དང་དྲན་གསོའི་ནུས་པ་དང་ཤེས་བྱ་རྣམས་ DSH བུམ་བུར་མཉམ་འཇོག་བྱེད་ཐུབ། ཨང་རིམ་སྒྲིག་མ་བྱས་པའི་ཧོསཊི་ཐོག་གི་ ESM JavaScript ཡོངས་སུ་བསྐྲུན་ནས་གནས་ཡུལ་ SQLite ནང་ཡིག་ཆ་གསོག་འཇོག་བྱེད།

## ཁྱད་ཆོས་

- དྲན་གསོ། ཐར་/མཇུག་གི་དུས་སུ། ད་ལྟའི་དཔེ་མཚོན་གྱིས་ SQLite ནང་བཀོད་མ་ཟིན་གོང་དུ་ཚད་ལྡན་གྱི་ཚད་གཞི་ ༥ མཐར་འཁྱོལ་བའི་རྣམ་པ་ཅན་གྱི་དྲན་གསོའི་ཆ་ཤས་ཕྱིར་བཏོན་བྱེད།
- དྲན་གསོ། སྐྱེ་ལྡན་ཚིག་མཛོད་ + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; injected into the next step as reference only
- བསྐྱར་ལེན་གྱི་རྣམ་པ་: context_hub_probe གྱིས་ཚོད་ལྟ་བྱེད་སྟངས། self-generated queries དང་ top-k hit rate; contex_hub_explain གྱིས་དངོས་པོ་རེ་རེ་བཞིན་ score breakdowns སྟོན་ཐུབ།
- སྲིད་སྐྱོང་བྱེད་ཐབས། session/project/global tiers,TTL archive,capacity eviction and conflict supersede
- Compaction: native DSH compaction སླར་ཡང་བེད་སྤྱོད་བྱེད། compactor: hub it wraps summarize (() and stores summaries as searchable memories
- བསྡུས་ཚད་སླར་གསོ།: བསྡུ་ཚད་ཚང་མ་རྩིས་ཏེ་ session log ཡོངས་ལ་འཚོལ་ཞིབ་བྱེད་པ་དང་ཐོག་མའི་ཡིག་ཆ་དེ་ seq range, summary or reversible unfold ཐོག་སླར་གསོ།
- མཐོང་སྣང་དང་ཞིབ་དཔྱོད་: གནས་སྟངས་ཀྱི་དབྱིབས་དང་ཆ་མཉམ་གྱི་རྟགས་མཚན་དང་། རིགས་དབྱེ་སྒྲིག་པ། ཐོན་རིམ་སྲུང་སྐྱོབ། ཆུ་རྟགས། སྦྲེལ་ཚད་ལྡབ་པ། ཉེ་ཆར་སྦྱར་ཐབས། དྲན་གསོའི་རིགས་དབྱེ། བརྡ་འཕྲིན་ཐོ་ཡིག ཟད་འགྲོ་སྒོར་ཐིག་། འཇམ་ཏོང་གི་སུབ་ཐབས། བསྐྱར་ཞིབ་ཐོ་བཀོད་དང་ JSON ཕྱིར་ཐོན་
- Hard budget: recall injection གཅིག་པུ་ནང་ token ༡༢༠༠ དང་ ms ༤༠༠༠ ཙམ་འཇོག་ཐུབ། timeout ཐོག་གང་ཡང་བླུགས་མི་ཆོག recall-timeout རྐྱངམ་གཅིག་རྩིས་རྒྱག་བྱེད།

## མྱུར་དུ་འགོ་འཛུགས་

བསྡུས་ (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ཡང་ན་ Marketplace -> Add Index -> Context Hubབརྒྱུད་ནས། ས་གནས་ཀྱི་ཡིག་སྣོད་དང་.tgz ཡིག་ཚགས་སོགས་ལ་རྒྱབ་སྐྱོར་ཡོད།
བསྐྱར་དུ་གཞི་བཙུགས་མ་བྱས་པར་འབྱུང་ཁུངས་སྒྲིག་འཇུག་བྱས་རྗེས་བསྐྱར་སྣོན་བྱེད།: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
བཀའ་བཀོད། `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## དགོས་མཁོ་

DeepSeek Harness འབྲེལ་བའི་རྒྱབ་སྐྱོར་དང་ Node.js/npm གཞི་བཙུགས་ཀྱི་དོན་ལུ་ ས་གནས་ཀྱི་བེ་ཀཊར་ལུ་ `cd embed && npm install --ignore-scripts` དགོཔ་ཨིན།

## གྲོས་ཆོད།

- ctx.tools.register ནང་གི་ `parameters` / `output.schema` ནི་ཚད་ལྡན་ JSON Schema (array `required: [...]`) ཞིག་ཡིན་དགོས།
- ཤོག་ངོས་དང་པོ་ནས་ཡིག་སྣོད་ཆ་ཚང་དང་། གསལ་བཀོད་གསལ་བསྒྲགས། རྒྱ་ཡིག་དྭངས་མ་དང་། དབྱིན་སྐད་བཅས་ནང་ docs/ དང་ docs/ i18n/ ནང་གཟིགས་ཐུབ།

## ལག་ཁྱེར་དང་ཁེ་དོན།

སྦྲེལ་ཁང་གི་ LICENSE མཐོང་། npm ནང་ dsh-context-hub ཞེས་པར་བསྐྲུན་ཡོད།

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

