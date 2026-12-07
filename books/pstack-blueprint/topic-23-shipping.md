---
title: "プレイブック 15 Shipping ── 検証済みの変更を出荷する"
---

下から連続して検証済みのPRを見つけ、操作者の許可と現在のヘッドを照合して出荷する。

## 使うとき

依存PRを未マージで引き渡すなら Autopilot-stack を使う。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、通貨定数と帳票を、依存する順に統合する場面を扱います。

### 操作

1. PR #16・#17がOPENの時点で各headの独立判定とCIを照合する。
2. 下段を先に統合し、上段のbaseを検証用trunkへ変更する。
3. 上段の差分と再実行したCIを確認し、SHAを指定して統合する。

### 実行結果

上段の再検査は日本時間23:08:11に合格し、23:08:23にマージ。監視はCOMPLETEを返した。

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

`records/exact-head.tsv` は対象を固定したときの両段の記録です。教材リポジトリ所有者の承認に基づき、下段を23:07:47（日本時間）に統合しました。上段のbaseを `proof/99-unit` から `proof/99-main` に付け替え、差分が `report.mjs` と `report.test.mjs` の2件であることを確認。新しいbaseで手動起動したCIは run 46663880970、`CHECKED_OUT_SHA=2c624700f618bd4fbdd6a1a52f9da2d575259e08` です。その合格を確認し、同じheadを指定して23:08:23に統合しました。

## 判断の要点

依存の下段が着地した後に、上段へ持ち越せる証拠と取り直す検査を判断する。

## 教材ファイル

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

[プレイブック「Shipping」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md)
