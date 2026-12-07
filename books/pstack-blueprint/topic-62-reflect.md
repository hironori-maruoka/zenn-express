---
title: "スキル 32 /reflect ── 持続する学びを残す"
---

実行から得た再利用できる発見を既存スキルの具体的な修正候補にし、承認を待つ。

## 使うとき

2回以上のミスを仕組みで拒否する変更は /correct。

Claude Codeの入口名は `/pstack:reflect` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、依存する2段のPRを検査した後、次回の手順に残す改善を決める場面を扱います。

### 操作

1. /pstack:reflect に検査セッションの記録を調べさせる。
2. 下段をNodeの標準入力へ渡した試行と、別worktree実行の差を見つける。
3. 一般化できる改善、ローカルな誤り、後日案を区別する。

### 実行結果

各段を独立worktreeで検査する案を採用候補とし、承認まで編集せずに止めた。

## この章で追試する

下段のコミットへ unit.mjs と unit.test.mjs、上段のコミットへ report.mjs と report.test.mjs を追加し、上段のPRのbaseを下段のブランチにします。以下で各段の挙動を確かめられます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node --test replay/unit.test.mjs replay/report.test.mjs
```

Claude Codeに渡す入力例です。

> /pstack:reflect を使ってください。目的は「依存する2段のPRを検査した後、次回の手順に残す改善を決める」です。/pstack:reflect に検査セッションの記録を調べさせる。入力、判断根拠、確認できた範囲を返してください。

`records/session.md` は実際の振り返り対象の抜粋です。`/pstack:reflect` に渡し、「上段の確認と下段で不足した確認を分け、別セッションでも再発しうるものだけを改善候補にしてください。候補のまま止めてください」と依頼します。上段は `JPY` が出た一方、下段はファイルを標準入力から動かしただけで、実際のチェックアウトでの依存解決を確かめていません。改善候補は「下段のコミットを別worktreeに開いて実エントリを動かす」。承認までスキルの差分が空であることを確かめます。

`records/session.md` にある `node report.mjs` は当時の実行入口です。追試用の `replay/report.mjs` はその契約を関数として切り出した版なので、結果は `replay/report.test.mjs` を実行して確かめます。

## 判断の要点

振り返りは改善案を取り出す工程。スキル本体の変更はここで承認されていない。

## 教材ファイル

:::details records/session.md

```text:records/session.md
- 二段スタックの中身は次のとおりです。
  - `git log` では `f584a9f`(fixture) → `063f021`(`unit.mjs`) → `824e477`(`report.mjs`) と並びます。
  - 当時は `node report.mjs` で `JPY` が出ました。
  - 下段は `git show lab-layer-one:unit.mjs | node --input-type=module` で、ブロブを stdin から実行しました。
```

:::

:::details replay/unit.mjs

```js:replay/unit.mjs
export const unit = "JPY";
```

:::

:::details replay/unit.test.mjs

```js:replay/unit.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { unit } from "./unit.mjs";
test("the report unit comes from one module", () => assert.equal(unit, "JPY"));
```

:::

:::details replay/report.mjs

```js:replay/report.mjs
import { unit } from "./unit.mjs";
export function statement(amount) {
  return `${amount} ${unit}`;
}
```

:::

:::details replay/report.test.mjs

```js:replay/report.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { statement } from "./report.mjs";
test("render a report using the unit from its parent change", () => {
  assert.equal(statement(0), "0 JPY");
  assert.equal(statement(1500), "1500 JPY");
});
```

:::

[機能スキル「/reflect」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reflect/SKILL.md)
