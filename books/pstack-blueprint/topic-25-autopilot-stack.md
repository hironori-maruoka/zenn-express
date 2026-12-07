---
title: "プレイブック 17 Autopilot-stack ── 依存PRを検証して渡す"
---

依存するPRを下から検証し、根拠と停止点を示して未マージで引き渡す。

## 使うとき

検証済みの範囲を実際に出荷するのは別の Shipping。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、帳票が通貨定数に依存することをPRのbaseにも反映する場面を扱います。

### 操作

1. 下段 #16 は proof/99-main、上段 #17 は proof/99-unit をbaseにする。
2. 下段のunitと上段のreportを別worktreeで検査する。
3. 両PRがOPENの状態で、独立判定と現行headのCIを引き渡す。

### 実行結果

下段はJPY、上段は0 JPYと1500 JPYを返し、双方PASS。未マージの時点を記録した。

## この章で追試する

下段のコミットへ unit.mjs と unit.test.mjs、上段のコミットへ report.mjs と report.test.mjs を追加し、上段のPRのbaseを下段のブランチにします。以下で各段の挙動を確かめられます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node --test replay/unit.test.mjs replay/report.test.mjs
```

GitHub側の結果は、自分の検証用非公開リポジトリでPRを作成したあと、次のように現行headを記録して照合します。説明中の番号は実演記録の番号です。

```bash
gh pr view "$PR_NUMBER" --json headRefOid,baseRefName,state
gh pr checks "$PR_NUMBER"
```

`records/exact-head.tsv` は個人用リポジトリで記録した照合値の抜粋です。`headRefOid` とCIが表示した `CHECKED_OUT_SHA` を行ごとに比較できます。

引き渡しの合格条件は、上段のbaseが下段ブランチ、下段のbaseが検証用trunkであり、両方のheadについて独立判定PASS、CI成功、PRがOPENであることです。`records/exact-head.tsv` の観察時刻は日本時間23:07:30と23:07:32。ここを引き渡しの区切りとして記録しました。

上段の `replay/report.mjs` は下段の `replay/unit.mjs` を利用します。下段のブランチで `node --test replay/unit.test.mjs` が通ってから上段を作り、上段では `node --test replay/report.test.mjs` も通ることを確認します。

## 判断の要点

下段が単独で正しいことと、上段が依存元を使って正しいことを別々に検査する。

## 教材ファイル

:::details .github/workflows/verify.yml

```yaml:.github/workflows/verify.yml
name: verify
on:
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  practice:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: |
          printf 'CHECKED_OUT_SHA=%s\n' "$(git rev-parse HEAD)"
          node --test
```

:::

:::details records/exact-head.tsv

```text:records/exact-head.tsv
PR	branch	base	headRefOid	CHECKED_OUT_SHA	CI run	独立判定	OPEN確認時刻 (UTC)	統合時刻 (UTC)
16	proof/99-unit	proof/99-main	fa019db242e010fe056697967c78a4546d1c4dac	fa019db242e010fe056697967c78a4546d1c4dac	46663591333	PASS	2026-12-01T14:07:30.5974137Z	引き渡し時点は未統合
17	proof/99-report	proof/99-unit	2c624700f618bd4fbdd6a1a52f9da2d575259e08	2c624700f618bd4fbdd6a1a52f9da2d575259e08	46663601256	PASS	2026-12-01T14:07:32.9756395Z	引き渡し時点は未統合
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

[プレイブック「Autopilot-stack」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-stack.md)
