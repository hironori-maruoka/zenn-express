---
title: "プレイブック 15 Shipping ── 検証済みの変更を出荷する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 15 Shipping |
| 何ができるか | 下から連続して検証済みのPRを見つけ、操作者の許可と現在のヘッドを照合して出荷する。 |
| 使うとき | 検証済みの変更を、承認と依存関係に沿って統合するとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Shipping は開発用語で「成果を届けること」。ここでは検証済みの変更を統合する工程です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md) |

## 実演

### 実行環境

依存する2本の教材用PRを個人の非公開GitHubリポジトリで検証。

### コマンドの概要と意図

**コマンド概要**　親から独立検査とCIを照合し、統合できるPRの範囲を決める。

**実行する理由**　帳票は下段の通貨定数を使います。下段に未検証の変更があるときは、上段のCIが緑でも統合できないためです。

公式手順の独立検証はCursorのクラウドエージェントが担当します。Claude Code向けアダプターでは担当を個別のworktreeに分け、Cursorのクラウド環境に依存する工程を省略します。教材では後続のCodexセッションで実動作を検査しました。

**実務での入力例**

> `/pstack:poteto-mode` 通貨定数と、その定数を使う帳票のPRがあります。
>
> 親から順に、実装者以外の実動作の判定と最新コミットのCIを別々に確認してください。
>
> 未検証の段で止め、統合できる範囲を報告してください。マージは私の承認まで待ってください。

教材で実動作を確認する担当には、対象のコミットを開いた別のworktreeで `node --test` を実行し、観測したふるまいと判定を記録してもらいます。

:::details 実演で使った入力（当時の記録）

下は情報を集めた対話の入力です。GitHubでのPR操作とCIの照合は、その後の教材用リポジトリで行いました。

> /pstack:poteto-mode 固定版 autopilot-stack と shipping の定義を参照し、ローカルで作った二段の差分を下から確認してください。ベース判断、親子のコミット、動作検証の範囲と引き渡しを記録する。GitHub上のプルリクエストとマージは未実施で、人間の許可が必要な工程を分けてください。

:::

### コマンド実行後の流れ

![二段のPRは、下段を先に統合して上段を再検査する。段ごとに検査を揃える。実装者と別の担当が実動作を確認。それぞれ現行headとCIの検査対象を照合。操作者の統合承認。合格の証拠を確認し、統合を承認。下段を統合し、上段のbaseを移す。上段の取り込み先を検証用trunkへ変更。上段を再検査して統合。現行headのCI合格を確認して上段をマージ。](/images/pstack-blueprint/illustrations/topic-23-shipping.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　親子2段の依存をローカル確認"] --> S2["2　別担当の実動作判定とCIを照合"]
    S2 --> S3["3　下段を統合し上段の行き先を変更"]
    S3 --> S4["4　移動後の上段を再検査して統合"]
```

1. **親子2段の依存をローカル確認。** `/pstack:poteto-mode` で上下2段の関係と検査範囲をローカルで確かめる。
2. **別担当の実動作判定とCIを照合。** 対話とは別の教材用GitHub検査で、PR #16・#17がOPENの間に、実装者以外による動作判定と各headのCIを照合する。
3. **下段を統合し上段の行き先を変更。** 下段を先に統合し、上段のbaseを検証用trunkへ変更する。
4. **移動後の上段を再検査して統合。** 上段の差分が帳票とそのテストの2ファイルであることを確認する。再実行したCIのcheckout SHAが現行headと一致し、合格してからそのSHAを指定して統合する。

### 実行結果

ローカルの対話は統合前の確認まででした。下段と上段のマージは、後続の教材用GitHubの検証で行いました。上段の再検査は日本時間23:08:11に合格し、23:08:23にマージされました。両段のマージを確認するため後から起動した監視は `COMPLETE` を返しました。

**記録から抜粋（必要な項目を表示）**

```text
{"pr": 17, "run": 46663880970, "head": "2c624700f618bd4fbdd6a1a52f9da2d575259e08", "checkedOut": "2c624700f618bd4fbdd6a1a52f9da2d575259e08", "ciCompleted": "2026-12-01T14:08:11Z", "mergedAt": "2026-12-01T14:08:23Z"}
{"kind": "COMPLETE", "terminal": true, "exitCode": 0}
```

## 補足

下段は通貨定数、上段はその定数を使う帳票。

:::details records/exact-head.tsv

```text:records/exact-head.tsv
PR	branch	base	headRefOid	CHECKED_OUT_SHA	CI run	独立判定	OPEN確認時刻 (UTC)	統合時刻 (UTC)
16	proof/99-unit	proof/99-main	fa019db242e010fe056697967c78a4546d1c4dac	fa019db242e010fe056697967c78a4546d1c4dac	46663591333	PASS	2026-12-01T14:07:30.5974137Z	2026-12-01T14:07:47Z
17	proof/99-report	proof/99-unit	2c624700f618bd4fbdd6a1a52f9da2d575259e08	2c624700f618bd4fbdd6a1a52f9da2d575259e08	46663601256	PASS	2026-12-01T14:07:32.9756395Z	2026-12-01T14:08:23Z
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
