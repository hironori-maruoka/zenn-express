---
title: "プレイブック 13 Opening a PR ── PRを開く"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 13 Opening a PR |
| 何ができるか | 差分、目的、根拠となる検査結果を整え、対象とベースが正しいPRを作る。 |
| 使うとき | 変更をPRとして提出し、受け手が対象と検査の根拠を確認できるようにするとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | PR は pull request（変更の取り込みを依頼すること）の略。Opening はそれを開く操作です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) |

## 実演

### 実行環境

教材用の非公開GitHubリポジトリで整形と計数の変更を分けた。

### コマンドの概要と意図

**コマンド概要**　独立した変更を別々のPRとして出す準備をする。

**実行する理由**　整形と計数を別々に検査し、どちらかに問題があっても他方のレビューを進められるようにするためです。

**実務での入力例**

> `/pstack:poteto-mode` 名前の整形と件数計算を別々にレビューに出したいです。
>
> 各PRのベースを示し、理由・変更内容・影響範囲・検証結果を短くまとめてください。
>
> 私が承認したらpushし、2件をレビュー可能な状態で作成してください。

実演で記録された呼び出しは `/pstack:swarm` です。

:::details 実演で使った入力（当時の記録）

下は情報を集めた対話の入力です。GitHubでのPR操作とCIの照合は、その後の教材用リポジトリで行いました。

> /pstack:swarm 教材の二つの独立変更をレビューします。固定版 swarm、interrogate、separate-before-serializing-shared-state、opening-a-pr、babysit、autopilot-full を参照し、各ローカルworktreeで変更とテストが分離されていることを実際に確認してください。可能なら実装者とは別の二人の読み取り担当に検査を分けて、結果を統合します。GitHubへの書き込みとマージは対象外なので未実施と明記。

:::

### コマンド実行後の流れ

![二つの変更を、それぞれ独立したPRで開く。整形。PR #1 → main。現行headとCIの対象SHAを照合。計数。PR #2 → main。現行headとCIの対象SHAを照合。](/images/pstack-blueprint/illustrations/topic-21-opening-a-pr.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　対話で2変更を分担する"] --> S2["2　2件とも取り込み先をmainにする"]
    S2 --> S3["3　著者が2件のPRを作る"]
    S3 --> S4["4　PR先端とCIの検査対象を照合"]
```

1. **対話で2変更を分担する。** `/pstack:swarm` でローカルの整形と計数を独立担当へ振り分ける。このセッションはコマンドの実行権限で止まる。
2. **2件とも取り込み先をmainにする。** 整形は `field/format`、計数は `field/count` のブランチを使い、取り込み先はどちらも `main` としました。2件を独立した差分としてレビューできます。
3. **著者が2件のPRを作る。** 同じ個人の非公開リポジトリで、別々のPRを作る。
4. **PR先端とCIの検査対象を照合。** `gh pr view` で得たPRの最新コミットと、CIログの `CHECKED_OUT_SHA` を比較します。整形PR #1は、作成時の `81ce7d4` でCIが失敗し、後続の修正で `8a8d1be` に更新されました。下の抜粋は整形PRの修正後と、計数PRの現行コミットの検査記録です。

### 実行結果

後続のGitHub操作では整形をPR #1、計数をPR #2として開きました。照合時に両PRの最新コミットと、CIが実際に検査したコミットが一致しました。 [整形PRの失敗から再確認まで](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-22-babysit)

**記録から抜粋（必要な項目を表示）**

```text
{"pr": 1, "headRefOid": "8a8d1be89dff6cf4e8b3908860eb9b1f3d456732", "checkedOut": "8a8d1be89dff6cf4e8b3908860eb9b1f3d456732"}
{"pr": 2, "headRefOid": "07e09c9117aa00d308b903925013ec8498bc090e", "checkedOut": "07e09c9117aa00d308b903925013ec8498bc090e"}
```

## 補足

`headRefOid` はPRの現行コミット。CIの `CHECKED_OUT_SHA` と対応させるために使用した。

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
