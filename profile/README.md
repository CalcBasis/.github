<div align="center">

<a href="https://calcbasis.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark-on-ink.svg">
    <img src="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark.svg" alt="CalcBasis" width="300">
  </picture>
</a>

### Engineering calculations an AI agent can show its work for.

**[English](https://github.com/CalcBasis) · [简体中文](https://github.com/CalcBasis/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/CalcBasis/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/CalcBasis/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/CalcBasis/.github/blob/main/profile/README.de.md) · [Français](https://github.com/CalcBasis/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/CalcBasis/.github/blob/main/profile/README.es.md)**

[![MCP Checkup](https://mcpcheckup.com/badge/calcbasis/mcp.svg)](https://mcpcheckup.com/check/calcbasis/mcp)
[![Glama](https://glama.ai/mcp/servers/CalcBasis/calcbasis/badge)](https://glama.ai/mcp/servers/CalcBasis/calcbasis)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/CalcBasis/calcbasis/blob/main/LICENSE)

</div>

> [!TIP]
> **Public beta: free, no sign-in.** Add one address to your AI agent and it can search, describe and run every calculation:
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
> Other clients and the limits of the beta: [quick start](https://github.com/CalcBasis/calcbasis/blob/main/docs/quickstart.md).

## What we are building

CalcBasis is an open-source engineering calculation engine with an [MCP](https://modelcontextprotocol.io) server. Agents call a checked method instead of guessing a formula, and get back units, the formulas used, a cited source, a validity check and a reproducible hash, so an engineer can check every number.

## What it covers

More than 5,000 calculations in the catalog (December 2026), and more are added as they pass their verification cases.

| Area | Open source | Hosted service |
| --- | ---: | ---: |
| ⚙️ **Machines and manufacturing**: bolts, welds, machine elements, hydraulics, machining, cranes, conveyors | 1,014 | 245 |
| 🛢️ **Piping, vessels and rotating equipment**: piping, pressure vessels, heat exchangers, tanks, pumps, fans, compressors | 706 | 81 |
| 🔥 **Process and thermal**: separators, reactors, evaporation, drying, heat transfer, air conditioning | 476 | 42 |
| 🏗️ **Structures and loads**: wind, snow and earthquake loads, steel, aluminium, concrete, foundations | 2,181 | 307 |

Methods from AISC 360, EN 1993, GB 50017, ASME B31.3, ASME VIII, GB/T 150, GB/T 151, API 520, VDI 2230, IIW, ASCE 7 and more, each cited, never copied.

## Help us find the mistakes

Run a calculation you already know the answer to: a textbook example, your own spreadsheet, a finished job. If the result does not match, or the calculation you need is missing, tell us. You do not have to be sure.

- **On GitHub:** [open an issue](https://github.com/CalcBasis/calcbasis/issues/new/choose).
- **From your agent:** say *"That result looks wrong. Report it to CalcBasis."* No GitHub account needed.
- **What happens next:** we check the report against the source. A confirmed error is fixed and listed in the [public errata](https://calcbasis.com/errata/), with credit to you if you want it.

## Why trust it

- **Units required.** A dimensioned input without a unit is refused, never guessed.
- **Validity checks.** Each method states where it applies; inputs outside that range are refused or flagged.
- **Cited sources.** Every result names the standard clause or publication it comes from.
- **Verification cases.** More than 30,000 cases (published examples, hand calculations, boundary and reject cases) run in CI.
- **Versioned and reproducible.** Every result carries the calculation version and a `result_hash`; CI refuses a changed calculation without a new version.
- **Public errata.** Every change and every confirmed error is logged in the open, with the effect on results.

## Open core

- The engine and its calculations are licensed under **AGPL-3.0**. Self-hosting is free, forever.
- The hosted service is free during the beta; later, a generous free allowance per account with usage-based billing beyond it.
- A small set of advanced calculations is offered only in the hosted service, and still shows its formulas and sources.

## Links

- Website: [calcbasis.com](https://calcbasis.com)
- Browse calculations: [calcbasis.com/calculations](https://calcbasis.com/calculations/)
- Main repository: [CalcBasis/calcbasis](https://github.com/CalcBasis/calcbasis)
- MCP endpoint: `https://mcp.calcbasis.com/mcp`

---

<sub>Results are for reference only and must be reviewed by a qualified engineer. CalcBasis provides no engineering certification or sign-off.</sub>
