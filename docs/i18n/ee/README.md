[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Plugin ɖeka si hea compaction, memory kple nugɔmesesewo vɛ ɖekae le DSH bundle ɖeka me: woadzra ESM JavaScript dzadzɛ la ɖo zi ɖeka ko le amedzrodzeƒea dzi eye wometsɔa nuwo ƒoa ƒu o, eye wokpɔa nyatakakawo le SQLite me.

## Nɔnɔmeawo

- Ŋkuɖodzinya: le tɔtrɔ/nuwuɣi la, nuɖoanyi si li fifia ɖea ŋkuɖodzinyawo siwo me kɔ nyuie 5 tsoa eme hafi ŋlɔa wo ɖe SQLite
- Ɖo ŋku edzi: hybrid keyword + FTS5 trigram scoring kple synonym expansion, scope weighting kple time decay, eye woate ŋu atsɔ vector similarity akpee; woade eme le afɔɖeɖe si kplɔe ɖo me abe nuŋɔŋlɔ ko ene
- Exɔxɔ ƒe nɔnɔme: context_hub_probe test top-k hit rate kple self-generated queries; context_hub _explain na numekɔkɔwo le nu sia nu me
- Dziɖuɖu: kpekpewo/dɔwo/xexea me katã, TTL ƒe nuŋlɔɖikɔntabubu, ŋusẽ ɖeɖe ɖa kple nyaʋiʋliwo dzi ɖuɖu
- Compaction: zãa DSH ƒe compaction; kple compactor: hub eƒoa nu ƒu (en) eye wòdzraa nuƒowo ɖo abe ŋkuɖodzinu siwo ŋu woate ŋu adii le ene
- Folded-range restoration: dia session log blibo la me kple folded ranges, eye egadzɔa original text to seq range, summary alo reversible unfold
- Ŋkuléle ɖe nuwo ŋu kple wo me dzikpɔkpɔ: nu siwo le eme kple esiwo katã le eme, ale si wowɔe ƒe akpa vovovoawo, nu siwo wokpɔna la, tsiɖɔɖonuwo (watermark), nu siwo wotsɔ wɔ ɖoɖo be woaƒo ƒu (folded ranges), ale si wogbugbɔ ŋlɔe nyitsɔ laa (recent compaction), ale si woŋlɔa nyatakakawo (memory composition), nyatakakadzraɖoƒe (message index), ale si woazãe atsɔ adzra ɖo (cost curve), ale si woaɖe nyawo ɖa bɔbɔe (soft delete), ale si woawɔ numekuku (audit chain) kple ale si woaɖe JSON
- Gadzraɖowɔƒe sesẽ: woxe mɔ ɖe ŋkubiã ƒe ɖoɖo ɖeka ŋu le 1200 tokens kple 4000 ms dzi; ne ɣeyiɣi ɖoɖi la, womena naneke o eye ŋkubiã-ɣeyiɣi ɖoɖi koe woléa ŋku ɖe eŋu

## Dze egɔme kaba

Ðoɖo (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Alo to Marketplace -> Add Index -> Context Hub dzi; woxɔa nutoa me dɔdzesiwo kple.tgz nuŋlɔɖigbalẽ siwo ŋu wotrɔ asi le hã.
Xlẽ nu tso eŋu ne ètrɔ asi le eƒe dzɔtsoƒe ŋu eye mègaɖo edzi ake o: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Dɔdzikpɔlawo: `/context-hub compact`, `/context-hub status`, ZPT2Z, ZTT3Z.

## Ele be woawɔ nu

DeepSeek Harness kple bundle support; Node.js/npm na installation; local vectors hia `cd embed && npm install --ignore-scripts`.

## Ŋɔŋlɔwo

- Ele be `parameters` / `output.schema` le ctx.tools.register nanye JSON Schema (array `required: [...]`).
- Agbalẽ siwo katã le agbalẽa me kple nuŋɔŋlɔawo le Eʋegbe kple Chinagbe me le docs/ kple docs/ i18n/.

## Mɔɖeɖe & Gaɖenɔnɔ

Kpɔ LICENSE le npm dzi abe dsh-context-hub.

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

