---
title: "スキル 04 /in-your-own-words ── 依頼を言い直す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 04 `/in-your-own-words` |
| 何ができるか | 目的と制約を自分の言葉に戻し、意味を決める前に不明な点を示す。 |
| 使うとき | 依頼の解釈が合っているかを、着手前にエージェント自身の言葉で確かめるとき。 |
| 呼び出し方 | `/pstack:in-your-own-words` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | In your own words は「自分の言葉で言い直す」。相手と理解をすり合わせるための表現です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/in-your-own-words/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　棚卸しの依頼をClaude Codeの言葉で言い直してもらう。

**実行する理由**　「差が見える」の意味を実装前にそろえ、入荷予定を含む前提で作り始める行き違いを防ぐためです。

**実務での入力例**

> `/pstack:in-your-own-words` 帳簿在庫と実棚在庫の違いを現場に伝えたいです。
>
> いま見ている差には入荷予定が含まれるかもしれません。
>
> 私が欲しい結果と、まだ曖昧な点を言い直してください。

:::details 実演で使った入力（当時の記録）

> /pstack:in-your-own-words 棚卸しの差が見えるようにしたい。帳簿在庫と実棚在庫の違いを現場で伝えたいが、手元の『差』は入荷予定を含む数字かもしれない。まず、私の望んでいる結果と問題をあなたの言葉で返してください。今回はコードを変更しないでください。

:::

### コマンド実行後の流れ

![曖昧な在庫の相談を、確認できる言葉にする。最初の依頼。棚卸しの差を分かりやすく。言い直し。帳簿と実棚の差を現場へ。確認が必要。入荷予定を含めるか。](/images/pstack-blueprint/illustrations/topic-34-in-your-own-words.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　現場で使う棚卸し依頼を渡す"] --> S2["2　目的・対象・不明点を言い直す"]
    S2 --> S3["3　入荷予定の扱いを確認点に残す"]
```

1. **現場で使う棚卸し依頼を渡す。** 元の依頼と現場で伝えたいことを渡す。
2. **目的・対象・不明点を言い直す。** /pstack:in-your-own-words に目的、対象、不明な点を返させる。
3. **入荷予定の扱いを確認点に残す。** 入荷予定の扱いがまだ決まっていないか確認する。

### 実行結果

帳簿と実棚の差を現場へ伝える目的に整理し、入荷予定を含むかは未確認と返した。

**当時の応答（抜粋）**

```text
棚卸しの差を、現場の人に誤解なく伝えられる形で見えるようにしたい、ということだと理解しました。具体的には、帳簿在庫(システム上の数)と実棚在庫(実際に数えた数)の違いを、現場がひと目で判断できる形で示したいのだと思います。
- そのまま現場に伝えると、紛失や数え間違いがあるように誤って受け取られかねません。
```

## 補足

帳簿在庫は記録上の数、実棚在庫は実物を数えた数。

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
