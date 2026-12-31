[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Birden bir DSH paketinde birleşdirmek, ýatda saklamak we düşünjeleri getirýän bir plugin: bir gezek sazlaň, gurluşyk ädimleri ýok we ýerli SQLite-de saklanýan maglumatlar bilen öýünde saf ESM JavaScript.

## Öňki aýratynlyklar

- Ýatlama: aýrylyşda/soñunda, häzirki nusga SQLite ýazylmazdan öň 5 sany siňis mejlisi geçýän guramaçylykly ýadylary çykarýar
- Ýatlatma: hybridi açar sözi + FTS5 üçlem netijesini synonim giňişleýin, meýdança möhümligi we wagt kemçiligi bilen, mümkin bolsa vektor meňzeşligi bilen birleşdirilen; indiki ädimde diňe referans hökmünde girizilýär
- Gaýd edilme siňiri: context_hub_probe testleri top-k hiti derejesi öz-özünden döredilen sorawlar bilen; context_hub _explain her bir madda üçin ballary bölekleýär
- Hökümdarlyk: sessiýa/proýekt/global dereje, TTL arhiwlenmesi, ýeterlik serişdäniň boşadylmagy we dawanyň deregine
- Kiçirmeklik: ýerli DSH kiçirmekligi gaýdalanýar; Kiçirgiçi bilen: köpräk gysgalamagy üýşürýär we gysgalamalary agtarylýan ýadylar hökmünde saklaýar
- Katlanan meýdança dikeltme: Katlanýan meýdançalary hem girdirmek bilen doly oturyşlyk ýazgysyny agtarýar we orjinal metini yzygiderli meýdança, jemleýji ýa-da yzly-yzyna açylýan görnüşi boýunça dikeldirýär
- Görkezmeler we barlag: kontekstli ýüz we umumy jetonlar, kompozitsiýa bölegi, çykyş rezerwi, suw belgisi, egri meýdançalar, soňky kompaktlaşmak, ýatyk kompozisiýasy, habar indeksi, bahaly egrilik, ýuwaşlyk bilen aýyrmak, barlag zynjyry we JSON eksporti
- Gaty byudjet: bir recall injection 1200 tokens we 4000 ms bilen çäklendirilýär; wagtdan geçmekde hiç zat injeksiýa edilmeýär we diňe ýada salynýan wagtdan geçilmegi niýetlenýär

## Tizden başlamak

Oýnaşdyr (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Ýa-da Marketplace -> Add Index -> Context Hub arkaly; lokal direktoriýalar we.tgz arşiwleri hem gollanýar.
&amp; quot; % s &amp;quot; faýly açylyp başarmady.
Buýruklar: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Çykgytlar

DeepSeek Harness paket bilen goldaýar; Node.js/npm gurulmak üçin; ýerli wektorlary `cd embed && npm install --ignore-scripts` talap edýär.

## Ýapyklamalar

- `parameters` / `output.schema` in ctx.tools.register must be standard JSON Schema (array `required: [...]`).
- Dokumantasiýa we aýratynlyklar doly görnüşi bilen sadalaşdyrylan hytaý we iňlis dilinde docs/ we docs/ i18n/ astynda elýeterli.

## Lisans we kreditler

Gör LICENSE; npm-de dsh-context-hub hökmünde çap edildi.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

