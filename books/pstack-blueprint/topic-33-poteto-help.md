---
title: "スキル 03 /poteto-help ── 使い始めの案内"
---

したい仕事から入口となる手順やスキルを選び、次に送る文を示す。

## 使うとき

現在の処理を実際に調べるには /how や Investigation を使う。

Claude Codeの入口名は `/pstack:poteto-help` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、棚卸しの現状を調べる入口を、案内だけで見つける場面を扱います。

### 操作

1. /pstack:poteto-help に在庫差を確かめたいと伝える。
2. 案内に出る操作と調査手順を読む。
3. /pstack:poteto-mode に渡す依頼を考える。

### 実行結果

入口とInvestigationの使い分けが確認できた。案内はファイルの変更を伴わなかった。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

Claude Codeに渡す入力例です。

> /pstack:poteto-help を使ってください。目的は「棚卸しの現状を調べる入口を、案内だけで見つける」です。/pstack:poteto-help に在庫差を確かめたいと伝える。入力、判断根拠、確認できた範囲を返してください。

案内を要約すると「既存処理を知りたい場合は、まず `/pstack:how` で仕組みを調べる」です。次に送る例は「`/pstack:how` この在庫CLIの入力、帳簿と実棚の計算、入荷予定の扱いを根拠のファイルとともに説明してください」。変更なしで入力を補いながら実行で確かめる依頼なら、`/pstack:poteto-mode` に「在庫差の現行仕様を読み取り専用で調査し、PENのCLI出力と手計算を比べて」と渡すと、選んだ手順と実行結果を観察できます。

## 判断の要点

案内は一覧を読む場面より、次にどんな指示を出すか選ぶ場面で役立つ。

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

[機能スキル「/poteto-help」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-help/SKILL.md)
