<div align="center">

<a href="https://calcbasis.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark-on-ink.svg">
    <img src="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark.svg" alt="CalcBasis" width="300">
  </picture>
</a>

### AI 에이전트가 계산 과정을 보여 줄 수 있는 공학 계산.

**[English](https://github.com/CalcBasis) · [简体中文](https://github.com/CalcBasis/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/CalcBasis/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/CalcBasis/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/CalcBasis/.github/blob/main/profile/README.de.md) · [Français](https://github.com/CalcBasis/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/CalcBasis/.github/blob/main/profile/README.es.md)**

[![MCP Checkup](https://mcpcheckup.com/badge/calcbasis/mcp.svg)](https://mcpcheckup.com/check/calcbasis/mcp)
[![Glama](https://glama.ai/mcp/servers/CalcBasis/calcbasis/badge)](https://glama.ai/mcp/servers/CalcBasis/calcbasis)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/CalcBasis/calcbasis/blob/main/LICENSE)

</div>

> [!TIP]
> **공개 베타: 무료, 로그인 불필요.** AI 에이전트에 주소 하나만 추가하면 모든 계산을 검색하고, 설명을 보고, 실행할 수 있습니다:
>
> ```text
> https://mcp.calcbasis.com/mcp
> ```
>
> Claude Code에서:
>
> ```bash
> claude mcp add --transport http calcbasis https://mcp.calcbasis.com/mcp
> ```
>
> 다른 클라이언트와 베타 사용 한도는 [빠른 시작](https://github.com/CalcBasis/calcbasis/blob/main/docs/quickstart.md)을 참고하세요.

## 우리가 만드는 것

CalcBasis는 [MCP](https://modelcontextprotocol.io) 서버를 갖춘 오픈소스 공학 계산 엔진입니다. 에이전트는 공식을 추측하는 대신 검증된 방법을 호출하고, 단위, 사용된 공식, 출처, 적용 범위 검사, 재현 가능한 해시를 함께 받습니다. 엔지니어는 모든 숫자를 확인할 수 있습니다.

## 다루는 분야

카탈로그에 5,000개가 넘는 계산이 있으며(2026년 12월), 검증 사례를 통과하는 대로 계속 추가됩니다.

| 분야 | 오픈소스 | 호스팅 서비스 |
| --- | ---: | ---: |
| ⚙️ **기계와 제조**: 볼트, 용접, 기계요소, 유압, 절삭 가공, 크레인, 컨베이어 | 1,014 | 245 |
| 🛢️ **배관, 용기, 유체기계**: 배관, 압력용기, 열교환기, 탱크, 펌프, 송풍기, 압축기 | 706 | 81 |
| 🔥 **공정과 열**: 분리기, 반응기, 증발, 건조, 열전달, 공조 | 476 | 42 |
| 🏗️ **구조와 하중**: 풍하중, 적설하중, 지진하중, 강구조, 알루미늄, 콘크리트, 기초 | 2,181 | 307 |

AISC 360, EN 1993, GB 50017, ASME B31.3, ASME VIII, GB/T 150, GB/T 151, API 520, VDI 2230, IIW, ASCE 7 등의 방법을 출처와 함께 인용하며, 규격 원문은 복제하지 않습니다.

## 오류를 찾아 주세요

답을 이미 알고 있는 계산을 실행해 보세요. 교과서 예제, 직접 만든 계산표, 끝난 프로젝트 모두 좋습니다. 결과가 맞지 않거나 필요한 계산이 없으면 알려 주세요. 확신이 없어도 괜찮습니다.

- **GitHub에서:** [issue 작성하기](https://github.com/CalcBasis/calcbasis/issues/new/choose).
- **에이전트로:** "이 결과가 이상해. CalcBasis에 신고해 줘."라고 말하세요. GitHub 계정이 필요 없습니다.
- **그다음에는:** 출처와 대조해 확인합니다. 확인된 오류는 수정하고 [공개 정오표](https://calcbasis.com/errata/)에 기록하며, 원하시면 이름도 함께 적습니다.

## 믿을 수 있는 이유

- **단위 필수.** 차원이 있는 입력에 단위가 없으면 추측하지 않고 거부합니다.
- **적용 범위 검사.** 각 방법은 적용 범위를 명시하며, 범위를 벗어난 입력은 거부하거나 경고합니다.
- **출처 명시.** 모든 결과에 근거가 된 규격 조항이나 문헌을 밝힙니다.
- **검증 사례.** 30,000개가 넘는 사례(문헌 예제, 손계산, 경계 및 거부 사례)가 CI에서 실행됩니다.
- **버전 관리와 재현성.** 모든 결과에 계산 버전과 `result_hash`가 붙습니다. 버전을 올리지 않고 계산을 바꾸면 CI가 거부합니다.
- **공개 정오표.** 모든 변경과 확인된 오류를 결과에 미치는 영향과 함께 공개합니다.

## 오픈 코어

- 엔진과 계산은 **AGPL-3.0** 라이선스입니다. 자체 호스팅은 영원히 무료입니다.
- 호스팅 서비스는 베타 기간 동안 무료이며, 이후 계정마다 넉넉한 무료 사용량을 두고 초과분에 사용량 기반 요금을 적용할 예정입니다.
- 일부 고급 계산은 호스팅 서비스에서만 제공되지만, 결과에는 공식과 출처가 그대로 표시됩니다.

## 링크

- 웹사이트: [calcbasis.com](https://calcbasis.com)
- 계산 둘러보기: [calcbasis.com/calculations](https://calcbasis.com/calculations/)
- 메인 저장소: [CalcBasis/calcbasis](https://github.com/CalcBasis/calcbasis)
- MCP 엔드포인트: `https://mcp.calcbasis.com/mcp`

---

<sub>계산 결과는 참고용이며 자격을 갖춘 엔지니어의 검토가 필요합니다. CalcBasis는 어떠한 공학적 인증이나 승인도 제공하지 않습니다.</sub>
