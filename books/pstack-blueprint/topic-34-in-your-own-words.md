---
title: "スキル 04 /in-your-own-words ── 依頼を言い直す"
---

目的と制約を自分の言葉に戻し、意味を決める前に不明な点を示す。

## 使うとき

依頼文そのものを作り直すときは /sharpen。

Claude Codeの入口名は `/pstack:in-your-own-words` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、「棚卸しの差を見たい」の意味を実装前にすり合わせる場面を扱います。

### 操作

1. 元の依頼と現場で伝えたいことを渡す。
2. /pstack:in-your-own-words に目的、対象、不明な点を返させる。
3. 入荷予定の扱いがまだ決まっていないか確認する。

### 実行結果

帳簿と実棚の差を現場へ伝える目的に整理し、入荷予定を含むかは未確認と返した。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

Claude Codeに渡す入力例です。

> /pstack:in-your-own-words を使ってください。目的は「「棚卸しの差を見たい」の意味を実装前にすり合わせる」です。元の依頼と現場で伝えたいことを渡す。入力、判断根拠、確認できた範囲を返してください。

追試に使う元の依頼文（操作用に短縮）を、上のスキル名と一緒に渡します。

> 棚卸しの差が見えるようにしたい。現場の担当へ帳簿と実棚の違いを伝えたい。入荷予定を差に含むかはまだ決めていない。

目的は帳簿と実棚の差を見せること。入荷予定を含めるかは保留として返れば合格です。

## 判断の要点

言い直した内容にずれがあれば、その場で直してから作業を渡せる。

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

[機能スキル「/in-your-own-words」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/in-your-own-words/SKILL.md)
