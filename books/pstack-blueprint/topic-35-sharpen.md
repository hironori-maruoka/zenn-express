---
title: "スキル 05 /sharpen ── 依頼文を具体化する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 05 `/sharpen` |
| 何ができるか | 対象範囲を保って、根拠、調べ方、確認条件を依頼文に加える。 |
| 使うとき | 依頼文の範囲や合格条件が曖昧で、実行前に具体化するとき。 |
| 呼び出し方 | `/pstack:sharpen` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Sharpen は「研ぐ」、比喩では「曖昧なものを明確にする」。ここでは依頼文を具体化します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/sharpen/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　曖昧な調査依頼に対象と合格条件を足す。

**実行する理由**　次の担当に渡す前に、単一スナップショットを読む仕事と、その調査が終わった条件を明らかにするためです。

**実務での入力例**

> `/pstack:sharpen` 「棚卸し差を見たいので、在庫CLIを調べて」という依頼を具体化してください。
>
> 対象は手元のスナップショット1件で、実装は依頼しません。
>
> 完了を判断できる依頼文だけを返してください。

:::details 実演で使った入力（当時の記録）

> /pstack:sharpen 依頼文は『棚卸しの差が見えるようにしたい。まずこの在庫CLIの現状を調べて』です。対象はこの単一スナップショット。まだ変更は頼んでいません。調査を頼むプロンプトを仕上げてください。調査や修正自体はまだ依頼していません。

:::

### コマンド実行後の流れ

![棚卸しの相談に、範囲と確かめ方を足す。元の相談。棚卸しの差を見えるように。対象を絞る。単一スナップショットの調査。実測の証拠。手計算・別集計・CLIを照合。](/images/pstack-blueprint/illustrations/topic-35-sharpen.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　曖昧な依頼と対象範囲を渡す"] --> S2["2　手計算・CLI・証拠の条件を加える"]
    S2 --> S3["3　必須条件と今後の提案を分ける"]
```

1. **曖昧な依頼と対象範囲を渡す。** /pstack:sharpen に元の依頼と単一スナップショットの範囲を渡す。
2. **手計算・CLI・証拠の条件を加える。** 手計算、CLI出力、報告する証拠を入れた依頼文を返させる。
3. **必須条件と今後の提案を分ける。** あとで行う提案が今回の必須条件に混じっていないかを見る。

### 実行結果

単一スナップショット・実測・手計算・報告の証拠が入った。比較試作は将来の提案に残った。

**当時の応答（抜粋）**

```text
- データを SKU ごとに手計算し、`jq` などの別経路で独立に再集計します。
- 手計算と `jq` による独立再計算の結果が、CLI の出力や試作の出力と一致するかどうか。
> 棚卸しの差(帳簿と実地カウントのズレ)を見えるようにしたい。今回は調査だけを依頼する。変更や実装はまだ頼まない。対象はこの単一スナップショットだけ。
```

## 補足

PENは照合用の品目コード。単一スナップショットの数値を手計算とCLIで比較する依頼にした。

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
