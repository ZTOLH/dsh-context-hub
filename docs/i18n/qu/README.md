[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Huk pluginqa huk pachamanmi junt'akun, memoriawan yuyaykunatapas huk DSH paktapi: uj kuti instalarina, purita ESM JavaScript host-pi mana imamantapas hap'iyninchu, hinaspa SQLite nisqapi ima ima ima.

## Imaynatan

- Memory: kay modeloqa, tukukuyninpi / tukuyninpi, SQLite nisqaman qillqasqaña 5 allin yuyayniyoq kaqmanta yachanapaq hukchasqa memoriakunata ch'ichichin
- Yuyariy: hibrid keyword + FTS5 trigram punctuation, sinonim extension, scope weighting, time decay, optionally combined with vector similarity; next step injected as reference only
- Qhapaqchasqa: context_hub_probe testes top-k hit rate with self-generated queries; context_hub _ explain nisqaqa sapa punktu p'anqa
- Governance: sesion/proyecto/nivel global, TTL archivado, capacidad desalojacion y conflicto suplantamiento
- Compaction: native DSH compaction-ta kutichin; compactor: hubwanmi q'ichwapun summary (sumajllapi)
- Runasimipi k'anchachisqa: junt'aqkuna qhichwapi rikusqan, ch'uqipi rikusqanku
- Qawasqanchikwan rikurayay: contexto, junt'a kaq markakuna, qhichwa kaqmanta, qhichwamanta, qucha kaqmanta, ch'aqwa kaqmanta (watermark), qhichwa simipi, qhichwata (folded range), qhipa qhichwaynin, hukchasqa kaymanta, hukchasqa kachayta, hukchasqa kaqmanta, hukchaqmanta, hukchakunapaq, hukchakunata, hukchata, hukchatan, hukchananpaq, hukchatas, hukchantin, hukchanta, hukchamanta, hukchataq.
- Runakunaqa, chaymantaqa, mana allinchu kanku.

## Imaynatataq qallariy

Installacion (npm, slim bundle): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Otaq Marketplace -> Add Index -> Context Hub; local directories,.tgz archivos de dependencias nisqaqa hukchasqa.
Q'ipayuq: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Kamachina: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Imaynanchus

DeepSeek Harness nisqawan, node.js/npm nisqawan; local vectors nisqaqa `cd embed && npm install --ignore-scripts` nisqawan.

## Qelqasqa

- `parameters` / `output.schema` ctx.tools.register nisqapiqa, JSON Schema (array `required: [...]`) nisqata ruwanku.
- Llapallan documentakuna, imapas qhelqasqa kanku, chaymantaqa ch'inchayllapi, ingléspi ima.

## Licenciakuna & Creditos

Commons katt'ana uñnaqa Licencia (Licencia) nisqaqa multimidya kapuyninkunayuqmi kay hawa:

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

