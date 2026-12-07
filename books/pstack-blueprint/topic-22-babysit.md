---
title: "プレイブック 14 Babysit ── PRを見守る"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 14 Babysit |
| 何ができるか | 開いているPRに付き添い、競合・レビュー・CIを確認する。差分に起因する失敗を直したら、同じPRの最新コミットを再確認する。 |
| 使うとき | 作成済みのPRの状態、CI、レビューを継続して確認するとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Babysit は「付き添って見守る」。この手順ではCIやレビューの変化を追います。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/babysit.md) |

## 実演

### 実行環境

教材用の非公開GitHubリポジトリ。pstack同梱の監視器をBunで起動。

### コマンドの概要と意図

**コマンド概要**　整形PRを継続監視し、今回の差分が原因のCI失敗を解消する。

**実行する理由**　失敗の原因を実際の差分と照合し、修正後の最新コミットがレビューできる状態か判断するためです。

この例と当時の実演では `drive` を使います。現在の状態を一度だけ確認したい場合は `check` を選べます。GitHubでは同梱の監視ツールを `--status-only` で呼ぶモードです。

**実務での入力例**

> `/pstack:poteto-mode` 整形PR #1 を drive モードで監視し、最新コミットのCIを確認してください。
>
> 今回の整形差分が原因の失敗だけを直してください。検査が通れば同じブランチにpushして構いません。
>
> 他の失敗や競合は報告し、レビューへの返信とマージは保留してください。

### 実演で確認できた端末操作

端末でpstack同梱の監視ツール `watch-pr` を使い、`drive` で整形PR（#1）を監視しました。起動行の全文は記録から確認できません。固定版ではBunから起動します。 [同梱の起動ファイル](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/scripts/watch-pr/watch-pr)

### コマンド実行後の流れ

この実演の対象は、名前の前後の空白を取る変更の **PR #1** です。PR番号は同じまま、修正をpushするとPRの最新コミット（head）が変わります。Babysitの `drive` では、そのPRの状態を見て、止まった理由に対応し、新しいheadで判定を取り直します。

![Babysitは、同じPRの状態を追い直す。PR #1を監視。81ce7d4 · CI失敗。BLOCKERで監視を停止。差分を直してpush。人が前後の空白だけ除去。同じPRのheadが更新。もう一度監視。8a8d1be · CI合格。READY、PRはOPEN。](/images/pstack-blueprint/illustrations/topic-22-babysit.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　監視ツール：整形PR #1 を照会"] --> S2["2　旧headのCI失敗を読む"]
    S2 --> S3["3　監視ツール：BLOCKERを返して終了"]
    S3 --> S4["4　実演の操作側：整形だけを直してpush"]
    S4 --> S5["5　同じPRを監視し直す：新headのCI合格"]
    S5 --> S6["6　監視ツール：CI合格を確認しREADY"]
    classDef blocked fill:#f8dede,stroke:#993b45,color:#42191e
    classDef ready fill:#dcf4e8,stroke:#287052,color:#163728
    class S3 blocked
    class S6 ready
```

1. **監視する対象を決める。** `drive` でPR #1を監視します。追う対象は一つのPRです。
2. **失敗を旧headに結び付ける。** 監視ツールは、旧head `81ce7d4` のGitHub Actionsジョブ `practice` が失敗していたことを読みました。同じheadのローカル教材ではNode.jsのテストが2件中1件失敗し、期待値は `'room  A'`、実際は `'  room  A  '` でした。前後の空白が残ったことが失敗の原因です。
3. **監視ツールが手を止める。** `watch-pr` は `BLOCKER / failing-checks` と終了コード4を返して、その回の監視を終えました。ここで失敗を見つけて伝えるのは監視ツールの仕事です。
4. **PRの差分を直す。** 実演の操作側で、名前の前後の空白だけを取る修正を、同じPRのブランチにpushしました。名前の途中に並ぶ空白は残します。
5. **新headの検査結果を取り直す。** 同じPR #1に対して監視を再開しました。新head `8a8d1be` のGitHub Actionsジョブ `practice` は成功と記録されていました。同じheadのローカル教材でもNode.jsのテストが2件とも合格しました。
6. **引き渡せる状態を確認する。** 監視ツールは、競合なし、未解決のスレッドなし、CI合格を確認して `READY` と終了コード0を返しました。この時点でPRは `OPEN` です。マージの判断はここで操作者に戻ります。

### 実行結果

| PR #1のhead | GitHub Actionsのpracticeジョブ | 同じheadのローカルテスト | 監視ツールの判定 |
| --- | --- | --- | --- |
| 修正前 `81ce7d4` | run `46661186456`、失敗 | 2件中1件失敗 | `BLOCKER / failing-checks`、終了コード4 |
| 修正後 `8a8d1be` | run `46661839672`、成功 | 2件とも合格 | `READY`、終了コード0。PRは `OPEN` |

**記録から抜粋（必要な項目を表示）**

```text
{"kind": "BLOCKER", "terminal": true, "exitCode": 4}
{"kind": "READY", "terminal": true, "exitCode": 0}
```

## 補足

`watch-pr` はpstackに同梱されたPR監視ツールです。`BLOCKER` は作業を妨げる条件を発見した状態、`READY` は監視ツールが確認する条件がそろった状態です。

:::details records/checks.txt

```text:records/checks.txt
run 46661186456
CHECKED_OUT_SHA=81ce7d44ca43c687b9ea9fef880810115b938232
local tests on the same head:
test: format trims the outside while preserving internal whitespace
+ '  room  A  '
- 'room  A'
tests 2, failed 1; watch-pr: BLOCKER / failing-checks

run 46661839672
CHECKED_OUT_SHA=8a8d1be89dff6cf4e8b3908860eb9b1f3d456732
local tests on the same head: tests 2, failed 0; watch-pr: READY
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

:::details after/foundation.test.mjs

```js:after/foundation.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";

test("synthetic test runner is connected", () => assert.equal([1, 2].length, 2));
```

:::

:::details after/format.test.mjs

```js:after/format.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { format } from "./format.mjs";

test("format trims the outside while preserving internal whitespace", () => {
  assert.equal(format("  room  A  "), "room  A");
});
```

:::

:::details after/format.mjs

```js:after/format.mjs
export function format(name) {
  return String(name).trim();
}
```

:::

:::details before/foundation.test.mjs

```js:before/foundation.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";

test("synthetic test runner is connected", () => assert.equal([1, 2].length, 2));
```

:::

:::details before/format.test.mjs

```js:before/format.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { format } from "./format.mjs";

test("format trims the outside while preserving internal whitespace", () => {
  assert.equal(format("  room  A  "), "room  A");
});
```

:::

:::details before/format.mjs

```js:before/format.mjs
export function format(name) {
  return String(name);
}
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
