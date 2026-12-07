---
title: "プレイブック 16 Autopilot-full ── 独立PRを自律管理する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 16 Autopilot-full |
| 何ができるか | 独立した変更を分け、実装者とは別に動作を検証し、条件がそろった対象だけ扱う。 |
| 使うとき | 検証から統合まで任せ、個々のPRの判定を取りながら進めるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Autopilot は「自動操縦」。Full は、承認範囲内で検査から統合まで進めるフル運用を表します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md) |

## 実演

### 実行環境

独立した2本の教材用PRを個人の非公開GitHubリポジトリで検証。

### コマンドの概要と意図

**コマンド概要**　独立した2件を並行で進め、担当とは別の検査を通して統合する。

**実行する理由**　実装した担当の自己確認だけで着地させず、各変更の実動作とCIが最新コミットで合格したことを確かめるためです。

公式手順ではCursorのクラウド担当が各PRを受け持ちます。Claude Codeでは担当を別々のworktreeに分けられます。教材ではこの分離に加え、後続のローカル検査と教材用PRで判断材料をそろえました。

**実務での入力例**

> `/pstack:poteto-mode` 名前整形と件数計算を、別々のブランチとPRで進めてください。
>
> 各変更を別の担当に実動作で検査させ、最新コミットのCIも確認してください。
>
> 対象はこの2件だけで、マージ前には私の承認を待ってください。

教材で実動作を確認する担当には、対象のコミットを開いた別のworktreeで `node --test` を実行し、観測したふるまいと判定を記録してもらいます。

実演で記録された呼び出しは `/pstack:swarm` です。 この対話では差分を分けるところまで進み、テスト実行は承認待ちで止まりました。

:::details 実演で使った入力（当時の記録）

下は情報を集めた対話の入力です。GitHubでのPR操作とCIの照合は、その後の教材用リポジトリで行いました。

> /pstack:swarm 教材の二つの独立変更をレビューします。固定版 swarm、interrogate、separate-before-serializing-shared-state、opening-a-pr、babysit、autopilot-full を参照し、各ローカルworktreeで変更とテストが分離されていることを実際に確認してください。可能なら実装者とは別の二人の読み取り担当に検査を分けて、結果を統合します。GitHubへの書き込みとマージは対象外なので未実施と明記。

:::

### コマンド実行後の流れ

![独立したPRは、検証から統合まで別々に追える。PR #14 整形。内部の空白を維持。独立判定と同じheadのCIを照合。承認後にMERGED。PR #15 計数。空は0件、2要素は2件。独立判定と同じheadのCIを照合。承認後にMERGED。](/images/pstack-blueprint/illustrations/topic-24-autopilot-full.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　対話で整形と計数を担当分け"] --> S2["2　独立したブランチからPRを作成"]
    S2 --> S3["3　各PRを別担当が確認しCIと照合"]
    S3 --> S4["4　承認後に2件を別々に統合"]
```

1. **対話で整形と計数を担当分け。** `/pstack:swarm` でローカルの整形と計数を独立担当へ振り分ける。このセッションはコマンドの実行権限で止まる。
2. **独立したブランチからPRを作成。** 作業ツリーと担当を分け、PR #14と#15を作る。
3. **各PRを別担当が確認しCIと照合。** OPENのうちに各headの別担当判定とCIを突き合わせる。
4. **承認後に2件を別々に統合。** 承認後に両headを指定して専用trunkへ統合する。

### 実行結果

後続のGitHub操作で確認した結果です。整形は内部空白を保持、計数は0件と2件を返すことを個別にPASSと判定。両方MERGEDになった。

**記録から抜粋（必要な項目を表示）**

```text
{"pr": 14, "head": "8a8d1be89dff6cf4e8b3908860eb9b1f3d456732", "ciRun": 46663574015, "checkedOut": "8a8d1be89dff6cf4e8b3908860eb9b1f3d456732", "independentVerdict": "PASS", "mergedAt": "2026-12-01T14:07:37Z"}
{"pr": 15, "head": "07e09c9117aa00d308b903925013ec8498bc090e", "ciRun": 46663581479, "checkedOut": "07e09c9117aa00d308b903925013ec8498bc090e", "independentVerdict": "PASS", "mergedAt": "2026-12-01T14:07:42Z"}
```

## 補足

2つの作業ツリーに分けたため、整形と計数を別々のPR・別々の検査で判断できる。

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
