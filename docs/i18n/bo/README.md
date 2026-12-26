[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

ཌི་ཨེམ་ཨེསི་ (DSH) ནང་སྦྲེལ་བྱེད་སྟངས་དང་། དྲན་ཐོ། དང་རིག་པ་གཅིག་ཏུ་འདུས་པའི་སྣུམ་སྒྲིག: ཨེསི་ཨེསི་ (ESM) JavaScript ཐད་ཀར་བཙུགས་པ། སྒྲིག་འཇུག་བྱས་མེད་པ། གནས་སྐབས་ཀྱི་ SQLite ནང་བསྐྱུར་བའི་གནས་ཚུལ།

## ཁྱད་ཆོས་

- དྲན་ཐོ།:དུས་འཁོར་/མཇུག་ཏུ་ད་ལྟའི་དཔེ་ཁྲིད། SQLite ལ་བྲིས་པའི་སྔོན་དུ་གཤིས་སྒྲིག་གི་དྲན་ཐོའི་ཚད་གཞི་ ༥ ཙམ་བརྒལ་བའི་རྣམ་གཞག་བཏོན་དགོས།
- དྲན་གསོ།: hybrid keyword + FTS5 trigram scoring with synonym expansion, scope weighting and time decay, optionally combined with vector similarity; next step injected as reference only
- བསྐྱར་ཞིབ་གི་ཁྱད་ཆོས། context_hub_probe གིས་རང་ལུས་ཀྱིས་བཀོད་པའི་དྲི་བ་དང་འབྲེལ་བའི་ཐོག་ k ཀྱི་ཐེག་ཚད་བརྟག་དཔྱད་བྱེད། context_hub _ explain སྒྲིག་འཇུག་བྱས་ཚད། ནང་དོན་རེ་གྱི་གྲུབ་འབྲས་བགྲོད་རྟགས་ཐིག་བཤད་པ་ཡོད།
- གཞུང་སྐྱོང་:ཚོགས་ཆེན་/ལས་འགུལ་/འཛམ་གླིང་གི་གནས་ཚད་དང་། TTL ཡིག་སྣོད་བྱེད་པ། ཕྱིར་འབུད་དང་འཁྲུག་རྩོད་སེལ་ཐབས་
- Compaction: native DSH compaction སླར་ཡང་ལག་ལེན་འཐབ་། compactor: hub གྱིས་ཁོར་ཡུག་བཀབ་པ་དང་ཡིག་འབྲུ་ཚུ་འཚོལ་ཐུབ་པའི་དྲན་རྟེན་གྱི་ཚུལ་དུ་བརྐོ་བ།
- ཕབ་པའི་དབྱེ་མཚམས་སླར་གསོ་: ཕབ་པའི་ཐིག་ཚད་རྩིས་ཏེ་དུས་རྒྱུན་གྱི་ཡིག་ཆ་ཆ་ཚང་འཚོལ་བ། དང་དཔར་གཞི་ཡི་གེ་དེ་ sequence range, summary or reversible unfold ཀྱིས་སླར་གསོ་བྱེད།
- མཐོང་སྣང་དང་དཔྱད་པ།: context surface and total tokens, composition breakdown, output reserve, watermark, folded ranges, recent compaction, memory composition, message index, cost curve, soft delete, audit chain and JSON export
- དངུལ་རྐྱང་གི་དངུལ་ཁྲ། དྲན་གསོའི་གློག་རྫས་གཅིག་པུ་ 1200 དང་ 4000 ms ལུ་བཀག་དགོས། དུས་ཡུན་རིང་ལ་གང་ཡང་མ་བཙུགས་པར་དྲན་གསོའི་དུས་ཚོད་མཐའ་མཚམས་རྐྱངམ་གཅིག་བཀོད་ཡོད།

## མྱུར་དུ་འགོ་འཛུགས་

མཐུད་རྒྱག་ (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
ཡང་ན་ Marketplace -> Add Index -> Context Hub གྱི་བརྒྱུད་ནས། ས་གནས་ཡིག་ཆ། དང་.tgz ཡིག་སྣོད་དང་འབྲེལ་བ་ཡོད་པའི་ཆ་ཤས་ཀྱང་ རྒྱབ་སྐྱོར་བྱེད།
བསྐྱར་སྒྲིག གསར་འགོད་བཏང་བའི་རྗེས་འཇུག་འབྱུང་ཁུངས་སླར་མ་བཙུགས་པ། `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
བཀའ་སློབ།: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZTp3Z

## དགོས་མཁོ་

DeepSeek Harness སྒྲིག་འཇུག་བྱས་ཚད། ཐེངས་ 1 ལས་ཉུང་བ། ཐོན་རིམ་ 5.7.1 ནང་དུ་ཚོད་ལྟ་བྱས་ཟིན། ཟླ 6 སྔོན་ལ་གསར་བཅོས་བྱས།

## གྲོས་ཆོད།

- ctx.tools.register ནང་ `parameters` / `output.schema` ནི་ JSON Schema (array `required: [...]`) ཞིག་ཡིན་དགོས།
- ཡིག་ཆ་ཆ་ཚང་དང་འགྲེལ་བཤད་རྣམས་རྒྱ་ནག་གི་ཡིག་ཆའི་ནང་། དབྱིན་ཇིའི་ཡིག་ཆའི་འོག་མ:docs/ དང་ docs/i18n/ ནང་འཁོད་དོན།

## ལག་ཁྱེར་དང་ཁེ་དོན།

ལི་སེན་སི་ (License) ནང་དུ་གཟིགས་དང་། npm ནང་ dsh-context-hub ཞེས་གསལ་བསྒྲགས།

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

