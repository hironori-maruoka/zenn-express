---
title: "原則 16 separate-before-serializing-shared-state ── 共有の前に分離を試す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 16 separate-before-serializing-shared-state |
| 何ができるか | 並行作業の書き込み先や判断を分け、共有が必要な箇所だけ順番や調停を決める。 |
| 使うとき | 同じ作業場所や状態を共有すると、独立した作業まで順番待ちになるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Serializing はここでは処理を「順番に並べる」こと。Shared state は「共有状態」です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　2件のローカル差分を別の作業ツリーで検査する。

**実行する理由**　独立した変更を共通ブランチで競わせず、個別に作業と検証を進められるか判断するためです。

**実務での入力例**

> `/pstack:swarm` 整形と件数計算は独立していそうです。
>
> 別々の作業ツリーで差分とテストを確認し、共有ファイルを変更していないか調べてください。
>
> 統合の前に、それぞれの検証結果をまとめてください。

:::details 実演で使った入力（当時の記録）

> /pstack:swarm 教材の二つの独立変更をレビューします。固定版 swarm、interrogate、separate-before-serializing-shared-state、opening-a-pr、babysit、autopilot-full を参照し、各ローカルworktreeで変更とテストが分離されていることを実際に確認してください。可能なら実装者とは別の二人の読み取り担当に検査を分けて、結果を統合します。GitHubへの書き込みとマージは対象外なので未実施と明記。

:::

### コマンド実行後の流れ

![共有する前に、それぞれを単独で確かめる。整形の作業場所。内部の空白を保持。PR #14では独立した動作判定と同じheadのCIが合格。計数の作業場所。空は0、2要素は2。PR #15では独立した動作判定と同じheadのCIが合格。](/images/pstack-blueprint/illustrations/topic-81-separate-before-serializing-shared-state.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　整形・計数を分けるが初回検査は停止"] --> S2["2　抽出コピーごとに検査する"]
    S2 --> S3["3　後続PRで独立判定とCIを照合"]
```

1. **整形・計数を分けるが初回検査は停止。** `/pstack:swarm` で整形と計数を分ける。最初の対話ではBashの実行承認待ちで検査できなかった。
2. **抽出コピーごとに検査する。** 後続の担当は、それぞれの作業ツリーでの実行に先立ち、ローカルへ抽出したコピーで整形と計数の検査を個別に実行する。
3. **後続PRで独立判定とCIを照合。** 著者が別に作った2件の教材用PRで、各headの独立判定とCIを照合する。

### 実行結果

整形は内部空白を保持し、計数は空配列0件と要素2件を別々に確認した。追試のPR #14・#15も独立に合格。

**教材の検査ログ（抜粋）**

```text
{"formatted":"a  b","unicodePreserved":true,"pass":2}
{"empty":0,"two":2,"pass":2}
```

## 補足

整形処理と件数処理の変更は互いに依存しない。別の作業ツリーとコミットで検査した。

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
