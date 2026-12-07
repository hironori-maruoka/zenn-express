---
title: "スキル 32 /reflect ── 持続する学びを残す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 32 `/reflect` |
| 何ができるか | 実行から得た再利用できる発見を既存スキルの具体的な修正候補にし、承認を待つ。 |
| 使うとき | 作業が終わり、次も役立つ改善を既存の手順へ反映するか判断するとき。 |
| 呼び出し方 | `/pstack:reflect` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Reflect は「振り返る・考え直す」。作業記録から次回にも効く改善を拾います。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reflect/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　PRの検証で得た教訓を、次回の手順への変更案にする。

**実行する理由**　個別の経験から、次回も繰り返し使えるルールだけを選んで残すためです。

**実務での入力例**

> `/pstack:reflect` 依存するPRを下の段から検証しました。この結果を次回の手順に生かしたいです。
>
> 記録を見て、採用候補、見送る案、後で検討する案を分けてください。
>
> スキルの編集は承認まで待ってください。

:::details 実演で使った入力（当時の記録）

> /pstack:reflect 教材で依存レイヤーを下から検証した結果を踏まえ、固定版 reflect を読み、採用候補、棄却、バックログを実際の記録を根拠に残してください。対象にするスキルは変更せず、承認待ちで止めてください。

:::

### コマンド実行後の流れ

![PRの検査記録から、次の手順変更を提案する。前の検査。二段の依存PRを照合。次の候補。段ごとに別worktreeで検査。承認待ち。候補を残し、編集前に停止。](/images/pstack-blueprint/illustrations/topic-62-reflect.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　依存PRの検査記録から差を探す"] --> S2["2　同じ変更を別作業場所で確認する案"]
    S2 --> S3["3　採用候補・棄却・後日案を分ける"]
```

1. **依存PRの検査記録から差を探す。** /pstack:reflect に検査セッションの記録を調べさせる。
2. **同じ変更を別作業場所で確認する案。** 下段をNodeの標準入力へ渡した試行と、別worktree実行の差を見つける。
3. **採用候補・棄却・後日案を分ける。** 一般化できる改善、ローカルな誤り、後日案を区別する。

### 実行結果

各段を独立worktreeで検査する案を採用候補とし、承認まで編集せずに止めた。

**既存の実行ログ（抜粋）**

```text
教材セッションを根拠に採用候補、棄却、バックログを整理しました。スキルは一切変更していません。承認待ちで止めます。
## Accepted(承認待ち)
```

## 補足

下段は通貨定数、上段は定数を使う帳票。別作業ツリーで両者を個別に検証した。

:::details records/session.md

```text:records/session.md
- 二段スタックの中身は次のとおりです。
  - `git log` では `f584a9f`(fixture) → `063f021`(`unit.mjs`) → `824e477`(`report.mjs`) と並びます。
  - 当時は `node report.mjs` で `JPY` が出ました。
  - 下段は `git show lab-layer-one:unit.mjs | node --input-type=module` で、ブロブを stdin から実行しました。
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
