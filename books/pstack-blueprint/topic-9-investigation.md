---
title: "プレイブック 01 Investigation ── 調査"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 01 Investigation |
| 何ができるか | 既存のコードや資料を読み、確認できた事実・仮説・追加で必要な証拠を分けて報告する。 |
| 使うとき | 既存機能の仕様や動作の根拠を、実装を変える前に知りたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Investigation は「調査」。既存の挙動とその根拠を明らかにする手順の名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/investigation.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　棚卸しCLIの差の算出方法を調べる。

**実行する理由**　集計を変える前に、入荷予定を足してよいかと、差の符号を現場に説明できるようにするためです。

**実務での入力例**

> `/pstack:poteto-mode` 棚卸しで帳簿と実棚の差が出ました。
>
> この在庫CLIをサンプルで動かし、差の符号と入荷予定の扱いを調べてください。
>
> 実棚の記録がない品目が表示されるかも確認し、コードは変更しないでください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 棚卸しの差が見えるようにしたい。まず在庫CLIの今の計算をコードを変えずに調べてください。このサンプルを動かして、帳簿と実棚の値、差の符号、入荷予定、出力に出ない品目を根拠付きで説明してください。手順の選択は任せます。改修案は着手前の候補までにし、実装・PRは不要です。

:::

### コマンド実行後の流れ

![PENの差−2を、帳簿と実棚から確かめる。帳簿。PENは10本。実棚。現場で数えると8本。差を照合。CLIも手計算も−2本。業務上の原因は未特定。](/images/pstack-blueprint/illustrations/topic-9-investigation.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　帳簿を作るルールを読む"] --> S2["2　サンプルと品目の有無を試す"]
    S2 --> S3["3　実行値と手計算を照合"]
```

1. **帳簿を作るルールを読む。** コードと入力を先に読み、受領から出庫を引く帳簿計算と、入荷予定が集計されない分岐を確かめる。
2. **サンプルと品目の有無を試す。** 在庫CLIで帳簿数・実棚数・差を確認する。別の入力で、入出庫イベントにだけある品目が出力されるかを調べる。
3. **実行値と手計算を照合。** CLIと手計算を照合し、差の符号が意味することと、記録から分からない業務上の原因を切り分ける。

### 実行結果

PENは帳簿10・実棚8・差−2で、PADは帳簿7・実棚8・差＋1でした。PENの入荷予定6は帳簿に加わらず、実棚が未記録の品目は出力されませんでした。

**教材の検査ログ（抜粋）**

```text
{"sku":"PEN","book":10,"counted":8,"variance":-2}
{"sku":"PAD","book":7,"counted":8,"variance":1}
```

## 補足

入荷予定を含む帳簿入力を読み、差の計算を実測した。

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
