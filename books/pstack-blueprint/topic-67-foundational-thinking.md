---
title: "原則 02 foundational-thinking ── ロジックより先にデータを選ぶ"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 02 foundational-thinking |
| 何ができるか | 型、アクセスパターン、共有の必要性を先に整理し、実装の判断を単純にする。 |
| 使うとき | 挙動を組み立てる前に、記録する事実とそこから計算する値を決めるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Foundational は「土台になる」、thinking は「考えること」。データの形から判断を組み立てる原則です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-foundational-thinking/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　棚卸し差を支える入力と出力のデータを決める。

**実行する理由**　ロジックを書く前に、入力として保持する事実と都度計算する値を分け、更新時の不一致を防ぐためです。

**実務での入力例**

> `/pstack:poteto-mode` 在庫CLIの変更前に、帳簿数、実棚数、差をどう扱うか決めたいです。
>
> 何を入力に持ち、何を集計で出すかを、現行の出力契約を保って比較してください。
>
> 設計の説明までで止めてください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 在庫CLIで将来の変更に着手する前に、foundational-thinking を適用してデータの形を決めてください。単一スナップショットで帳簿数・実棚数・差分を説明でき、今の出力契約は壊さないことが目的です。既存の型の選択肢と、集計のキーや差分を保存するかを比較して、どの判断がこの原則で変わったかと根拠を返してください。ここでは設計の説明までで、コード変更、作業の委任、PRは不要です。

:::

### コマンド実行後の流れ

![データの意味を分けると、棚卸し差がぶれない。元データ。受領・出庫・実棚・入荷予定。確定した事実。SKUで照合しPENの差−2。将来の見込み。入荷予定6は別に扱う。](/images/pstack-blueprint/illustrations/topic-67-foundational-thinking.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　受領・出庫・実棚を別の事実にする"] --> S2["2　SKUで対応づけて棚卸し差を算出"]
    S2 --> S3["3　入荷予定を含む見込みは別に扱う"]
```

1. **受領・出庫・実棚を別の事実にする。** 受領・出庫・実棚の数を事実として分ける。
2. **SKUで対応づけて棚卸し差を算出。** SKUを結合キーにし、差は実棚−帳簿でその場で計算する。
3. **入荷予定を含む見込みは別に扱う。** 入荷予定を混ぜた見込みは別の値として扱う。

### 実行結果

PENの差−2、PADの差＋1は元データから求まり、入荷予定6を実棚差に足さなかった。

**教材の検査ログ（抜粋）**

```text
{"sku":"PEN","book":10,"counted":8,"variance":-2}
```

## 補足

受領・出庫・実棚は記録する値。帳簿数と棚卸し差は記録から計算する。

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
