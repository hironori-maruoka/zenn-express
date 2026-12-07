---
title: "スキル 05 /sharpen ── 依頼文を具体化する"
---

対象範囲を保って、根拠、調べ方、確認条件を依頼文に加える。

## 使うとき

同じ言葉が別の業務概念を表している疑いには /reframe。

Claude Codeの入口名は `/pstack:sharpen` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、棚卸し調査の依頼を、後から合格を判定できる文にする場面を扱います。

### 操作

1. /pstack:sharpen に元の依頼と単一スナップショットの範囲を渡す。
2. 手計算、CLI出力、報告する証拠を入れた依頼文を返させる。
3. あとで行う提案が今回の必須条件に混じっていないかを見る。

### 実行結果

単一スナップショット・実測・手計算・報告の証拠が入った。比較試作は将来の提案に残った。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node fixture/cli.mjs fixture/data/snapshot.json
```

Claude Codeに渡す入力例です。

> /pstack:sharpen を使ってください。目的は「棚卸し調査の依頼を、後から合格を判定できる文にする」です。/pstack:sharpen に元の依頼と単一スナップショットの範囲を渡す。入力、判断根拠、確認できた範囲を返してください。

追試に使う元の依頼文（操作用に短縮）を、上のスキル名と一緒に渡します。

> 棚卸しの差が見えるようにしたい。まずこの在庫CLIの現状を調べて。対象はこの単一スナップショット。調査は読み取り専用で、今回は依頼文を作るところまでです。PENは実行結果と手計算を比較し、入力・CLI出力・差の根拠を報告させてください。

対象は1時点。期待する証拠はPENの帳簿10、実棚8、差−2とその算出過程です。将来の複数時点比較は条件に加えません。

## 判断の要点

頼む範囲を保ちながら、担当が確認結果を出せるところまで言葉を具体化する。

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

[機能スキル「/sharpen」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/sharpen/SKILL.md)
