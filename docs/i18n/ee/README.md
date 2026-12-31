[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Fefe ɖeka si nana be nuxexlẽ, ŋkuɖodzinya kple nugɔmesesewo nɔa ƒuƒoƒo me le DSH ƒe ɖoɖo ɖeka me: woɖoa zi ɖeka, ESM JavaScript dzadzɛ le host dzi eye womedzraa afɔ aɖeke o, eye woƒoa ga ɖe SQLite me.

## Nɔnɔmeawo

- Ŋkuɖodzia: le tɔtrɔ/nuwuwu me la, nuŋɔŋlɔ siwo ŋu ɖoɖowɔɖi ɖo la ɖea dzesi le nɔnɔme 5 me hafi woŋlɔna ɖe SQLite
- Ðo ŋku edzi be: hybrid keyword + FTS5 trigram score kple sinonim gbedede, nuŋububu ƒe agba ɖe ɖoɖowɔɖi dzi kple ɣeyiɣi ƒe gbegblẽ, si woatsɔe ade ha kple vector-sɔsrɔ̃; woade ŋgɔgbetɔa me abe reference ko ene
- Nuwɔwɔ ƒe nɔnɔme: context_hub_probe dzroa nu siwo me wòzãa eɖokui le; context_hub-explain naa dzesiwo ƒe mama ɖe akpa ɖesiaɖe dzi
- Dziɖuŋusẽ: kpekpe/tuɖoɖo/ xexeme ƒe ɖoɖowo, TTL-ŋlɔɖenuwo, ŋutetewo ɖeɖe ɖa kple dzrewɔwɔ ɖe teƒe
- Nubabla: ewɔa nu ɖe DSH ƒe nubabla si nye nubabla la ŋu; ne nubabla le nubabla me la, eƒoa nu tso nubabla aɖe ŋu (eƒo nu tso eŋu kpuie) eye wòdzraa eƒe akpa aɖewo ɖi abe ŋkuɖodzinya siwo woate ŋu adii ene
- Tɔtrɔ ɖe nu siwo le nu si me wòto la ŋu: Edzroa session bliboa ƒe nuŋlɔɖiwo katã, eye wòtsɔa nu siwo le eme la hã ɖoa teƒe si woŋlɔa nyaawo le le nu siwo le wo si, esiwo le nu siwo me wotrɔ asi le kple esiwo le nu si le eme la me
- Ŋutinya kple numekuku: nuŋɔŋlɔ ƒe teƒe kple numekɔkɔwo katã, nuŋɔŋlɔa ƒe mama, emetsonu ƒe dzedzeme, tsiɖitsiɖi, nuŋudzɔdzɔwo, nuŋgɔyiyi si wowɔ nyitsɔ laa, ŋkuɖodzikpɔ ƒe nuŋɔŋlɔ, gbedasia ƒe nudidi, gazazã ƒe alilĩkpo, nugbugbɔkpɔa ƒe kadodo, numekuku ƒe kadodo kple JSON dumeɖeɖe
- Ga si me womezãa ga o: woɖea mɔ na nuɖusi ɖeka aɖe si nye be wòaxɔ dzesi 1200 kple 4000 ms; womena naneke le ɣeyiɣi si dzi woxɔna la dzi o eye woŋlɔa nuɖusi siwo dzi woxɔa ga ɖo ko.

## Dze egɔme kaba

Instal (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Alo to Marketplace -> Add Index -> Context Hub dzi; woléa ŋku ɖe agbalẽ siwo le afi ma kple.tgz-ʋɔnuawo si me nu siwo ŋu wotsi tre ɖo hã ŋu.
Tɔ asi nu le editeding megbe: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Dɔdeasiwo: `/context-hub compact`, `/context-hub status`, ZTF2Z, `/context-hub forget/supersede/audit/log/export`.

## Ele be woawɔ nu

DeepSeek Harness si kpe ɖe nuƒoƒo ŋu; Node.js/npm hena ɖoɖowɔɖi; teƒewo ƒe ʋukulawo hiã `cd embed && npm install --ignore-scripts`.

## Ŋɔŋlɔwo

- `parameters` / `output.schema` le ctx.tools.register me la, ele be wòanye JSON Schema (dzraɖo si nye `required: [...]`) ƒe ɖoɖo.
- Agbalẽ siwo katã le eme kple takpekpea ƒe mɔfiamewo le Kineigbe Gbegɔmeɖeɖe Kple Eŋlisigbe Glegbee me le docs/ kple docs/i18n/ te.

## Mɔɖeɖe & Gaɖenɔnɔ

Kpɔ LISENSE le agbalẽdzraɖoƒe; wota ɖe npm dzi abe dsh-context-hub ene.

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

