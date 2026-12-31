[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Nya siwo ƒo xlãe ƒe Dɔwɔƒe

Plugin ɖeka si hea nya, susu kple gɔmesesewo va ƒoe le DSH ƒe akpa ɖeka me: woada ESM JavaScript ɖe edzi zi ɖeka ko le host dzi eye wometsɔa nuŋlɔɖi aɖeke kpea eŋu o, eye wokpɔa nyatakakawo le SQLite me.

## Nɔnɔmeawo

- Ŋkuɖoɖo: le tɔtrɔ/nuwuwu la, nuɖoanyi si li fifia ɖea ŋkuɖoɖo siwo ŋu wowɔ ɖoɖo ɖo si toa dzidzenu 5 dzi hafi ŋlɔa wo ɖe SQLite me
- Ɖo ŋku edzi: nya vevi si wotsɔ do ƒome kple FTS5 trigram ƒe xexlẽdzesi kple ŋkɔ ɖeka ƒe kekeli, nu siwo woade dzesi le woƒe akpa dzi kple ɣeyiɣi ƒe kaklã, eye woate ŋu atsɔe akpe kple vector ƒe nɔnɔme; woagatsɔe ade afɔɖeɖe si kplɔe ɖo me abe nyatakaka ko ene
- Numekuku ƒe nɔnɔme: context_hub_probe test top-k hit rate kple self-generated queries; context_hub _explain na numekɔkɔwo le nu siwo me woƒo nu tsoe la dzi
- Dziɖuɖu: kpekpewo/dɔwo/xexea me katã ƒe akpa, TTL-a me nuŋɔŋlɔwo, ŋutetewo ɖeɖe ɖa kple nyaʋiʋliwo dzi ɖuɖu
- Compaction: zãa DSH ƒe compaction; kple compactor: hub eƒoa nu ƒu (en) eye wòdzraa nuƒowo ɖo abe ŋkuɖoɖo siwo ŋu woate ŋu adii le ene
- Xɔmegbɔdɔ ƒe gbugbɔɖoanyi: dia dɔwɔɣiwo katã ƒe nuŋlɔɖi siwo me xɔmegbɔgbɔ le hã, eye wògaɖoa ŋɔŋlɔ gbãtɔa ɖe ɖoɖo nu, kpukpui alo woʋuʋu
- Ŋkuléle ɖe nuwo ŋu kple wo ŋuti dzikpɔkpɔ: nu siwo me nyawo le kple esiwo katã me nyawo le, ale si wowɔe ƒe akpa vovovoawo, nu siwo wotsɔ wɔ numekuku, nu siwo dzi wokpɔa mɔ ɖo, nu siwo me wodzidze la, nu siwo woŋlɔ ɖi, nu siwo ŋu wotrɔ asi le nyitsɔ laa, nu siwo le susu me, nyatakakawo ƒe xexlẽdzesi, ga ƒe ɖoɖowɔɖi, nya siwo woagblẽ le ame ŋu o, nu siwo woadzra ɖo kple JSON
- Ga si woazã atsɔ akpɔ ga la dzi: woxe mɔ̃ ɖeka aɖe ƒe ɖoɖo ɖe ame ŋu be wòate ŋu axɔ token 1200 kple ms 4000; ne ɣeyiɣi vɔ̃ ɖo la, womegatsɔ naneke o eye nu si woŋlɔna koe nye gamea ƒe ɣeyiɣi vɔ̃

## Dze egɔme kaba

Ðoɖo (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Alo to Marketplace -> Add Index -> Context Hub dzi; woxɔa nutoa me dɔdzesiwo kple.tgz nuŋlɔɖigbalẽ siwo ŋu wotɔ asii hã.
Xlẽ nu tso eŋu ne ètrɔ asi le eƒe dzɔtsoƒe ŋu eye mègaɖo edzi ake o: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Sededewo: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Ele be woawɔ nu

DeepSeek Harness kple nuƒle ƒe kpekpeɖeŋu; Node.js/npm na ɖoɖowɔɖi; nutoa me vectors bia `cd embed && npm install --ignore-scripts`.

## Ŋɔŋlɔwo

- Ele be `parameters` / `output.schema` le ctx.tools.register nanye JSON Schema (array `required: [...]`).
- Agbalẽ siwo katã le agbalẽa me kple nya vevi siwo ku ɖe eŋu la le Eŋlisigbe kple Chinagbe me le docs/ kple docs/ i18n/ ƒe axawo.

## Mɔɖeɖe & Gaɖenɔnɔ

Kpɔ LICENSE le npm dzi abe dsh-context-hub.

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

