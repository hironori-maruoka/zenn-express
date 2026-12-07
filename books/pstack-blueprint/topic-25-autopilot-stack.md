---
title: "プレイブック 17 Autopilot-stack ── 依存PRを検証して渡す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 17 Autopilot-stack |
| 何ができるか | 依存するPRを下から検証し、根拠と停止点を示して未マージで引き渡す。 |
| 使うとき | 前の変更を土台にする複数のPRを積み、下段から検証して引き渡すとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Stack はここでは「依存順に積んだPR」。Autopilot-stack はその上下関係を保って各PRを検証し、未統合で引き渡す運用です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) |

## 実演

### 実行環境

対話でのローカル検査に続き、個人の非公開GitHubリポジトリで別途PRを確認。

### コマンドの概要と意図

**コマンド概要**　帳票を親の通貨定数に重ねた2段のPRとして検査する。

**実行する理由**　子の差分に親の変更まで混じると、子のレビュー範囲と統合順が分かりにくくなるためです。

公式手順では独立したCursorのクラウド担当が各PRを検証します。Claude Codeで扱う場合は、別のworktreeや別セッションで取得した動作判定を渡し、現行headのCIと照合します。教材では後続の独立したCodex検査を使いました。

**実務での入力例**

> `/pstack:poteto-mode` 先に通貨定数を変え、その上で帳票を直します。
>
> 帳票PRのベースを定数側のブランチにし、実装者以外が各段を操作した結果と最新headのCIを添えてください。
>
> 両方のPRを未マージのまま引き渡してください。その後のpushは私の指示を待ってください。

教材で実動作を確認する担当には、対象のコミットを開いた別のworktreeで `node --test` を実行し、観測したふるまいと判定を記録してもらいます。

:::details 実演で使った入力（当時の記録）

下は情報を集めた対話の入力です。GitHubでのPR操作とCIの照合は、その後の教材用リポジトリで行いました。

> /pstack:poteto-mode 固定版 autopilot-stack と shipping の定義を参照し、ローカルで作った二段の差分を下から確認してください。ベース判断、親子のコミット、動作検証の範囲と引き渡しを記録する。GitHub上のプルリクエストとマージは未実施で、人間の許可が必要な工程を分けてください。

:::

### コマンド実行後の流れ

![依存するPRを段ごとに検証し、開いたまま渡す。下段のPR。単位の定義がJPYを返す。独立判定と同じheadのCIを照合。上段のPR。下段に依存する帳票を実行。0 JPYと1500 JPYを検証、同じheadでCIも合格。両段の証拠を揃えて引き渡す。どちらのPRもOPENの時点で判定とCIを記録。](/images/pstack-blueprint/illustrations/topic-25-autopilot-stack.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　Claude Code：ローカルで上下の依存を確認"] --> S2["2　後続のGitHub操作：下段を親にする"]
    S2 --> S3["3　別担当：下段と上段を別々に実動作で検査"]
    S3 --> S4["4　両方が未マージの間に判定を照合"]
```

1. **Claude Codeがローカルで上下の依存を確認する。** 帳票の変更は下段の通貨定数を使います。対話では、この依存と各段の検査範囲を確認したところで引き渡しました。
2. **後続のGitHub操作で下段を親にする。** 著者側の検証で、通貨定数のPR #16は検証用の基準ブランチ `proof/99-main` に向けました。帳票のPR #17は、下段のブランチ `proof/99-unit` に向けました。
3. **別担当が下段と上段を別々に実動作で検査する。** 別の作業ツリーで下段が `JPY` を出すことと、上段が `0 JPY` と `1500 JPY` を出すことを確認しました。
4. **両方が未マージの間に判定を照合する。** 2件が `OPEN` の時点で、独立した動作判定と各PRの最新コミットのCIを突き合わせました。

### 実行結果

下段はJPY、上段は0 JPYと1500 JPYを返し、双方PASS。未マージの時点を記録した。

**記録から抜粋（必要な項目を表示）**

```text
{"pr": 16, "head": "fa019db242e010fe056697967c78a4546d1c4dac", "ciRun": 46663591333, "checkedOut": "fa019db242e010fe056697967c78a4546d1c4dac", "independentVerdict": "PASS", "handoffObservedOpen": "2026-12-01T14:07:30.5974137Z"}
{"pr": 17, "head": "2c624700f618bd4fbdd6a1a52f9da2d575259e08", "ciRun": 46663601256, "checkedOut": "2c624700f618bd4fbdd6a1a52f9da2d575259e08", "independentVerdict": "PASS", "handoffObservedOpen": "2026-12-01T14:07:32.9756395Z"}
```

## 補足

下段はJPYを定義し、上段はその値を帳票に使う。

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
