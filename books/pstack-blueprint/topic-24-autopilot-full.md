---
title: "プレイブック 16 Autopilot-full ── 独立PRを自律管理する"
---

独立した変更を分け、実装者とは別に動作を検証し、条件がそろった対象だけ扱う。

## 使うとき

依存する変更の採点や出荷判断はベースからの順序が必要。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、名前整形と件数計算を独立して開発・検査・統合する場面を扱います。

### 操作

1. 作業ツリーと担当を分け、PR #14と#15を作る。
2. OPENのうちに各headの別担当判定とCIを突き合わせる。
3. 承認後に両headを指定して専用trunkへ統合する。

### 実行結果

整形は内部空白を保持、計数は0件と2件を返すことを個別にPASSと判定。両方MERGEDになった。

## この章で追試する

以下は整形・計数を個別に確かめるローカル検査です。PRを試す場合は自分の検証用リポジトリでブランチを分け、CIログには git rev-parse HEAD の結果を記録します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node checks/format-probe.mjs
node checks/count-probe.mjs
```

GitHub側の結果は、自分の検証用非公開リポジトリでPRを作成したあと、次のように現行headを記録して照合します。説明中の番号は実演記録の番号です。

```bash
gh pr view "$PR_NUMBER" --json headRefOid,baseRefName,state
gh pr checks "$PR_NUMBER"
```

`records/exact-head.tsv` は個人用リポジトリで記録した照合値の抜粋です。`headRefOid` とCIが表示した `CHECKED_OUT_SHA` を行ごとに比較できます。

`records/exact-head.tsv` の2件は同じbase `proof/98-main` を持ちます。整形の独立担当は `node --test format.test.mjs`、計数の独立担当は `node --test count.test.mjs` を対象headで実行しました。どちらもOPEN時点でCIと独立判定がそろい、リポジトリ所有者の承認に基づいて同一headを指定して統合しました。

教材をCIで試す場合は、`checks/` の担当ファイルと `*-probe.test.mjs` を同じ位置に置きます。Actionsの `node --test` がテスト用の入口を検出し、単独で実行したNode検査と同じアサーションを評価します。

## 判断の要点

一方の成功を他方へ流用せず、各PRの組ごとに証拠をそろえる。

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

[プレイブック「Autopilot-full」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)
