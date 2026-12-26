<div align="center">

<a href="https://calcbasis.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark-on-ink.svg">
    <img src="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark.svg" alt="CalcBasis" width="300">
  </picture>
</a>

### 能把计算过程摆出来的工程计算，专为 AI agent 打造。

**[English](https://github.com/CalcBasis) · [简体中文](https://github.com/CalcBasis/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/CalcBasis/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/CalcBasis/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/CalcBasis/.github/blob/main/profile/README.de.md) · [Français](https://github.com/CalcBasis/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/CalcBasis/.github/blob/main/profile/README.es.md)**

[![MCP Checkup](https://mcpcheckup.com/badge/calcbasis/mcp.svg)](https://mcpcheckup.com/check/calcbasis/mcp)
[![Glama](https://glama.ai/mcp/servers/CalcBasis/calcbasis/badge)](https://glama.ai/mcp/servers/CalcBasis/calcbasis)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/CalcBasis/calcbasis/blob/main/LICENSE)

</div>

> [!TIP]
> **公测中：免费，无需注册.** 在你的 AI agent 里加一个地址，它就能搜索、查看并运行目录中的每一项计算：
>
> ```text
> https://mcp.calcbasis.com/mcp
> ```
>
> 在 Claude Code 中：
>
> ```bash
> claude mcp add --transport http calcbasis https://mcp.calcbasis.com/mcp
> ```
>
> 其他客户端的接入方法和公测限额见[快速上手](https://github.com/CalcBasis/calcbasis/blob/main/docs/quickstart.md)。

## 我们在做什么

CalcBasis 是一个开源的工程计算引擎，并提供 [MCP](https://modelcontextprotocol.io) 服务。AI agent 调用经过核对的计算方法，而不是凭记忆套公式；返回结果带单位、所用公式、出处、适用范围检查和可复现的哈希值，工程师可以逐个数字核对。

## 覆盖范围

目录中现有 5,000 多项计算（2026 年 12 月），新计算通过验证算例后陆续加入。

| 领域 | 开源 | 云端服务 |
| --- | ---: | ---: |
| ⚙️ **机械与制造**：螺栓、焊接、机械零件、液压、切削加工、起重机、输送机 | 1,014 | 245 |
| 🛢️ **管道、容器与流体机械**：管道、压力容器、换热器、储罐、泵、风机、压缩机 | 706 | 81 |
| 🔥 **工艺与传热**：分离器、反应器、蒸发、干燥、传热、空调 | 476 | 42 |
| 🏗️ **结构与荷载**：风、雪、地震荷载，钢、铝、混凝土结构，地基基础 | 2,181 | 307 |

方法来自 AISC 360、EN 1993、GB 50017、ASME B31.3、ASME VIII、GB/T 150、GB/T 151、API 520、VDI 2230、IIW、ASCE 7 等，只引用出处，不复制标准原文。

## 来帮我们找错

拿一个你已经知道答案的计算来试：课本例题、自己的计算表、做完的项目都行。结果对不上，或者没有你要的计算，就告诉我们。不需要有十足把握。

- **在 GitHub 上**：[提一个 issue](https://github.com/CalcBasis/calcbasis/issues/new/choose)，用中文写也可以。
- **让你的 agent 提**：对它说“这个结果好像不对，报告给 CalcBasis。”不需要 GitHub 账号。
- **之后会怎样**：我们对照出处核对。确认的错误会修正，并写进[公开勘误](https://calcbasis.com/errata/)；你愿意的话会署上你的名字。

## 为什么可信

- **强制单位.** 有量纲的输入不带单位就拒绝，绝不猜测。
- **适用范围检查.** 每个方法写明适用范围；超出范围的输入会被拒绝或给出警告。
- **注明出处.** 每个结果都写明所依据的标准条款或文献。
- **验证算例.** 30,000 多个算例（文献算例、手算、边界和拒绝用例）在 CI 中运行。
- **版本化、可复现.** 每个结果带计算版本和 `result_hash`；计算有改动而版本号没变，CI 直接拒绝。
- **公开勘误.** 每次改动和每个已确认的错误都公开记录，并说明对结果的影响。

## 开源核心（Open core）

- 引擎和计算采用 **AGPL-3.0** 协议。自托管永远免费。
- 云端服务公测期间免费；之后每个账号有较高的月度免费额度，超出部分按用量计费。
- 少量高级计算只在云端服务提供，结果中同样给出公式和出处。

## 链接

- 官网: [calcbasis.com](https://calcbasis.com)
- 浏览计算: [calcbasis.com/calculations](https://calcbasis.com/calculations/)
- 主仓库: [CalcBasis/calcbasis](https://github.com/CalcBasis/calcbasis)
- MCP 地址: `https://mcp.calcbasis.com/mcp`

---

<sub>计算结果仅供参考，必须由合格工程师复核。CalcBasis 不提供任何工程认证或签字确认。</sub>
