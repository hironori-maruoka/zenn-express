---
title: "スキル 06 /reframe ── 問題を捉え直す"
---

似て見える別問題を分け、出典を確認した用語で依頼を書き直す。

## 使うとき

選択肢の試作や採点は別途 /arena で行う。

Claude Codeの入口名は `/pstack:reframe` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、「在庫差」の中に棚卸し差と入荷後の見込みが混ざる問題を整理する場面を扱います。

### 操作

1. /pstack:reframe に帳簿10、実棚8、入荷予定6を渡す。
2. 教材の入力と集計コードを見て指標の意味を別々に定める。
3. 改稿した依頼で、棚卸差異と見込在庫を使い分ける。

### 実行結果

実棚8と帳簿10の差と、入荷予定を扱う見込在庫に別名を付けた。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

Claude Codeに渡す入力例です。

> /pstack:reframe を使ってください。目的は「「在庫差」の中に棚卸し差と入荷後の見込みが混ざる問題を整理する」です。/pstack:reframe に帳簿10、実棚8、入荷予定6を渡す。入力、判断根拠、確認できた範囲を返してください。

この教材で付けた呼び名は二つです。棚卸差異は「実棚−帳簿」で、PENなら8−10=−2。見込在庫は「帳簿にまだ反映されていない入荷予定も考慮する別の指標」で、帳簿基準に限った例なら10＋6=16です。現行CLIが返すのは前者です。改稿した依頼は「単一時点で棚卸差異を現行どおり出し、入荷予定を別の表示にする案と確認方法を示してください」。この言い換えで、入荷予定6を差−2へ混ぜずに話せます。

## 判断の要点

問題を違う言葉で分けると、計算・UI・説明文のどこを変えるか判断できる。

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

[機能スキル「/reframe」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reframe/SKILL.md)
