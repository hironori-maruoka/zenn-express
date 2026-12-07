---
title: "スキル 08 /how ── 処理の流れを説明する"
---

読み取り専用の担当にコードの調査を依頼し、入口から結果まで出典付きで説明する。

## 使うとき

その実装になった理由の調査は /why。

Claude Codeの入口名は `/pstack:how` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、棚卸しCLIがどこから値を取り、どの順に差を計算するか説明する場面を扱います。

### 操作

1. /pstack:how にCLIの入口から出力までを追わせる。
2. 帳簿更新、実棚の参照、差の計算の順を読む。
3. PENの値を代入して説明と実行結果を照合する。

### 実行結果

受領12・出庫2→帳簿10、実棚8→差−2。予定6が帳簿に入らない分岐も示された。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

Claude Codeに渡す入力例です。

> /pstack:how を使ってください。目的は「棚卸しCLIがどこから値を取り、どの順に差を計算するか説明する」です。/pstack:how にCLIの入口から出力までを追わせる。入力、判断根拠、確認できた範囲を返してください。

## 判断の要点

処理を追う説明は、設計の選択理由を後から調べる材料にもなる。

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

[機能スキル「/how」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/how/SKILL.md)
