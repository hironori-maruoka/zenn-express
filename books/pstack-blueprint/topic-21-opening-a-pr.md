---
title: "プレイブック 13 Opening a PR ── PRを開く"
---

差分、目的、根拠となる検査結果を整え、対象とベースが正しいPRを作る。

## 使うとき

作成後にCIと指摘を追うのは Babysit の仕事になる。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、名前整形と件数計算の変更を別のPRとして出す場面を扱います。

### 操作

1. 独立した field/format と field/count のブランチを用意する。
2. 同じ個人の非公開リポジトリで、別々のPRを作る。
3. gh pr view の headRefOid とCIログの CHECKED_OUT_SHA を比較する。

### 実行結果

整形はPR #1、計数は#2。計数のhead 07e09c9 は実際のCIチェックアウトと一致した。

## この章で追試する

以下は整形・計数を個別に確かめるローカル検査です。PRを試す場合は自分の検証用リポジトリでブランチを分け、CIログには git rev-parse HEAD の結果を記録します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node checks/format-probe.mjs
node checks/count-probe.mjs
```

非公開の検証用リポジトリを用意し、追試用ブランチで合格したコミットを作った場合の例です。必要に応じて base のブランチ名を合わせます。

```bash
git push -u origin field/count
gh pr create --base main --head field/count --title "Count rows" --body "Run node checks/count-probe.mjs"
gh pr view --json number,headRefOid,state
```

`records/exact-head.tsv` は個人用リポジトリで記録した照合値の抜粋です。`headRefOid` とCIが表示した `CHECKED_OUT_SHA` を行ごとに比較できます。

各ブランチでテストと教材の `.github/workflows/verify.yml` をpushし、`gh pr create --base main --head field/format` と `gh pr create --base main --head field/count` でそれぞれPRを開きます。`gh run view "$RUN_ID" --log | grep CHECKED_OUT_SHA` と `gh pr view "$PR_NUMBER" --json headRefOid` を比較してください。独立した2件の実演記録では各PRのheadとCIのチェックアウトSHAが一致しました。

教材をCIで試す場合は、`checks/` の担当ファイルと `*-probe.test.mjs` を同じ位置に置きます。Actionsの `node --test` がテスト用の入口を検出し、単独で実行したNode検査と同じアサーションを評価します。

## 判断の要点

PR作成時には、どの変更をどの検査で判断できるかを受け手に渡す。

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
1	field/format	main	8a8d1be89dff6cf4e8b3908860eb9b1f3d456732	8a8d1be89dff6cf4e8b3908860eb9b1f3d456732	46661839672	対象外		
2	field/count	main	07e09c9117aa00d308b903925013ec8498bc090e	07e09c9117aa00d308b903925013ec8498bc090e	46661190759	対象外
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

[プレイブック「Opening a PR」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md)
