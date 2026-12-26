<div align="center">

<a href="https://calcbasis.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark-on-ink.svg">
    <img src="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark.svg" alt="CalcBasis" width="300">
  </picture>
</a>

### Des calculs d’ingénierie dont un agent IA peut montrer le détail.

**[English](https://github.com/CalcBasis) · [简体中文](https://github.com/CalcBasis/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/CalcBasis/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/CalcBasis/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/CalcBasis/.github/blob/main/profile/README.de.md) · [Français](https://github.com/CalcBasis/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/CalcBasis/.github/blob/main/profile/README.es.md)**

[![MCP Checkup](https://mcpcheckup.com/badge/calcbasis/mcp.svg)](https://mcpcheckup.com/check/calcbasis/mcp)
[![Glama](https://glama.ai/mcp/servers/CalcBasis/calcbasis/badge)](https://glama.ai/mcp/servers/CalcBasis/calcbasis)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/CalcBasis/calcbasis/blob/main/LICENSE)

</div>

> [!TIP]
> **Bêta publique : gratuite, sans inscription.** Ajoutez une adresse à votre agent IA et il pourra rechercher, décrire et exécuter chaque calcul :
>
> ```text
> https://mcp.calcbasis.com/mcp
> ```
>
> Dans Claude Code :
>
> ```bash
> claude mcp add --transport http calcbasis https://mcp.calcbasis.com/mcp
> ```
>
> Autres clients et limites de la bêta : [démarrage rapide](https://github.com/CalcBasis/calcbasis/blob/main/docs/quickstart.md).

## Ce que nous construisons

CalcBasis est un moteur de calcul d’ingénierie open source doté d’un serveur [MCP](https://modelcontextprotocol.io). Au lieu de deviner une formule, l’agent appelle une méthode vérifiée et reçoit les unités, les formules utilisées, une source citée, un contrôle de validité et une empreinte reproductible : un ingénieur peut vérifier chaque chiffre.

## Ce qui est couvert

Plus de 5 000 calculs au catalogue (décembre 2026) ; d’autres s’ajoutent dès qu’ils passent leurs cas de vérification.

| Domaine | Open source | Service hébergé |
| --- | ---: | ---: |
| ⚙️ **Machines et fabrication** : boulons, soudures, éléments de machines, hydraulique, usinage, grues, convoyeurs | 1014 | 245 |
| 🛢️ **Tuyauterie, appareils et machines tournantes** : tuyauterie, appareils à pression, échangeurs, réservoirs, pompes, ventilateurs, compresseurs | 706 | 81 |
| 🔥 **Procédés et thermique** : séparateurs, réacteurs, évaporation, séchage, transfert de chaleur, climatisation | 476 | 42 |
| 🏗️ **Structures et charges** : vent, neige et séisme, acier, aluminium, béton, fondations | 2181 | 307 |

Méthodes issues de l’AISC 360, de l’EN 1993, de la GB 50017, de l’ASME B31.3, de l’ASME VIII, des GB/T 150 et GB/T 151, de l’API 520, de la VDI 2230, de l’IIW, de l’ASCE 7 et d’autres, toujours citées, jamais recopiées.

## Aidez-nous à trouver les erreurs

Lancez un calcul dont vous connaissez déjà la réponse : un exemple de manuel, votre propre tableur, un projet terminé. Si le résultat ne correspond pas, ou si le calcul qu’il vous faut manque, dites-le-nous. Il n’est pas nécessaire d’être sûr.

- **Sur GitHub :** [ouvrez une issue](https://github.com/CalcBasis/calcbasis/issues/new/choose).
- **Depuis votre agent :** dites « Ce résultat semble faux. Signale-le à CalcBasis. » Aucun compte GitHub n’est nécessaire.
- **Ensuite :** nous comparons le signalement à la source. Une erreur confirmée est corrigée et inscrite dans les [errata publics](https://calcbasis.com/errata/), avec votre nom si vous le souhaitez.

## Pourquoi lui faire confiance

- **Unités obligatoires.** Une donnée dimensionnée sans unité est refusée, jamais devinée.
- **Contrôles de validité.** Chaque méthode indique son domaine d’application ; les données hors domaine sont refusées ou signalées.
- **Sources citées.** Chaque résultat indique l’article de norme ou la publication dont il provient.
- **Cas de vérification.** Plus de 30 000 cas (exemples publiés, calculs manuels, cas limites et de refus) tournent en CI.
- **Versionné et reproductible.** Chaque résultat porte la version du calcul et un `result_hash` ; la CI refuse un calcul modifié sans nouvelle version.
- **Errata publics.** Chaque modification et chaque erreur confirmée sont consignées publiquement, avec leur effet sur les résultats.

## Open core

- Le moteur et ses calculs sont sous licence **AGPL-3.0**. L’auto-hébergement est gratuit, pour toujours.
- Le service hébergé est gratuit pendant la bêta ; ensuite, un quota gratuit généreux par compte, puis une facturation à l’usage au-delà.
- Quelques calculs avancés ne sont proposés que dans le service hébergé, et affichent eux aussi leurs formules et leurs sources.

## Liens

- Site web: [calcbasis.com](https://calcbasis.com)
- Parcourir les calculs: [calcbasis.com/calculations](https://calcbasis.com/calculations/)
- Dépôt principal: [CalcBasis/calcbasis](https://github.com/CalcBasis/calcbasis)
- Point d’accès MCP: `https://mcp.calcbasis.com/mcp`

---

<sub>Les résultats sont fournis à titre indicatif et doivent être vérifiés par un ingénieur qualifié. CalcBasis ne fournit aucune certification ni validation d’ingénierie.</sub>
