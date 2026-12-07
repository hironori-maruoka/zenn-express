---
title: "原則 16 separate-before-serializing-shared-state ── 共有の前に分離を試す"
---

並行作業の書き込み先や判断を分け、共有が必要な箇所だけ順番や調停を決める。

## 使うとき

分離できない実際の不変条件だけを共有の理由にする。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、名前整形と件数計算を、共通ブランチに置く前に本当に依存するか確かめる場面を扱います。

### 操作

1. 二つの変更を別worktreeへ置く。
2. 整形だけ、計数だけでテストを実行する。
3. 両者が独立に判定できたら別PRにする。

### 実行結果

整形は内部空白を保持し、計数は空配列0件と要素2件を別々に確認した。追試のPR #14・#15も独立に合格。

## この章で追試する

以下は整形・計数を個別に確かめるローカル検査です。PRを試す場合は自分の検証用リポジトリでブランチを分け、CIログには git rev-parse HEAD の結果を記録します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node checks/format-probe.mjs
node checks/count-probe.mjs
```

`records/exact-head.tsv` は個人用リポジトリで記録した照合値の抜粋です。`headRefOid` とCIが表示した `CHECKED_OUT_SHA` を行ごとに比較できます。

自分の教材で作業場所を分けるときは、空の検証リポジトリを初期化し、基点をコミットします。基点で `git worktree add -b lesson/format ../pstack-format HEAD` と `git worktree add -b lesson/count ../pstack-count HEAD` を個別に実行します。整形worktreeに `checks/format*.mjs`、計数worktreeに `checks/count*.mjs` を置き、担当分だけコミットします。

それぞれ別担当へ「このフォルダーの担当ファイルと `git rev-parse HEAD` の値を報告し、整形なら `node checks/format-probe.mjs`、計数なら `node checks/count-probe.mjs` を単独で実行してください。終了結果と合否だけを返してください」と渡します。整形の期待値は内部空白の保持と日本語文字、計数は0件と2件です。

教材をCIで試す場合は、`checks/` の担当ファイルと `*-probe.test.mjs` を同じ位置に置きます。Actionsの `node --test` がテスト用の入口を検出し、単独で実行したNode検査と同じアサーションを評価します。

## 判断の要点

一緒に扱う必要がなければ、待ち合わせや衝突のための仕組みを増やさずに済む。

## 教材ファイル

:::details checks/count-probe.test.mjs

```js:checks/count-probe.test.mjs
import "./count-probe.mjs";
```

:::

:::details checks/format-probe.test.mjs

```js:checks/format-probe.test.mjs
import "./format-probe.mjs";
```

:::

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
14	proof/98-format	proof/98-main	8a8d1be89dff6cf4e8b3908860eb9b1f3d456732	8a8d1be89dff6cf4e8b3908860eb9b1f3d456732	46663574015	PASS	2026-12-01T14:07:27.9981309Z	2026-12-01T14:07:37Z
15	proof/98-count	proof/98-main	07e09c9117aa00d308b903925013ec8498bc090e	07e09c9117aa00d308b903925013ec8498bc090e	46663581479	PASS	2026-12-01T14:07:29.2681777Z	2026-12-01T14:07:42Z
```

:::

:::details checks/format.mjs

```js:checks/format.mjs
export const format = (name) => String(name).trim();
```

:::

:::details checks/count.mjs

```js:checks/count.mjs
export const count = (rows) => rows.length;
```

:::

:::details checks/format-probe.mjs

```js:checks/format-probe.mjs
import assert from "node:assert/strict";
import {format} from "./format.mjs";
const nonAscii = String.fromCodePoint(26085,26412,35486);
assert.equal(format("  a  b  "),"a  b");
assert.equal(format(" "+nonAscii+" "),nonAscii);
console.log(JSON.stringify({formatted:"a  b",unicodePreserved:true,pass:2}));
```

:::

:::details checks/count-probe.mjs

```js:checks/count-probe.mjs
import assert from "node:assert/strict";
import {count} from "./count.mjs";
assert.equal(count([]),0);
assert.equal(count(["x","y"]),2);
console.log(JSON.stringify({empty:0,two:2,pass:2}));
```

:::

[原則「separate-before-serializing-shared-state」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md)
