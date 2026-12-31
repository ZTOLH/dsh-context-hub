[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Centre de context

Un connector que reuneix compactació, memòria i coneixements en un únic paquet DSH: instal·leu una vegada, JavaScript ESM pur a l'amfitrió sense cap pas de creació i dades emmagatzemades a SQLite local.

## Característiques

- Memòria: al torn/final, el model actual extreu memòries estructurades que superen 5 criteris de qualitat abans de ser escrites a SQLite
- Recorda: paraula clau híbrida + puntuació de trigrama FTS5 amb ampliació de sinònims, ponderació de l'abast i decadència temporal, combinada opcionalment amb semblança vectorial; s'injecta al següent pas només com a referència
- Qualitat de la recuperació: context_hub_probe prova el percentatge d'èxits k superior amb consultes autogenerades; context_hub_explain ofereix desglossaments de la puntuació per element
- Governança: nivells de sessió/projecte/globals, arxiu de TTL, desallotjament de capacitat i conflicte
- Compactació: reutilitza la compactació DSH nativa; amb compactador: concentrador que embolcalla summarize() i emmagatzema resums com a memòries cercables
- Restauració de l'interval plegat: cerca el registre complet de la sessió, inclosos els intervals plegats, i restaura el text original per interval de seqüències, resum o desplegament reversible
- Estadístiques i auditoria: superfície de context i fitxes totals, desglossament de la composició, reserva de sortida, filigrana, rangs plegats, compactació recent, composició de memòria, índex de missatges, corba de costos, supressió suau, cadena d'auditoria i exportació JSON
- Pressupost dur: una única injecció de recuperació té un límit de 1200 fitxes i 4000 ms; en el temps d'espera no s'injecta res i només es registra el temps d'espera de recuperació

## Un començament ràpid

Instal·lació (npm, paquet prim): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O mitjançant Marketplace -> Afegeix índex -> Context Hub; També s'admeten directoris locals i arxius.tgz amb dependències.
Torneu a carregar després d'editar la font sense tornar a instal·lar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Ordres: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Requisits

Arnès DeepSeek amb suport de paquets; Node.js/npm per a la instal·lació; els vectors locals requereixen `cd embed && npm install --ignore-scripts`.

## Notes

- `parameters` / `output.schema` a ctx.tools.register ha de ser un esquema JSON estàndard (matriu `required: [...]`).
- La documentació i les especificacions completes estan disponibles en xinès simplificat i anglès a docs/ i docs/i18n/.

## Licència i crèdits

Vegeu LLICÈNCIA al repositori; publicat a npm com a dsh-context-hub.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

