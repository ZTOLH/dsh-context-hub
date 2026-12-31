[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Hub de context

Un plugin que unifica compactació, memòria i insights en un sol paquet DSH: instal·la una vegada, JavaScript pur ESM al servidor sense pas de compilació, i dades emmagatzemades en SQLite local.

## Característiques

- Memòria: en cada torn o final, el model actual extrau memòries estructurades que passen 5 criteris de qualitat abans d'entrar a SQLite
- Recollida: puntuació híbrida amb claus i FTS5 amb trigrams, amb ampliació de sinònims, ponderació de scope i descompte temporal, opcionalment combinada amb similaritat vectorial; injectada com a referència només al pas següent
- Qualitat de recuperació: context_hub_probe prova la taxa d'impacte top-k amb consultes generades per l'usuari; context_hub_explain dona descomposició de puntuacions per element
- Govern: nivells de sessió/projecte/global, arxivat amb TTL, evicció de capacitat i resolució de conflictes tenen prioritat
- Compacació: reutilitza la compacació nativa DSH; amb compactor: hub envolta summarize() i emmagatzema resummes com a memòries cercables
- Restauració de rangs recollits: realitza cerca al registre complet de sessió inclòs rangs recollits, i restaura el text original per rang seq, resum o desplegament reversible
- Insights i auditoria: superfície de context i tokens totals, descomposició de composició, reserva d'output, watermark, rangs recollits, compactació recent, composició de memòria, índex de missatge, curva de cost, eliminació suau, cadena d'auditoria i exportació en JSON
- Budget rígida: una injecció de recuperació es limita a 1200 tokens i 4000 ms; en temps de timeout no es fa cap injecció i només es registra el timeout de recuperació

## Un començament ràpid

Instal·lació (npm, paquet reduït): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O via Marketplace -> Afegir Índex -> Context Hub; es poden també utilitzar directoris locals i arxius.tgz amb dependències.
Recàrrega després d'editar la font sense reinstal·lar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comandes: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Requisits

DeepSeek Harness amb suport de paquets; Node.js/npm per instal·lació; vectors locals requereixen `cd embed && npm install --ignore-scripts`

## Notes

- `parameters` / `output.schema` dins ctx.tools.register han de seguir el format JSON estàndard (array `required: [...]`)
- La documentació completa i les especificacions estan disponibles en xinès simplificat i anglès a docs/ i docs/i18n/.

## Licència i crèdits

Vegeu LICENSE al repositori; publicat a npm com a dsh-context-hub.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

