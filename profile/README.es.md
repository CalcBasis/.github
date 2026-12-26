<div align="center">

<a href="https://calcbasis.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark-on-ink.svg">
    <img src="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark.svg" alt="CalcBasis" width="300">
  </picture>
</a>

### Cálculos de ingeniería cuyo procedimiento un agente de IA puede mostrar.

**[English](https://github.com/CalcBasis) · [简体中文](https://github.com/CalcBasis/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/CalcBasis/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/CalcBasis/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/CalcBasis/.github/blob/main/profile/README.de.md) · [Français](https://github.com/CalcBasis/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/CalcBasis/.github/blob/main/profile/README.es.md)**

[![MCP Checkup](https://mcpcheckup.com/badge/calcbasis/mcp.svg)](https://mcpcheckup.com/check/calcbasis/mcp)
[![Glama](https://glama.ai/mcp/servers/CalcBasis/calcbasis/badge)](https://glama.ai/mcp/servers/CalcBasis/calcbasis)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/CalcBasis/calcbasis/blob/main/LICENSE)

</div>

> [!TIP]
> **Beta pública: gratis, sin registro.** Añada una dirección a su agente de IA y podrá buscar, describir y ejecutar cada cálculo:
>
> ```text
> https://mcp.calcbasis.com/mcp
> ```
>
> En Claude Code:
>
> ```bash
> claude mcp add --transport http calcbasis https://mcp.calcbasis.com/mcp
> ```
>
> Otros clientes y los límites de la beta: [inicio rápido](https://github.com/CalcBasis/calcbasis/blob/main/docs/quickstart.md).

## Qué estamos construyendo

CalcBasis es un motor de cálculo de ingeniería de código abierto con un servidor [MCP](https://modelcontextprotocol.io). En lugar de adivinar una fórmula, el agente llama a un método verificado y recibe las unidades, las fórmulas usadas, una fuente citada, una comprobación de validez y un hash reproducible, de modo que un ingeniero puede revisar cada número.

## Qué cubre

Más de 5.000 cálculos en el catálogo (diciembre de 2026); se añaden más a medida que superan sus casos de verificación.

| Área | Código abierto | Servicio alojado |
| --- | ---: | ---: |
| ⚙️ **Máquinas y fabricación**: tornillos, soldaduras, elementos de máquinas, hidráulica, mecanizado, grúas, transportadores | 1014 | 245 |
| 🛢️ **Tuberías, recipientes y máquinas rotativas**: tuberías, recipientes a presión, intercambiadores, tanques, bombas, ventiladores, compresores | 706 | 81 |
| 🔥 **Procesos y calor**: separadores, reactores, evaporación, secado, transferencia de calor, climatización | 476 | 42 |
| 🏗️ **Estructuras y cargas**: viento, nieve y sismo, acero, aluminio, hormigón, cimentaciones | 2181 | 307 |

Métodos de AISC 360, EN 1993, GB 50017, ASME B31.3, ASME VIII, GB/T 150, GB/T 151, API 520, VDI 2230, IIW, ASCE 7 y otros, siempre citados, nunca copiados.

## Ayúdenos a encontrar los errores

Ejecute un cálculo cuya respuesta ya conozca: un ejemplo de un libro, su propia hoja de cálculo, un trabajo terminado. Si el resultado no coincide, o falta el cálculo que necesita, díganoslo. No hace falta estar seguro.

- **En GitHub:** [abra una issue](https://github.com/CalcBasis/calcbasis/issues/new/choose).
- **Desde su agente:** diga «Ese resultado parece incorrecto. Informa a CalcBasis.» No necesita cuenta de GitHub.
- **Qué ocurre después:** comprobamos el aviso con la fuente. Un error confirmado se corrige y se publica en la [fe de erratas](https://calcbasis.com/errata/), con su nombre si lo desea.

## Por qué confiar en él

- **Unidades obligatorias.** Un dato con dimensiones sin unidad se rechaza, nunca se adivina.
- **Comprobaciones de validez.** Cada método indica dónde es aplicable; los datos fuera de ese rango se rechazan o se señalan.
- **Fuentes citadas.** Cada resultado indica el apartado de la norma o la publicación de la que procede.
- **Casos de verificación.** Más de 30.000 casos (ejemplos publicados, cálculos a mano, casos límite y de rechazo) se ejecutan en CI.
- **Versionado y reproducible.** Cada resultado lleva la versión del cálculo y un `result_hash`; la CI rechaza un cálculo modificado sin versión nueva.
- **Erratas públicas.** Cada cambio y cada error confirmado se registran en público, con su efecto en los resultados.

## Open core

- El motor y sus cálculos tienen licencia **AGPL-3.0**. El autoalojamiento es gratuito, para siempre.
- El servicio alojado es gratuito durante la beta; después, una cuota gratuita generosa por cuenta y facturación por uso por encima de ella.
- Algunos cálculos avanzados solo se ofrecen en el servicio alojado, y también muestran sus fórmulas y fuentes.

## Enlaces

- Sitio web: [calcbasis.com](https://calcbasis.com)
- Ver los cálculos: [calcbasis.com/calculations](https://calcbasis.com/calculations/)
- Repositorio principal: [CalcBasis/calcbasis](https://github.com/CalcBasis/calcbasis)
- Endpoint MCP: `https://mcp.calcbasis.com/mcp`

---

<sub>Los resultados son solo de referencia y deben ser revisados por un ingeniero cualificado. CalcBasis no ofrece certificación ni aprobación de ingeniería.</sub>
