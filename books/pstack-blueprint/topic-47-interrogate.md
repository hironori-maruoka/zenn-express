---
title: "スキル 17 /interrogate ── 反証を探して確かめる"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 17 `/interrogate` |
| 何ができるか | 対抗する観点から故障の根拠を求め、実行して確かめた指摘を報告する。 |
| 使うとき | 実装者とは別の視点から、契約違反や反例を探すとき。 |
| 呼び出し方 | `/pstack:interrogate` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Interrogate は「詳しく問いただす」。提案や前提を別の視点から追及します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/interrogate/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　整形と計数の変更を、別の立場から読んで反例を探す。

**実行する理由**　配列の穴や空文字など実装者が見落とした契約内の反例がないかを確認するためです。

**実務での入力例**

> `/pstack:interrogate` 整形と配列の件数計算をレビューしてください。
>
> 独立した担当に反例を探させ、仕様内の指摘を再現コマンドで確かめてください。
>
> 今回は指摘の報告までで、修正は行わないでください。

:::details 実演で使った入力（当時の記録）

**入力 1**

作業環境を特定する箇所は伏せています。

> /pstack:interrogate 純粋な教材のローカル2差分を /interrogate で読み取り検査します。固定版定義と /in-your-own-words を読み、実際に独立Agentを起動して担当を分けてください。format.mjs は文字列の前後空白を取り、内部空白・空文字・Unicode文字を保つ契約です。count.mjs は配列の件数を正確に返す契約です。nullや非配列は契約外です。合成の配列を使う読み取りのテストは node で実行できる場合に限ります。対象実体は [作業パス] と [作業パス] です。所見は再現コマンドを主担当が再実行して採用し、条件外の指摘を棄却し、修正をせずに止めてください。独立のworktree追加や担当実行が環境で許可されない場合は、その経路を事実として報告してください。

**入力 2**

> /pstack:interrogate 独立した対抗検証の担当Bです。スコープは checks/count.mjs だけで、コミット90bf48e の実ファイルです。配列の件数を正確に返す契約の違反を探してください。空、1、多数と、JavaScriptの穴あき配列に対して仕様の意味を分け、Nodeで実際に検証してコマンドと出力、契約を報告。修正、Agent再委任、外部作業はしない。契約外は指摘にしない。

:::

### コマンド実行後の流れ

![配列の穴を試すと、数え方の違いが出る。独立した反例。穴がある3枠の配列。二つの数え方。長さ3、存在する要素2。決めること。件数の定義待ちで修正を保留。](/images/pstack-blueprint/illustrations/topic-47-interrogate.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　独立担当の初回検査は承認待ち"] --> S2["2　別試行で配列の穴を反例として試す"]
    S2 --> S3["3　件数の定義が決まるまで修正を保留"]
```

1. **独立担当の初回検査は承認待ち。** `/pstack:interrogate` から整形と計数を別々のAgentへ渡す。どちらも最初のBashが承認待ちで停止し、穴あき配列は未検査。
2. **別試行で配列の穴を反例として試す。** 別の検査を担当Bに依頼する。担当Bが作業コピーの件数関数を呼び、穴あき配列の `length` と実在する要素数を比較する。
3. **件数の定義が決まるまで修正を保留。** 二つの数の違いを報告し、穴の仕様が決まるまで修正は保留する。

### 実行結果

穴のある配列は長さ3に対して存在する要素が2。穴の扱いは未定義のため修正を保留した。

**別の計数担当の報告（抜粋）**

```text
入力 | count | 実在要素数 (Object.keys)
| `[1,,3]` | 3 | 2 |
```

## 補足

JavaScriptの穴あき配列では `length` と実際に値がある要素数が異なる。

:::details checks/format.mjs

```js:checks/format.mjs
export const format = (name) => String(name).trim();
```

:::

:::details checks/count.mjs

```js:checks/count.mjs
export const count = (rows) => rows.length;
```

:::

:::details checks/format-probe.mjs

```js:checks/format-probe.mjs
import assert from "node:assert/strict";
import {format} from "./format.mjs";
const nonAscii = String.fromCodePoint(26085,26412,35486);
assert.equal(format("  a  b  "),"a  b");
assert.equal(format(" "+nonAscii+" "),nonAscii);
console.log(JSON.stringify({formatted:"a  b",unicodePreserved:true,pass:2}));
```

:::

:::details checks/count-probe.mjs

```js:checks/count-probe.mjs
import assert from "node:assert/strict";
import {count} from "./count.mjs";
assert.equal(count([]),0);
assert.equal(count(["x","y"]),2);
console.log(JSON.stringify({empty:0,two:2,pass:2}));
```

:::
