---
title: "スキル 06 /reframe ── 問題を捉え直す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 06 `/reframe` |
| 何ができるか | 似て見える別問題を分け、出典を確認した用語で依頼を書き直す。 |
| 使うとき | 一つの依頼に異なる目的や指標が混ざり、問いを立て直すとき。 |
| 呼び出し方 | `/pstack:reframe` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Reframe は「見方や枠組みを置き直す」。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reframe/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　棚卸し差と入荷予定を含む見込みを別の問いにする。

**実行する理由**　同じ「差」という言葉で別の数を話すと、計算や表示に求めるものを取り違えるためです。

**実務での入力例**

> `/pstack:reframe` 現場で「帳簿と実棚の差」と「入荷予定を入れた差」が混ざっています。
>
> README、入力、コードを確認し、この二つの問いに名前を付けてください。
>
> 今回の調査依頼を、単一スナップショットに絞って言い換えてください。

:::details 実演で使った入力（当時の記録）

> /pstack:reframe 棚卸しの差が見えるようにしたい。現場で『帳簿と実棚の差』と『入荷予定まで入れた差』が混ざっている気がする。教材のREADME・入力とコードを見て、どういう別問題か、何と呼ぶと伝わるかを整理し、今回の依頼を言い換えて。外部の例は一次資料を実際に開いて確認してから引用し、コードは変えないで。今回の合意は単一スナップショットに限る。

:::

### コマンド実行後の流れ

![棚卸し差と見込在庫は、別の問いになる。PENの数字。帳簿10、実棚8、入荷予定6。いまの棚卸し差。8 − 10 ＝ −2。今後の見込み。入荷予定6は別の問い。](/images/pstack-blueprint/illustrations/topic-36-reframe.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　現場で2種類の差が混ざる"] --> S2["2　帳簿10・実棚8・入荷予定6を比較"]
    S2 --> S3["3　棚卸し差と見込みの問いに分ける"]
```

1. **現場で2種類の差が混ざる。** `/pstack:reframe` に、現場で二つの「差」が混ざっている状況を伝える。
2. **帳簿10・実棚8・入荷予定6を比較。** Claude Codeが教材を読み、帳簿10・実棚8・入荷予定6が別の数であることを確かめる。
3. **棚卸し差と見込みの問いに分ける。** 現在の棚卸し差と、入荷予定を考慮した見込みの問いに分ける。

### 実行結果

実棚8と帳簿10の差と、入荷予定を扱う見込在庫に別名を付けた。

**教材の検査ログ（抜粋）**

```text
{"sku":"PEN","book":10,"counted":8,"variance":-2}
```

## 補足

現状の在庫差と、未到着の入荷を反映した見込み在庫を分けた。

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
