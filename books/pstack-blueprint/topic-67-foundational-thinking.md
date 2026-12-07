---
title: "原則 02 foundational-thinking ── ロジックより先にデータを選ぶ"
---

型、アクセスパターン、共有の必要性を先に整理し、実装の判断を単純にする。

## 使うとき

過剰な将来対策を先に実装する必要はない。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、棚卸し差を計算する前に、何を記録し何を導くか決める場面を扱います。

### 操作

1. 受領・出庫・実棚の数を事実として分ける。
2. SKUを結合キーにし、差は実棚−帳簿でその場で計算する。
3. 入荷予定を混ぜた見込みは別の値として扱う。

### 実行結果

PENの差−2、PADの差＋1は元データから求まり、入荷予定6を実棚差に足さなかった。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

## 判断の要点

事実と派生値を分けた上で、どこにロジックが必要かを決める。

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

[原則「foundational-thinking」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-foundational-thinking/SKILL.md)
