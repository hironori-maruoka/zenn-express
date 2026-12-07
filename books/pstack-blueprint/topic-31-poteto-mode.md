---
title: "スキル 01 /poteto-mode ── 依頼から手順を選ぶ"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 01 `/poteto-mode` |
| 何ができるか | 目的、進め方、検証をそろえ、依頼に適したプレイブックを選ぶ。 |
| 使うとき | 依頼したいことは分かっていて、どの進め方を選ぶかもエージェントに任せたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | 公式定義では poteto のエージェント作業スタイルを指します。poteto は著者Lauren TanのGitHub名でもあります。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　在庫CLIの課題を伝え、調査の手順を選ばせる。

**実行する理由**　何を調べたいかは分かっていても、どのプレイブックが合うかを依頼前に決められない場面で使うためです。

**実務での入力例**

> `/pstack:poteto-mode` 棚卸しの差が予想と違います。
>
> まず在庫CLIを動かし、帳簿と実棚の差がどう計算されるか調べてください。
>
> 入荷予定の扱いも確認し、コードは変更しないでください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 棚卸しの差が見えるようにしたい。まず在庫CLIの今の計算をコードを変えずに調べてください。このサンプルを動かして、帳簿と実棚の値、差の符号、入荷予定、出力に出ない品目を根拠付きで説明してください。手順の選択は任せます。改修案は着手前の候補までにし、実装・PRは不要です。

:::

### コマンド実行後の流れ

![在庫の症状から調査プレイブックを選ぶ。依頼。棚卸し差の意味を知りたい。選んだ手順。Investigation。返った事実。PENは差−2。入荷予定は別。](/images/pstack-blueprint/illustrations/topic-31-poteto-mode.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　手順名を決めず在庫の症状を渡す"] --> S2["2　pstackが調査手順を選ぶ"]
    S2 --> S3["3　実行で分かった事実と改修案を分ける"]
```

1. **手順名を決めず在庫の症状を渡す。** /pstack:poteto-mode で現行計算と入荷予定の扱いを確かめたいと伝える。
2. **pstackが調査手順を選ぶ。** 選択したプレイブックと参照ファイルを確認する。
3. **実行で分かった事実と改修案を分ける。** CLIの事実と改修提案を分けて受け取る。

### 実行結果

Investigationが選ばれ、PENの差−2と、入荷予定6を含まないことが示された。

**当時の応答（抜粋）**

```text
サンプルの出力は2行です。PEN は book 10、counted 8、variance -2。PAD は book 7、counted 8、variance +1。入荷予定の PEN 6 は、どの数字にも入っていません。
- 帳簿(book)は、`received` を足し、`shipped` を引いた合計です(4-6行目)。
- **差の符号:** 負は実棚が帳簿より少ない状態で、PEN の欠品2個にあたります。正は実棚が帳簿より多い状態で、PAD の余剰1個にあたります。この向きは `counted - book` という式から決まります(推論ではなく実行で確認済み)。
```

## 補足

在庫CLIでは帳簿在庫と実棚在庫を比較する。入荷予定の扱いはコードと出力で確かめた。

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
