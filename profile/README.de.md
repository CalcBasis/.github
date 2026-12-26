<div align="center">

<a href="https://calcbasis.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark-on-ink.svg">
    <img src="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark.svg" alt="CalcBasis" width="300">
  </picture>
</a>

### Ingenieurberechnungen, deren Rechenweg ein KI-Agent offenlegen kann.

**[English](https://github.com/CalcBasis) · [简体中文](https://github.com/CalcBasis/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/CalcBasis/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/CalcBasis/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/CalcBasis/.github/blob/main/profile/README.de.md) · [Français](https://github.com/CalcBasis/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/CalcBasis/.github/blob/main/profile/README.es.md)**

[![MCP Checkup](https://mcpcheckup.com/badge/calcbasis/mcp.svg)](https://mcpcheckup.com/check/calcbasis/mcp)
[![Glama](https://glama.ai/mcp/servers/CalcBasis/calcbasis/badge)](https://glama.ai/mcp/servers/CalcBasis/calcbasis)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/CalcBasis/calcbasis/blob/main/LICENSE)

</div>

> [!TIP]
> **Öffentliche Beta: kostenlos, ohne Anmeldung.** Eine Adresse in Ihrem KI-Agenten genügt, und er kann jede Berechnung suchen, beschreiben und ausführen:
>
> ```text
> https://mcp.calcbasis.com/mcp
> ```
>
> In Claude Code:
>
> ```bash
> claude mcp add --transport http calcbasis https://mcp.calcbasis.com/mcp
> ```
>
> Andere Clients und die Grenzen der Beta: [Schnellstart](https://github.com/CalcBasis/calcbasis/blob/main/docs/quickstart.md).

## Was wir bauen

CalcBasis ist eine quelloffene Rechen-Engine für das Ingenieurwesen mit einem [MCP](https://modelcontextprotocol.io)-Server. Agenten rufen ein geprüftes Verfahren auf, statt eine Formel zu raten, und erhalten Einheiten, die verwendeten Formeln, eine zitierte Quelle, eine Gültigkeitsprüfung und einen reproduzierbaren Hash zurück. So kann ein Ingenieur jede Zahl nachprüfen.

## Was abgedeckt ist

Mehr als 5.000 Berechnungen im Katalog (Dezember 2026); weitere kommen hinzu, sobald sie ihre Prüffälle bestehen.

| Bereich | Open Source | Gehosteter Dienst |
| --- | ---: | ---: |
| ⚙️ **Maschinen und Fertigung**: Schrauben, Schweißnähte, Maschinenelemente, Hydraulik, Zerspanung, Krane, Förderer | 1014 | 245 |
| 🛢️ **Rohrleitungen, Behälter und Strömungsmaschinen**: Rohrleitungen, Druckbehälter, Wärmeübertrager, Tanks, Pumpen, Ventilatoren, Verdichter | 706 | 81 |
| 🔥 **Verfahrenstechnik und Wärme**: Abscheider, Reaktoren, Verdampfung, Trocknung, Wärmeübertragung, Klimatechnik | 476 | 42 |
| 🏗️ **Tragwerke und Lasten**: Wind-, Schnee- und Erdbebenlasten, Stahl, Aluminium, Beton, Gründungen | 2181 | 307 |

Verfahren aus AISC 360, EN 1993, GB 50017, ASME B31.3, ASME VIII, GB/T 150, GB/T 151, API 520, VDI 2230, IIW, ASCE 7 und weiteren, jeweils zitiert, nie kopiert.

## Helfen Sie uns, Fehler zu finden

Rechnen Sie etwas nach, dessen Ergebnis Sie schon kennen: ein Lehrbuchbeispiel, Ihre eigene Tabelle, ein abgeschlossenes Projekt. Wenn das Ergebnis nicht passt oder eine Berechnung fehlt, sagen Sie es uns. Sie müssen sich nicht sicher sein.

- **Auf GitHub:** [Issue anlegen](https://github.com/CalcBasis/calcbasis/issues/new/choose).
- **Über Ihren Agenten:** Sagen Sie: „Das Ergebnis sieht falsch aus. Melde es an CalcBasis.“ Ein GitHub-Konto ist nicht nötig.
- **Wie es weitergeht:** Wir prüfen die Meldung an der Quelle. Ein bestätigter Fehler wird behoben und steht in den [öffentlichen Errata](https://calcbasis.com/errata/), auf Wunsch mit Ihrem Namen.

## Warum man ihr vertrauen kann

- **Einheiten sind Pflicht.** Eine dimensionsbehaftete Eingabe ohne Einheit wird abgewiesen, nie geraten.
- **Gültigkeitsprüfungen.** Jedes Verfahren nennt seinen Anwendungsbereich; Eingaben außerhalb werden abgewiesen oder markiert.
- **Zitierte Quellen.** Jedes Ergebnis nennt die Normstelle oder Veröffentlichung, aus der es stammt.
- **Prüffälle.** Mehr als 30.000 Fälle (veröffentlichte Beispiele, Handrechnungen, Grenz- und Ablehnungsfälle) laufen in der CI.
- **Versioniert und reproduzierbar.** Jedes Ergebnis trägt die Version der Berechnung und einen `result_hash`; die CI lehnt eine geänderte Berechnung ohne neue Version ab.
- **Öffentliche Errata.** Jede Änderung und jeder bestätigte Fehler wird offen protokolliert, mit der Auswirkung auf die Ergebnisse.

## Open Core

- Die Engine und ihre Berechnungen stehen unter **AGPL-3.0**. Selbst-Hosting ist dauerhaft kostenlos.
- Der gehostete Dienst ist während der Beta kostenlos; später gibt es pro Konto ein großzügiges Freikontingent und darüber nutzungsabhängige Abrechnung.
- Einige fortgeschrittene Berechnungen gibt es nur im gehosteten Dienst; auch sie zeigen ihre Formeln und Quellen.

## Links

- Website: [calcbasis.com](https://calcbasis.com)
- Berechnungen ansehen: [calcbasis.com/calculations](https://calcbasis.com/calculations/)
- Haupt-Repository: [CalcBasis/calcbasis](https://github.com/CalcBasis/calcbasis)
- MCP-Endpunkt: `https://mcp.calcbasis.com/mcp`

---

<sub>Die Ergebnisse dienen nur als Referenz und müssen von einer qualifizierten Ingenieurin oder einem qualifizierten Ingenieur geprüft werden. CalcBasis bietet keine ingenieurtechnische Zertifizierung oder Freigabe.</sub>
