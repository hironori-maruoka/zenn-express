---
title: "スキル 29 /create-formal-verification-skill ── 形式検証を作る"
---

守りたい性質と仮定を定義し、モデル、証明または探索を再実行できる形にする。

## 使うとき

使える操作が変わった後のモデルの保守には対応する更新スキル。

Claude Codeの入口名は `/pstack:create-formal-verification-skill` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、配送ジョブで、取消後の完了が禁止されることを形式検証にする場面を扱います。

### 操作

1. 状態とイベントをTLA+に書き NoDeliveryAfterCancel を検査する。
2. 取消後に届くモデルを別コピーで作り、TLCに反例を出させる。
3. 実コードにも同種の違反を一時導入し、テストが落ちることを確かめて復元する。

### 実行結果

モデルは ready→cancelled→delivered の反例。コード側の変種は9件中6件失敗し、復元すると9件通った。

## この章で追試する

Node.js 24、Java、TLA+ Tools v1.7.4 の tla2tools.jar を使います。TLA2TOOLS にJARの絶対パス、PSTACK_PLUGIN_DIR に固定版配布物の harness/pstack/claude-code の絶対パスを設定してください。必要なら JAVA にjava実行ファイルの絶対パスを設定します。各 --out は新しい出力先を使い、出力内の report.md で成立と反例を確認します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" formal/Delivery.tla --config formal/Delivery.cfg --out verified-Delivery
node --test test/characterization.test.mjs test/step.test.mjs
```

同じ約束を意図的に破ります。教材の変種は、取消済みの状態で `complete` を受けたときだけ `delivered` へ移ります。Nodeのテストは新しい作業フォルダーへ複製してから実行します。

```bash
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" formal/DeliveryBroken.tla --config formal/DeliveryBroken.cfg --out broken-Delivery
cat broken-Delivery/report.md

mkdir -p broken-code/test
cp test/characterization.test.mjs test/step.test.mjs broken-code/test/
cp run.mjs broken-code/run.mjs
cp -r .baseline-check broken-code/.baseline-check
cp variants/step-broken.mjs broken-code/step.mjs
node broken-code/run.mjs cancel complete
node run.mjs cancel complete
(cd broken-code && node --test test/characterization.test.mjs test/step.test.mjs)
node --test test/characterization.test.mjs test/step.test.mjs
```

変種を渡したstatechartコマンドは終了コード1で結果を保存します。シェルがエラー時に止まる設定なら、次の `cat` は別に実行します。モデルのレポートで `NoDeliveryAfterCancel` が破れ、`ready → cancelled → delivered` が出ます。変種のテストは9件中6件が失敗します。最後に元の教材を実行すると9件が通ります。

`/pstack:create-formal-verification-skill` が作成した方針を初版の追試用に抜粋し、実行時点の入口を追記したものが `.claude/skills/verify-delivery-cancel/SKILL.md` です。作業フォルダーでClaude Codeを新規起動し、`/verify-delivery-cancel` に「取消後に配達されないことを、基準モデル、反例モデル、Nodeのテストで確認してください」と渡せます。元の作成セッションではTLCをあらためて実行できる環境がなく、上に載せたTLCと反例はJavaを用意した後の著者の実行です。

変種側のCLIは `delivered`、元のCLIは `cancelled`。CLIを起動するテストは各テストファイルから `../run.mjs` の絶対パスを求めます。変種側では `broken-code/run.mjs` が同じフォルダーの変種 `step.mjs` を読みます。抽出した教材でNodeを再実行し、変種は9件中6件失敗、元は9件合格と確認しました。

## 判断の要点

検証器が通る様子と、守るべき条件が破られたときに落ちる様子を両方残す。

## 教材ファイル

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

[機能スキル「/create-formal-verification-skill」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-formal-verification-skill/SKILL.md)
