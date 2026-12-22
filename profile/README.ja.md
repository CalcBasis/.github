<div align="center">

<a href="https://calcbasis.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark-on-ink.svg">
    <img src="https://raw.githubusercontent.com/CalcBasis/calcbasis/main/site/public/brand/calcbasis-wordmark.svg" alt="CalcBasis" width="300">
  </picture>
</a>

### AI エージェントが計算過程を示せる工学計算。

**[English](https://github.com/CalcBasis) · [简体中文](https://github.com/CalcBasis/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/CalcBasis/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/CalcBasis/.github/blob/main/profile/README.ko.md) · [Deutsch](https://github.com/CalcBasis/.github/blob/main/profile/README.de.md) · [Français](https://github.com/CalcBasis/.github/blob/main/profile/README.fr.md) · [Español](https://github.com/CalcBasis/.github/blob/main/profile/README.es.md)**

[![MCP Checkup](https://mcpcheckup.com/badge/calcbasis/mcp.svg)](https://mcpcheckup.com/check/calcbasis/mcp)
[![Glama](https://glama.ai/mcp/servers/CalcBasis/calcbasis/badge)](https://glama.ai/mcp/servers/CalcBasis/calcbasis)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://github.com/CalcBasis/calcbasis/blob/main/LICENSE)

</div>

> [!TIP]
> **パブリックベータ：無料・サインイン不要.** AI エージェントにアドレスを 1 つ追加するだけで、すべての計算を検索・確認・実行できます：
>
> ```text
> https://mcp.calcbasis.com/mcp
> ```
>
> Claude Code の場合：
>
> ```bash
> claude mcp add --transport http calcbasis https://mcp.calcbasis.com/mcp
> ```
>
> その他のクライアントとベータ版の利用上限は[クイックスタート](https://github.com/CalcBasis/calcbasis/blob/main/docs/quickstart.md)をご覧ください。

## 私たちがつくっているもの

CalcBasis は、[MCP](https://modelcontextprotocol.io) サーバーを備えたオープンソースの工学計算エンジンです。エージェントは公式を推測する代わりに検証済みの手法を呼び出し、単位、使用した式、出典、適用範囲のチェック、再現可能なハッシュを受け取ります。エンジニアはすべての数値を確認できます。

## 対象分野

カタログには 986 件の計算があります（2026 年 12 月）。検証ケースに合格したものから順次追加しています。

| 分野 | オープンソース | ホスティング版 |
| --- | ---: | ---: |
| 🔩 ねじ締結と溶接 | 90 | 35 |
| 🛢️ 配管 | 209 | 11 |
| ⚗️ 圧力容器と熱交換器 | 210 | 36 |
| 🏗️ 鋼構造 | 388 | – |
| 🌬️ 荷重 | 7 | – |

AISC 360、EN 1993、GB 50017、ASME B31.3、ASME VIII、GB/T 150、GB/T 151、API 520、VDI 2230、IIW、ASCE 7 などの手法を、出典を明記したうえで独自の表現で実装しています（規格本文は転載しません）。

## 信頼できる理由

- **単位は必須.** 次元をもつ入力に単位がなければ拒否します。推測はしません。
- **適用範囲のチェック.** 各手法は適用範囲を明示し、範囲外の入力は拒否または警告します。
- **出典の明記.** すべての結果に、根拠となる規格の条項や文献を示します。
- **検証ケース.** 6,000 件を超えるケース（文献例題、手計算、境界・拒否ケース）を CI で実行しています。
- **バージョン管理と再現性.** 結果には計算のバージョンと `result_hash` が付きます。バージョンを上げずに計算を変更すると CI が拒否します。
- **公開の正誤表.** すべての変更と確認済みの誤りを、結果への影響とともに公開しています。

## オープンコア

- エンジンと計算は **AGPL-3.0** でライセンスされています。セルフホストは永久に無料です。
- ホスティング版はベータ期間中は無料です。その後はアカウントごとに十分な無料枠を設け、超過分を従量課金にする予定です。
- 一部の高度な計算はホスティング版のみで提供しますが、結果には式と出典が示されます。
- 誤りのご指摘を歓迎します。`report_issue` ツールまたは GitHub の issue でお知らせください。

## リンク

- ウェブサイト: [calcbasis.com](https://calcbasis.com)
- 計算一覧: [calcbasis.com/calculations](https://calcbasis.com/calculations/)
- メインリポジトリ: [CalcBasis/calcbasis](https://github.com/CalcBasis/calcbasis)
- MCP エンドポイント: `https://mcp.calcbasis.com/mcp`

---

<sub>計算結果は参考用であり、資格のある技術者による確認が必要です。CalcBasis は工学的な認証や承認を提供しません。</sub>
