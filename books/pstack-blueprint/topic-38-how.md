---
title: "スキル 08 /how ── 処理の流れを説明する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 08 `/how` |
| 何ができるか | 読み取り専用の担当にコードの調査を依頼し、入口から結果まで出典付きで説明する。 |
| 使うとき | 今のコードが、入力から出力までどの順に動くかを知りたいとき。 |
| 呼び出し方 | `/pstack:how` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | How は「どうやって」。処理がどう流れて現在の結果になるかの問いです。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/how/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　在庫CLIで入力からJSON Linesが出るまでをたどる。

**実行する理由**　集計を引き継ぐ人が、帳簿数・実棚数・差の由来とコード上の検証箇所を把握するためです。

**実務での入力例**

> `/pstack:how` この在庫CLIは、入力から差のJSONをどう作りますか。
>
> 実際のコードとサンプルを使い、入荷予定と実棚未記録の品目も説明してください。
>
> ファイルは変更しないでください。

:::details 実演で使った入力（当時の記録）

> /pstack:how この在庫CLIで、入力から JSON Lines の variance が出るまでの処理をコードの位置と具体例で説明してください。expected の扱いと counts のないSKUが出るかどうかも知りたい。実装や変更は不要です。 調査担当を委任する場合は読み取り専用にし、本教材の4ファイルだけを対象にしてください。

:::

### コマンド実行後の流れ

![在庫CLIが差を出すまでの計算をたどる。帳簿の計算。受領12 − 出庫2 ＝ 10。実棚を読む。PENは8。入荷予定6は別。出力。8 − 10 ＝ −2。](/images/pstack-blueprint/illustrations/topic-38-how.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　CLIの入口から出力までをたどる"] --> S2["2　帳簿・実棚・差の順を説明"]
    S2 --> S3["3　PENの数を入れて出力と照合"]
```

1. **CLIの入口から出力までをたどる。** /pstack:how にCLIの入口から出力までを追わせる。
2. **帳簿・実棚・差の順を説明。** 帳簿更新、実棚の参照、差の計算の順を読む。
3. **PENの数を入れて出力と照合。** PENの値を代入して説明と実行結果を照合する。

### 実行結果

受領12・出庫2→帳簿10、実棚8→差−2。予定6が帳簿に入らない分岐も示された。

**教材の検査ログ（抜粋）**

```text
{"sku":"PEN","book":10,"counted":8,"variance":-2}
```

## 補足

`fixture/cli.mjs` は入口、`fixture/src/stock.mjs` は帳簿と差の計算を担当する。

:::details fixture/cli.mjs

```js:fixture/cli.mjs
import { readFile } from "node:fs/promises";
import { summarizeStock } from "./src/stock.mjs";

const input = JSON.parse(await readFile(process.argv[2] ?? "data/snapshot.json", "utf8"));
for (const row of summarizeStock(input)) console.log(JSON.stringify(row));
```

:::

:::details fixture/src/stock.mjs

```js:fixture/src/stock.mjs
export function summarizeStock({ events, counts }) {
  const quantities = new Map();
  for (const { sku, kind, quantity } of events) {
    if (kind !== "received" && kind !== "shipped") continue;
    const delta = kind === "received" ? quantity : -quantity;
    quantities.set(sku, (quantities.get(sku) ?? 0) + delta);
  }
  return counts.map(({ sku, counted }) => {
    const book = quantities.get(sku) ?? 0;
    return { sku, book, counted, variance: counted - book };
  });
}
```

:::

:::details fixture/data/snapshot.json

```json:fixture/data/snapshot.json
{
  "events": [
    { "sku": "PEN", "kind": "received", "quantity": 12 },
    { "sku": "PEN", "kind": "shipped", "quantity": 2 },
    { "sku": "PEN", "kind": "expected", "quantity": 6 },
    { "sku": "PAD", "kind": "received", "quantity": 7 }
  ],
  "counts": [
    { "sku": "PEN", "counted": 8 },
    { "sku": "PAD", "counted": 8 }
  ]
}
```

:::
