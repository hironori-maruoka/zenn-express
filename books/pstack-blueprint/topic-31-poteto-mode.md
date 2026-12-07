---
title: "スキル 01 /poteto-mode ── 依頼から手順を選ぶ"
---

目的、進め方、検証をそろえ、依頼に適したプレイブックを選ぶ。

## 使うとき

選んだ手順はファイルの参照と固有の行動で確かめる。

Claude Codeの入口名は `/pstack:poteto-mode` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、「棚卸し差が見えるように」という依頼の入口を選ぶ場面を扱います。

### 操作

1. /pstack:poteto-mode で現行計算と入荷予定の扱いを確かめたいと伝える。
2. 選択したプレイブックと参照ファイルを確認する。
3. CLIの事実と改修提案を分けて受け取る。

### 実行結果

Investigationが選ばれ、PENの差−2と、入荷予定6を含まないことが示された。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

Claude Codeに渡す入力例です。

> /pstack:poteto-mode を使ってください。目的は「「棚卸し差が見えるように」という依頼の入口を選ぶ」です。/pstack:poteto-mode で現行計算と入荷予定の扱いを確かめたいと伝える。入力、判断根拠、確認できた範囲を返してください。

## 判断の要点

どの仕事として扱われたかが分かると、依頼の曖昧さが無断の実装変更につながっていないか判断できる。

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

[機能スキル「/poteto-mode」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md)
