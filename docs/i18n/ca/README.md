[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un complement que reuneix compactació, memòria i informació en un sol paquet de DSH: instal·lar una vegada, JavaScript ESM pur a l'host sense cap pas de construcció i dades emmagatzemades en SQLite local.

## Característiques

- Memòria: a la volta / final, el model actual extreu memòries estructurades que passen 5 criteris de qualitat abans d'escriure a SQLite
- Recorda: paraula clau híbrida + puntuació de trigrames FTS5 amb expansió sinònima, ponderació d'abast i degradació temporal, combinat opcionalment amb similitud vectorial; injectat en el següent pas només com a referència
- Qualitat de la recuperació: context_hub_probe testa el percentatge d'exactitud top-k amb consultes autogenerades; context_ hub_explain dóna desglossacions de puntuació per element
- Governança: sessió/projecte/niveis globals, arxiu TTL, desallotjament de capacitat i substitució de conflictes
- Compactació: reutilitza la compactació nativa de DSH; amb el compactador: el nucli es envolta resumint i emmagatzema els resums com a memòries que es poden buscar
- Restauració per rang plegat: cerca el registre de sessió complet incloent rangs plegats, i restaura el text original per rang seq, resum o desdoblament reversible
- Informació i auditoria: tokens de superfície i total del context, desglossat per composició, reserva d'entrada, marca d'aigua, rangs doblats, compactació recent, composició de memòria, índex de missatges, corba de costos, supressió suau, cadena d'auditoria i exportació JSON
- pressupost dur: una injecció única de recall està limitada a 1200 tokens i 4000 ms; en el timeout no s'injecta res i només es registra el recall-timeout

## Un començament ràpid

Instal·lar (npm, feixeta delgada): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O a través de Marketplace -> Add Index -> Context Hub; també es donen suport directoris locals i arxius.tgz amb dependències.
Recàrrega després d'editar la font sense reinstal·lar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comandes: `/context-hub compact`, `/context-hub status`, ZMP2Z, ZPP3Z.

## Requisits

DeepSeek Harness amb suport de paquets; Node.js/npm per a la instal·lació; els vectors locals requereixen `cd embed && npm install --ignore-scripts`.

## Notes

- `parameters` / `output.schema` en ctx.tools.register ha de ser l'esquema JSON estàndard (array `required: [...]`).
- La documentació i les especificacions completes estan disponibles en xinès simplificat i anglès sota docs/ and docs/ i18n/.

## Licència i crèdits

Vegeu LICENCIA en el repositori; publicat a npm com dsh-context-hub.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

