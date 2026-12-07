---
title: "スキル 03 /poteto-help ── 使い始めの案内"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 03 `/poteto-help` |
| 何ができるか | したい仕事から入口となる手順やスキルを選び、次に送る文を示す。 |
| 使うとき | pstackのどの入口を使うか分からず、次の入力を相談するとき。 |
| 呼び出し方 | `/pstack:poteto-help` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Help は「案内・助け」。poteto-mode や個別スキルを選ぶための入口です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-help/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　棚卸しCLIを理解するのに合うpstackの入口を聞く。

**実行する理由**　コード変更を始める前に、計算の仕組みと変更理由をそれぞれ何で調べればよいか知るためです。

**実務での入力例**

> `/pstack:poteto-help` 在庫CLIの計算と入荷予定の扱いを理解したいです。
>
> いまの動作を調べる入口と、次に何と入力するとよいかを教えてください。
>
> まず使い方だけ知りたいです。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-help 在庫CLIに慣れていない。棚卸しの差を見せたいが、まず今の計算と入荷予定の扱いを理解したい。pstackでどの手順やスキルを使うとよく、次に何と入力すればよい？今回は使い方を知りたいので、実装には着手しないで。

:::

### コマンド実行後の流れ

![最初の質問が、次のスキルの選び方になる。案内に相談。この在庫処理を理解したい。動作が知りたい。/pstack:how。理由が知りたい。/pstack:why。](/images/pstack-blueprint/illustrations/topic-33-poteto-help.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　何を調べたいか案内に伝える"] --> S2["2　動作はhow・理由はwhyと案内"]
    S2 --> S3["3　次に送る調査の入力を得る"]
```

1. **何を調べたいか案内に伝える。** 在庫の計算と入荷予定の扱いを知りたいと伝える。
2. **動作はhow・理由はwhyと案内。** `poteto-help` が使い方の資料を読み、現在の動作は `/how`、理由は `/why` で調べられると案内する。
3. **次に送る調査の入力を得る。** `/pstack:how` に続けて送れる調査依頼を示す。

### 実行結果

最初に `/pstack:how`、理由の確認には `/pstack:why` が案内された。案内の段階で実装は始めていない。

**記録から抜粋（必要な項目を表示）**

```text
Use `/pstack:how` first, then `/pstack:why`. I haven't started any work. I read only the adapter, the recipes file and the `how` skill, and listed the inventory folder.
```

## 補足

読み手の目的は在庫差の扱いを知ること。ここでは次に依頼する調査を決めた。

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
