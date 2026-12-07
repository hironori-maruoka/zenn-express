---
title: "プレイブック 01 Investigation ── 調査"
---

第2部は、プレイブック・スキル・原則の各章で、操作から結果まで確かめます。

コードや資料を読み、不明点の根拠を示して回答する。参照箇所、実行で確かめた内容、仮説を分ける。

## 使うとき

修正依頼なら原因を調べた後に変更の工程へ進む。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、棚卸しの差が入荷予定を含むかを、読み取り専用で調べる場面を扱います。

### 操作

1. PENの受領12、出庫2、実棚8、入荷予定6を在庫CLIに入力する。
2. 帳簿を更新する分岐と、出力に出る差を手計算で照合する。
3. 計算方法と、差が出た業務上の理由を別々に報告する。

### 実行結果

PENは帳簿10・実棚8・差−2で、PADの差は＋1だった。入荷予定6は帳簿に加わらなかった。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

## 判断の要点

この入力から確定できるのは差の定義。数量の差が生じた業務上の理由には別の証拠が要る。

## 教材ファイル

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

[プレイブック「Investigation」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/investigation.md)
