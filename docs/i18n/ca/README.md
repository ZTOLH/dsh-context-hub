[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub ⁇ Context Hub

Un plugin que reuneix compactació, memòria i informació en un únic bundle DSH: instal·lar-se una vegada, JavaScript ESM pur en l'host sense pas de construcció i dades emmagatzemades en SQLite local.

## Característiques

- Memòria: a la curva/fin, el model actual extraeix memòries estructurades que superen 5 criteris de qualitat abans d'escrire a SQLite
- Recorda: paraula clau híbrida + puntuació de trigram FTS5 amb expansió sinònima, ponderació d'àmbit i decadència temporal, opcionalment combinada amb similitud vectorial; inyecta en el següent pas només com a referència
- Qualitat de recuperació: context_hub_probe testeix la taxa d'impacte superior amb consultes auto-generades; context_hub _explain dóna descomposicions de puntuacions per element
- Governança: sessions/projectos/niveis globals, arxivació de TTL, desalojació de capacitat i substitució dels conflictes
- Compactació: reutilitza compactació DSH nativa; amb compactador: hub envolta resumir() i almacena resums com a memòries buscables
- Restauració de rang pliat: busca el registre complet de les sessions, incloent els rangs pliats, i restaura el text original per rang seq, resum o desdoblament reversible
- Enseigements i auditoria: superfície de context i tokens totals, descomposició de la composició, reserva d'èxit, marca d'aigua, àmbits doblats, compactació recent, composició de memòria, index de missatges, curva de cost, eliminació suau, cadena d'auditoria i exportació de JSON
- Presupuestari difícil: una injecció de recordatge única està limitada a 1200 tokens i 4000 ms; en temps de suspensió no es va injectar res i només s'ha registrat el recordatge de la suspensió

## Un començament ràpid

Installació (npm, paquete de gran massa): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
O a través de Marketplace -> Add Index -> Context Hub; també es suporten directories locals i arxius.tgz amb dependències.
Recarrega després de editar font sense reinstal·lar: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Comando: `/context-hub compact`, `/context-hub status`, ZTF2Z, ZFT3Z.

## Requisits

DeepSeek Harness amb suport de bundle; Node.js/npm per a la instal·lació; vectors locals requereixen `cd embed && npm install --ignore-scripts`.

## Notes

- `parameters` / `output.schema` en ctx.tools.register ha de ser JSON Schema estàndard (array `required: [...]`).
- La documentació completa i les especificacions estan disponibles en xinès simplificat i anglès sota docts/ i docs/i18n/.

## Licència i crèdits

Vegeu LICENCE en el repositori; publicat a npm com dsh-context-hub.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

