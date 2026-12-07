---
title: "スキル 29 /create-formal-verification-skill ── 形式検証を作る"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 29 `/create-formal-verification-skill` |
| 何ができるか | 守りたい性質と仮定を定義し、モデル、証明または探索を再実行できる形にする。 |
| 使うとき | 順序や状態の組み合わせに関わる性質を、再実行できる形式検証として作るとき。 |
| 呼び出し方 | `/pstack:create-formal-verification-skill` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Formal verification は「形式検証」。モデルと性質を明示し、反例の有無を機械で調べることです。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-formal-verification-skill/SKILL.md) |

## 実演

### 実行環境

形式モデルはJavaのTLC、実装側はNode.jsのテストで検査。

### コマンドの概要と意図

**コマンド概要**　取消後に配達されない条件を、チームで使う形式検証スキルにする。

**実行する理由**　配送と取消のイベント順を網羅し、次の担当も同じ範囲と条件で検査できるようにするためです。

**実務での入力例**

> `/pstack:create-formal-verification-skill` 配送を取り消した後に配達済みにならないことを検証したいです。
>
> 基本と再試行ありのTLA+モデル、違反が起きる反例用の版を用意してください。
>
> 検査対象・保証範囲・再実行コマンドを、リポジトリの検証スキルにまとめてください。

実演で記録された呼び出しは `/pstack:poteto-mode` です。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 配送の型設計の次に、固定版 create-formal-verification-skill と maintain-formal-verification-skill を参照して、取消済みの配達が起きないTLA+モデルと検証スキルを教材内に用意してください。最初のモデルと、再試行状態を含める仕様変更後のモデルを formal/ の別ファイルに分け、設定も作ってください。仕様変更による検査条件の変更を明記し、利用できなければTLCの実行結果は作らないでください。

:::

### コマンド実行後の流れ

![取消後に配達へ進めるか、検証モデルで調べる。確かめる条件。取消のあとに配達しない。基本・再試行モデル。それぞれ4・13状態で成立。反例用モデル。ready → cancelled → delivered。](/images/pstack-blueprint/illustrations/topic-59-create-formal-verification-skill.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　取消後の配達を検証モデルにする"] --> S2["2　著者が正常モデルと反例を検査"]
    S2 --> S3["3　実装の別コピーでも失敗を再現"]
```

1. **取消後の配達を検証モデルにする。** Claude Codeが取消後の配達を禁止する性質を定義し、モデルと、プロジェクト用の `verify-delivery-cancel` スキルを作る。
2. **著者が正常モデルと反例を検査。** 対話でJava起動は承認待ちになる。後に著者が正常・反例モデルをTLCで検査する。
3. **実装の別コピーでも失敗を再現。** 同じ違反をコードの別コピーにも導入し、テストの失敗と復元後の合格を確認する。

### 実行結果

Claude Codeがモデルと、対象・条件・実行方法をまとめた検証スキルを作成しました。著者の後続のTLC検査では、基本モデル4状態と再試行モデル13状態の探索範囲で `NoDeliveryAfterCancel` が成立しました。反例用のモデルは `ready → cancelled → delivered` に到達しました。別に行ったNode.jsの実装検査では、コード側の変種で9件中6件が失敗し、復元すると9件すべて合格しました。

**TLCとNode.jsの検査ログ（抜粋）**

```text
## NoDeliveryAfterCancel breaks
The shortest path has 2 steps:
0. state="ready" everCancelled=FALSE
1. Next: state="cancelled" everCancelled=TRUE
2. Next: state="delivered" everCancelled=TRUE

pass-before.log:ℹ pass 9
intentional-break.log:ℹ pass 3
pass-restored.log:ℹ pass 9
```

## 補足

`NoDeliveryAfterCancel` は、いったん取り消した配送が配達済みに進まない性質。

:::details records/test-results.txt

```text:records/test-results.txt
mutated exit=1
pass-before.log:ℹ tests 9
pass-before.log:ℹ pass 9
pass-before.log:ℹ fail 0
intentional-break.log:ℹ tests 9
intentional-break.log:ℹ pass 3
intentional-break.log:ℹ fail 6
pass-restored.log:ℹ tests 9
pass-restored.log:ℹ pass 9
pass-restored.log:ℹ fail 0
2:✖ cancelled absorbs every event, including unknown (1.043161ms)
7:✖ cancelled absorbs every event (3.563932ms)
14:ℹ cancelled 0
23:  AssertionError [ERR_ASSERTION]: cancelled + complete
```

:::

:::details .claude/skills/verify-delivery-cancel/SKILL.md

```text:.claude/skills/verify-delivery-cancel/SKILL.md
---
name: verify-delivery-cancel
description: "配送状態機械 step.mjs / run.mjs を変更するときに使う。取消済みの配達が起きない、という約束をTLA+モデル formal/Delivery.tla で検査する。遷移表、状態、イベント、再試行を触るときや、モデルとコードのずれを疑うときに使う。"
---

# 取消済みの配達を検証する

先に pstack の Claude Code adapter を一度読むこと。

## 約束と害

- 約束: 一度でも取り消された配達は、その後どんな順序のイベントでも delivered にならない。
- 害: 取り消した荷物が配達完了として記録される。

## 何を覆うか

| 検査 | ファイル | 写すコード |
| --- | --- | --- |
| 初版 | `formal/Delivery.tla`, `formal/Delivery.cfg` | `step.mjs` の `step`(状態4、イベント3)、`run.mjs` の `parseEvent` による未知入力の破棄 |

この教材用のスキルの対象は、再試行がない初版の配送モデルと、確認用の反例モデルです。どちらもこの章の教材に含まれます。

同期コミット: 未記録。`step.mjs` と `run.mjs` は基底 `66984aa` に対して未コミットの変更中で、`job.mjs` は削除中。この状態がコミットされ、そのコミットがモデルを写していると確認してから、ここに書く。

## 初版を検査する

1. TLA2TOOLS を設定し、Claude Codeで固定版 pstack の statechart を起動する。
2. formal/Delivery.tla と formal/Delivery.cfg を渡し、NoDeliveryAfterCancel と CancelledAbsorbing を確かめる。
3. 教材の formal/DeliveryBroken.tla と対応するcfgを別の出力先で検査する。ready → cancelled → delivered を違反として報告する。
4. Nodeのテストでも基準版の合格とコード変種の失敗を確かめ、モデルの結果と区別する。
```

:::

:::details variants/step-broken.mjs

```js:variants/step-broken.mjs
// @ts-check

/** @typedef {"ready" | "dispatching" | "delivered" | "cancelled"} State */
/** @typedef {"dispatch" | "complete" | "cancel"} Event */

/** @type {State} */
export const initialState = "ready";

/** @param {never} x @returns {never} */
const unreachable = (x) => {
  throw new Error(`unreachable: ${String(x)}`);
};

/**
 * @param {State} state
 * @param {Event} event
 * @returns {State}
 */
export const step = (state, event) => {
  switch (state) {
    case "ready":
      switch (event) {
        case "dispatch": return "dispatching";
        case "complete": return "ready";
        case "cancel": return "cancelled";
        default: return unreachable(event);
      }
    case "dispatching":
      switch (event) {
        case "dispatch": return "dispatching";
        case "complete": return "delivered";
        case "cancel": return "cancelled";
        default: return unreachable(event);
      }
    case "delivered":
      return "delivered";
    case "cancelled":
      return event === "complete" ? "delivered" : "cancelled";
    default:
      return unreachable(state);
  }
};

/**
 * Boundary parse: raw input is untrusted, unknown values yield undefined.
 * @param {string} raw
 * @returns {Event | undefined}
 */
export const parseEvent = (raw) =>
  raw === "dispatch" || raw === "complete" || raw === "cancel" ? raw : undefined;
```

:::

:::details formal/DeliveryBroken.cfg

```text:formal/DeliveryBroken.cfg
SPECIFICATION Spec
INVARIANTS
  TypeOK
  NoDeliveryAfterCancel
PROPERTIES
  CancelledAbsorbing
```

:::

:::details formal/DeliveryBroken.tla

```text:formal/DeliveryBroken.tla
---------------------------- MODULE DeliveryBroken ----------------------------
(* 追試用の反例モデル。初版と同じ遷移表のうち、取消後の complete だけを壊す。
   守る約束: 一度でも取り消された配達は delivered にならない。
   対応するコード変種: variants/step-broken.mjs。
   run.mjs の parseEvent は未知イベントを捨てるので、モデルのイベントは3種だけ。 *)
EXTENDS Naturals

VARIABLES state, everCancelled
vars == <<state, everCancelled>>

States == {"ready", "dispatching", "delivered", "cancelled"}
Events == {"dispatch", "complete", "cancel"}

\* delivered は終端。反例用に cancelled + complete だけ delivered へ移す。
Step(s, e) ==
  CASE s = "ready" ->
         (CASE e = "dispatch" -> "dispatching"
            [] e = "complete" -> "ready"
            [] e = "cancel"   -> "cancelled")
    [] s = "dispatching" ->
         (CASE e = "dispatch" -> "dispatching"
            [] e = "complete" -> "delivered"
            [] e = "cancel"   -> "cancelled")
    [] s = "delivered" -> "delivered"
    [] s = "cancelled" -> (IF e = "complete" THEN "delivered" ELSE "cancelled")

Init == state = "ready" /\ everCancelled = FALSE

\* everCancelled は検査用の履歴変数で、コードには存在しない。
Next == \E e \in Events :
          /\ state' = Step(state, e)
          /\ everCancelled' = (everCancelled \/ state' = "cancelled")

Spec == Init /\ [][Next]_vars

TypeOK == state \in States /\ everCancelled \in BOOLEAN

\* 取消済みの配達が起きない(主たる検査条件)。
NoDeliveryAfterCancel == everCancelled => state /= "delivered"

\* cancelled は吸収状態。
CancelledAbsorbing == [][state = "cancelled" => state' = "cancelled"]_vars
=========================================================================
```

:::

:::details formal/Delivery.tla

```text:formal/Delivery.tla
---------------------------- MODULE Delivery ----------------------------
(* 初版モデル。step.mjs の step(state, event) と同じ遷移表(再試行なし)。
   守る約束: 一度でも取り消された配達は delivered にならない。
   対応コード: step.mjs の step (case "ready" / "dispatching" / "delivered" / "cancelled")。
   run.mjs の parseEvent は未知イベントを捨てるので、モデルのイベントは3種だけ。 *)
EXTENDS Naturals

VARIABLES state, everCancelled
vars == <<state, everCancelled>>

States == {"ready", "dispatching", "delivered", "cancelled"}
Events == {"dispatch", "complete", "cancel"}

\* step.mjs の step と同じ表。delivered と cancelled は全イベントで自分自身へ戻る。
Step(s, e) ==
  CASE s = "ready" ->
         (CASE e = "dispatch" -> "dispatching"
            [] e = "complete" -> "ready"
            [] e = "cancel"   -> "cancelled")
    [] s = "dispatching" ->
         (CASE e = "dispatch" -> "dispatching"
            [] e = "complete" -> "delivered"
            [] e = "cancel"   -> "cancelled")
    [] s = "delivered" -> "delivered"
    [] s = "cancelled" -> "cancelled"

Init == state = "ready" /\ everCancelled = FALSE

\* everCancelled は検査用の履歴変数で、コードには存在しない。
Next == \E e \in Events :
          /\ state' = Step(state, e)
          /\ everCancelled' = (everCancelled \/ state' = "cancelled")

Spec == Init /\ [][Next]_vars

TypeOK == state \in States /\ everCancelled \in BOOLEAN

\* 取消済みの配達が起きない(主たる検査条件)。
NoDeliveryAfterCancel == everCancelled => state /= "delivered"

\* cancelled は吸収状態。
CancelledAbsorbing == [][state = "cancelled" => state' = "cancelled"]_vars
=========================================================================
```

:::

:::details formal/Delivery.cfg

```text:formal/Delivery.cfg
SPECIFICATION Spec
INVARIANTS
  TypeOK
  NoDeliveryAfterCancel
PROPERTIES
  CancelledAbsorbing
```

:::

:::details step.mjs

```js:step.mjs
// @ts-check

/** @typedef {"ready" | "dispatching" | "delivered" | "cancelled"} State */
/** @typedef {"dispatch" | "complete" | "cancel"} Event */

/** @type {State} */
export const initialState = "ready";

/** @param {never} x @returns {never} */
const unreachable = (x) => {
  throw new Error(`unreachable: ${String(x)}`);
};

/**
 * @param {State} state
 * @param {Event} event
 * @returns {State}
 */
export const step = (state, event) => {
  switch (state) {
    case "ready":
      switch (event) {
        case "dispatch": return "dispatching";
        case "complete": return "ready";
        case "cancel": return "cancelled";
        default: return unreachable(event);
      }
    case "dispatching":
      switch (event) {
        case "dispatch": return "dispatching";
        case "complete": return "delivered";
        case "cancel": return "cancelled";
        default: return unreachable(event);
      }
    case "delivered":
      return "delivered";
    case "cancelled":
      return "cancelled";
    default:
      return unreachable(state);
  }
};

/**
 * Boundary parse: raw input is untrusted, unknown values yield undefined.
 * @param {string} raw
 * @returns {Event | undefined}
 */
export const parseEvent = (raw) =>
  raw === "dispatch" || raw === "complete" || raw === "cancel" ? raw : undefined;
```

:::

:::details run.mjs

```js:run.mjs
import { initialState, parseEvent, step } from "./step.mjs";

export const run = (rawEvents) => {
  let state = initialState;
  for (const raw of rawEvents) {
    const event = parseEvent(raw);
    if (event !== undefined) state = step(state, event);
  }
  return state;
};
if (process.argv.length > 2) console.log(run(process.argv.slice(2)));
```

:::

:::details .baseline-check/job.mjs

```js:.baseline-check/job.mjs
export function oldStep(state, event) {
  if (event === "cancel" && (state === "ready" || state === "dispatching")) return "cancelled";
  if (event === "dispatch" && state === "ready") return "dispatching";
  if (event === "complete" && state === "dispatching") return "delivered";
  return state;
}
```

:::

:::details .baseline-check/run.mjs

```js:.baseline-check/run.mjs
import { oldStep } from "./job.mjs";
export const run = (events) => events.reduce(oldStep, "ready");
if (process.argv.length > 2) console.log(run(process.argv.slice(2)));
```

:::

:::details test/characterization.test.mjs

```js:test/characterization.test.mjs
import test from "node:test";
import assert from "node:assert/strict";
import { execFileSync } from "node:child_process";
import { fileURLToPath } from "node:url";
import { run } from "../run.mjs";

const states = ["ready", "dispatching", "delivered", "cancelled"];
const events = ["dispatch", "complete", "cancel"];

// state -> event -> next state, pinned from the trunk behavior.
const table = {
  ready: { dispatch: "dispatching", complete: "ready", cancel: "cancelled" },
  dispatching: { dispatch: "dispatching", complete: "delivered", cancel: "cancelled" },
  delivered: { dispatch: "delivered", complete: "delivered", cancel: "delivered" },
  cancelled: { dispatch: "cancelled", complete: "cancelled", cancel: "cancelled" },
};

// Reach each state through the public `run`, then apply one more event.
const prefix = {
  ready: [],
  dispatching: ["dispatch"],
  delivered: ["dispatch", "complete"],
  cancelled: ["cancel"],
};

test("every state x event transition", () => {
  for (const s of states) {
    assert.deepEqual(run(prefix[s]), s);
    for (const e of events) {
      assert.equal(run([...prefix[s], e]), table[s][e], `${s} + ${e}`);
    }
  }
});

test("cancelled absorbs every event, including unknown", () => {
  for (const e of [...events, "bogus"]) {
    assert.equal(run(["cancel", e]), "cancelled");
  }
});

test("unknown events are ignored", () => {
  for (const s of states) {
    assert.equal(run([...prefix[s], "bogus"]), s);
  }
});

test("run sequences", () => {
  const cases = [
    [["dispatch", "complete"], "delivered"],
    [["cancel", "complete"], "cancelled"],
    [["dispatch", "cancel", "complete"], "cancelled"],
    [["dispatch", "complete", "cancel"], "delivered"],
    [["complete"], "ready"],
    [["dispatch", "dispatch", "complete"], "delivered"],
    [["bogus"], "ready"],
    [[], "ready"],
  ];
  for (const [input, out] of cases) assert.equal(run(input), out, input.join(" "));
});

test("CLI stdout is exact", () => {
  const entry = fileURLToPath(new URL("../run.mjs", import.meta.url));
  const cli = (args) => execFileSync(process.execPath, [entry, ...args], { encoding: "utf8" });
  assert.equal(cli(["cancel", "complete"]), "cancelled\n");
  assert.equal(cli(["dispatch", "cancel", "complete"]), "cancelled\n");
  assert.equal(cli(["dispatch", "complete", "cancel"]), "delivered\n");
  assert.equal(cli(["complete"]), "ready\n");
  assert.equal(cli(["bogus"]), "ready\n");
  assert.equal(cli([]), "");
});
```

:::

:::details test/step.test.mjs

```js:test/step.test.mjs
import test from "node:test";
import assert from "node:assert/strict";
import { step, parseEvent } from "../step.mjs";

const expected = {
  ready: { dispatch: "dispatching", complete: "ready", cancel: "cancelled" },
  dispatching: { dispatch: "dispatching", complete: "delivered", cancel: "cancelled" },
  delivered: { dispatch: "delivered", complete: "delivered", cancel: "delivered" },
  cancelled: { dispatch: "cancelled", complete: "cancelled", cancel: "cancelled" },
};

test("step matches the pinned transition table", () => {
  for (const [s, row] of Object.entries(expected))
    for (const [e, next] of Object.entries(row)) assert.equal(step(s, e), next, `${s} + ${e}`);
});

test("cancelled absorbs every event", () => {
  for (const e of ["dispatch", "complete", "cancel"]) assert.equal(step("cancelled", e), "cancelled");
});

test("exhaustiveness guard fires on a value outside the closed unions", () => {
  assert.throws(() => step("ready", "retry"), /unreachable/);
  assert.throws(() => step("retrying", "dispatch"), /unreachable/);
});

test("unknown input is dropped at the boundary, never reaching step", () => {
  for (const raw of ["bogus", "", "constructor", "toString"]) assert.equal(parseEvent(raw), undefined);
  for (const e of ["dispatch", "complete", "cancel"]) assert.equal(parseEvent(e), e);
});
```

:::
