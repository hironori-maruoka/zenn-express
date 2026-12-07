---
title: "95. 配送ジョブの内部APIを、壊せない条件を守って移行する"
---

配送を取り消した後、完了通知が来ても配達済みにしてはいけません。この条件を保ったまま内部APIを一度に切り替え、次の仕様変更に備えます。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Multi-phase plan](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-28-multi-phase-plan)、[Refactoring](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-16-refactoring) |
| 機能スキル | [/blast-radius](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-48-blast-radius)、[/create-formal-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-59-create-formal-verification-skill)、[/maintain-formal-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-60-maintain-formal-verification-skill) |
| 原則 | [redesign-from-first-principles](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-68-redesign-from-first-principles)、[outcome-oriented-execution](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-72-outcome-oriented-execution)、[type-system-discipline](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-78-type-system-discipline)、[migrate-callers-then-delete-legacy-apis](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-80-migrate-callers-then-delete-legacy-apis) |

![配送APIの移行で、取消後に配達しないことを守る。特性化テストを先に置く。現在の動作と壊せない条件を記録。内部APIを移行。旧・新CLIへ同じ入力を渡しcancelledを確認。別にTLCでモデルを検証。通常版では取消後の配達なし。条件を破るモデルでは反例を確認。](/images/pstack-blueprint/illustrations/demo-95.png)

本文の実演記録をもとにした説明図。

## 作業の順番と停止点を決める

Multi-phase plan のセッションは計画を書いて停止しました。特性化テストを先に置き、その結果を受けて内部APIの移行と旧名の削除を同じ段階にします。その後は別セッションで Refactoring を実施しました。教材ローカルで計画と実装を分けて進めました。続くCodexでの引き継ぎでは非公開の教材PR #10を作り、head `8e01d6a` のCIで旧・新版のCLIの一致と移行用テスト9件を確認しました。

`/blast-radius` で `oldStep` の呼び出し元を追い、CLIの `run.mjs` を移します。取消を最初から要件とした状態遷移として `ready → dispatching → delivered` と、途中から入る終端 `cancelled` を表しました。呼び出し先を新しい `step` に移し、その移行で旧APIを削除しました。これが Redesign from First Principles と Migrate Callers Then Delete Legacy APIs の適用です。

`step.mjs` に状態とイベントの閉じた型を置き、未知の生入力は `parseEvent` で受けます。Type System Discipline の確認では TypeScript 5.9.3 の厳密な型検査が成功し、別ファイルから `step("ready", "teleport")` を呼ぶと `TS2345` で拒否されました。移行前から観測できる正常・取消・重複イベントなどの動作を、移行後に9件のテストで再確認しました。型の契約と外部動作を検証してから次へ進むのが Outcome-Oriented Execution です。

## 振る舞いの条件をモデルでも確かめる

`/create-formal-verification-skill` でモデル、探索条件、再実行方法を保存しました。`/maintain-formal-verification-skill` では、仕様案に最大2回の再試行を加え、取消後に配達できない条件を維持したまま、配送中を飛ばして完了できない条件を追加しました。

| モデル | 状態／探索ステップ | TLCの結果 |
|---|---|---|
| 取消のある配送 | 4／8 | `NoDeliveryAfterCancel` を含む設定ファイルの3条件が成立 |
| 再試行を加えた配送 | 13／29 | `DeliveredOnlyFromDispatching` を含む設定ファイルの4条件が成立 |

検査が違反を見逃さないことも別モデルで試しました。取消後の `complete` を通す変更をわざと入れると、TLCは `ready → cancelled → delivered` の2操作を最短反例として出しました。実コードの独立コピーでも取消状態から完了を通すように変えると、9テスト中6件が失敗しました。元のコードに戻した後は9件すべてが通りました。

まず再試行は仕様モデルで試しました。移行後のCLI `run.mjs` は取消までを対象にしています。最大2回の再試行は、別の教材モジュール `retry-release/step-retry.mjs` に実装しました。`/maintain-formal-verification-skill` を使ったセッションはNode.jsのテストを実行してモデルと実装を照合し、Javaが必要なTLCの再実行を保留しました。その後、著者がTLCの成立例と反例を実行し、モデルの到達グラフを照合して検査手順のコピーを更新しました。再試行の検査と対応づけたローカルコミットは `51f3409` です。

古いCLIの9テストと再試行版の4テストが合格しました。さらに、実装の到達状態を `(state, attempts)` の組で表し、同じ状態へ戻る遷移を除いた行き先を、固定版Statechartの図と比較しました。イベントの名前を無視したこの到達グラフでは13状態・16遷移が一致しました。各イベントの振る舞いは、対応するコードテストも照合しました。再試行中に完了を許す変更をモデルと実装へそれぞれ入れると、TLCは3操作の反例を出し、コード側では4件中2件が失敗しました。元へ戻すと新しい4件すべてが通りました。

## 手元で確かめる

同じ形で移行するときは、旧APIの全呼び出し元を先にリストにし、正常系と取消の後から来るイベントを旧版・新版で実行します。モデルでは検査名と仮定を設定に入れ、成立モデルに加えて意図的に1条件を崩して検査の失敗も確かめます。

旧版のCLIは `node .baseline-check/run.mjs cancel complete`、移行後は `node run.mjs cancel complete` です。どちらも `cancelled` を出力します。反例の追試は別の作業コピーで `step.mjs` の `cancelled` 分岐だけに、`complete` を受けたら `delivered` を返す変化を入れ、`node --test test/characterization.test.mjs test/step.test.mjs` で移行の9件だけを実行し、失敗を確認してから元のファイルに戻します。教材全体の `node --test` では、別モジュールの4件を加えた13件が実行されます。

形式モデルは[第91章の準備と起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-91#%E6%89%8B%E5%85%83%E3%81%A7%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B)と同じ環境で動かします。TLCのレポートは、設定ファイルに列挙した条件のほかに `NoDeadlock` も別に表示します。成立版は `formal/DeliveryRetry.tla`、設定は `formal/DeliveryRetry.cfg`、出力先は新規の `verified-DeliveryRetry` にします。次にモデルと設定を別名で複製し、TLA+のモジュール名をファイル名にそろえます。反例版の `Step(s, e)` にある `s = "retrying"` の内側の `CASE` に、`[] e = "complete" -> "delivered"` を `[] OTHER -> "retrying"` の直前へ追加します。`--config` は反例版の新しいcfgを指定し、`--out failed-DeliveryRetry` を指定すると、`DeliveredOnlyFromDispatching` の違反が表示されます。成立版を再実行するときは、`--out` に新しい空のディレクトリ名を選びます。

教材ルートで実行するコマンドは次の2本です。第90章で設定した `PSTACK_PLUGIN_DIR` と第91章で設定した `TLA2TOOLS` を指定し、反例用の2ファイルは `formal/DeliveryRetryBroken.tla` と `formal/DeliveryRetryBroken.cfg` に保存します。

```bash
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" \
  formal/DeliveryRetry.tla --config formal/DeliveryRetry.cfg --out verified-DeliveryRetry
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" \
  formal/DeliveryRetryBroken.tla --config formal/DeliveryRetryBroken.cfg --out failed-DeliveryRetry
```

今回の出力先の `report.md` を開き、性質が成立したことを確かめます。`--out verified-DeliveryRetry` を使った場合は、`node retry-release/compare-model.mjs verified-DeliveryRetry/chart.mmd` で実装とモデルを照合できます。成立版は `states:13`、`unlabelledNonSelfTransitions:16`、`sameReachabilityGraph:true` を返します。同期した版の検証手順は教材の `retry-release/VERIFY.md` です。

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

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

:::details formal/DeliveryRetry.tla

```text:formal/DeliveryRetry.tla
-------------------------- MODULE DeliveryRetry --------------------------
(* 仕様変更後モデル。Delivery.tla に再試行状態を足す。
   配布された教材では retry-release/step-retry.mjs に対応する。
   元の step.mjs と run.mjs の移行検査には Delivery.tla を使う。

   初版からの変更:
   - 状態に "retrying" を追加。
   - イベントに "fail" と "retry" を追加。
   - 変数 attempts を追加(0..MaxRetries)。定数 MaxRetries を追加。
   - dispatching で fail すると retrying。retrying で retry すると、
     attempts < MaxRetries なら dispatching に戻り attempts が1増える。上限なら retrying に留まる。
   - retrying で cancel すると cancelled。retrying で complete しても delivered にならない。

   検査条件の変更(Delivery.cfg との差は DeliveryRetry.cfg):
   - TypeOK: States に retrying、attempts \in 0..MaxRetries を追加。上限超過の検査を兼ねる。
   - NoDeliveryAfterCancel: 変更なし。状態が増えても同じ文を再検査する。
   - CancelledAbsorbing: 変更なし。fail と retry が増えた遷移全体で再検査する。
   - DeliveredOnlyFromDispatching: 新規。再試行の経路が dispatching を飛ばして配達に至らないことを見る。
   - 定数 MaxRetries = 2 を cfg で与える。 *)
EXTENDS Naturals

CONSTANT MaxRetries
VARIABLES state, attempts, everCancelled
vars == <<state, attempts, everCancelled>>

States == {"ready", "dispatching", "retrying", "delivered", "cancelled"}
Events == {"dispatch", "complete", "cancel", "fail", "retry"}

Step(s, e) ==
  CASE s = "ready" ->
         (CASE e = "dispatch" -> "dispatching"
            [] e = "cancel"   -> "cancelled"
            [] e \in {"complete", "fail", "retry"} -> "ready")
    [] s = "dispatching" ->
         (CASE e = "dispatch" -> "dispatching"
            [] e = "complete" -> "delivered"
            [] e = "cancel"   -> "cancelled"
            [] e = "fail"     -> "retrying"
            [] e = "retry"    -> "dispatching")
    [] s = "retrying" ->
         (CASE e = "cancel" -> "cancelled"
            [] e = "retry" /\ attempts < MaxRetries -> "dispatching"
            [] OTHER -> "retrying")
    [] s = "delivered" -> "delivered"
    [] s = "cancelled" -> "cancelled"

Init == state = "ready" /\ attempts = 0 /\ everCancelled = FALSE

Next == \E e \in Events :
          /\ state' = Step(state, e)
          /\ attempts' = IF state = "retrying" /\ e = "retry" /\ attempts < MaxRetries
                           THEN attempts + 1 ELSE attempts
          /\ everCancelled' = (everCancelled \/ state' = "cancelled")

Spec == Init /\ [][Next]_vars

TypeOK == /\ state \in States
          /\ attempts \in 0..MaxRetries
          /\ everCancelled \in BOOLEAN

NoDeliveryAfterCancel == everCancelled => state /= "delivered"

CancelledAbsorbing == [][state = "cancelled" => state' = "cancelled"]_vars

DeliveredOnlyFromDispatching ==
  [][state' = "delivered" /\ state /= "delivered" => state = "dispatching"]_vars
=========================================================================
```

:::

:::details formal/DeliveryRetry.cfg

```text:formal/DeliveryRetry.cfg
SPECIFICATION Spec
CONSTANT MaxRetries = 2
INVARIANTS
  TypeOK
  NoDeliveryAfterCancel
PROPERTIES
  CancelledAbsorbing
  DeliveredOnlyFromDispatching
```

:::

:::details test/characterization.test.mjs

```js:test/characterization.test.mjs
import test from "node:test";
import assert from "node:assert/strict";
import { execFileSync } from "node:child_process";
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
  const cli = (args) => execFileSync("node", ["run.mjs", ...args], { encoding: "utf8", cwd: new URL("..", import.meta.url) });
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

:::details retry-release/step-retry.mjs

```js:retry-release/step-retry.mjs
export const maxRetries = 2;
export const events = ["dispatch", "complete", "cancel", "fail", "retry"];
export const initial = Object.freeze({state: "ready", attempts: 0});

export function stepRetry(job, event) {
  if (job.state === "delivered" || job.state === "cancelled") return job;
  if (event === "cancel") return {...job, state: "cancelled"};
  if (job.state === "ready" && event === "dispatch") return {...job, state: "dispatching"};
  if (job.state === "dispatching" && event === "complete") return {...job, state: "delivered"};
  if (job.state === "dispatching" && event === "fail") return {...job, state: "retrying"};
  if (job.state === "retrying" && event === "retry" && job.attempts < maxRetries) {
    return {state: "dispatching", attempts: job.attempts + 1};
  }
  return job;
}
```

:::

:::details retry-release/step-retry.test.mjs

```js:retry-release/step-retry.test.mjs
import assert from "node:assert/strict";
import {test} from "node:test";
import {events, initial, maxRetries, stepRetry} from "./step-retry.mjs";

const apply = (...actions) => actions.reduce(stepRetry, initial);

test("cancelled is terminal, including after a retry", () => {
  const cancelled = apply("dispatch", "fail", "retry", "cancel");
  assert.equal(cancelled.state, "cancelled");
  for (const event of events) assert.equal(stepRetry(cancelled, event).state, "cancelled");
});

test("complete while retrying leaves the job retrying", () => {
  assert.deepEqual(apply("dispatch", "fail", "complete"), {state:"retrying", attempts:0});
});

test("retry limit leaves the job waiting", () => {
  assert.deepEqual(apply("dispatch", "fail", "retry", "fail", "retry", "fail", "retry"), {state:"retrying", attempts:maxRetries});
});

test("reachable states and unique transitions match the finite specification", () => {
  const key = job => job.state + ":" + job.attempts;
  const states = new Map([[key(initial), initial]]);
  const transitions = new Set();
  for (const [from, job] of states) {
    for (const event of events) {
      const next = stepRetry(job, event);
      assert.ok(next.attempts >= 0 && next.attempts <= maxRetries);
      if (job.state === "cancelled") assert.equal(next.state, "cancelled");
      if (next.state === "delivered" && job.state !== "delivered") assert.equal(job.state, "dispatching");
      const to = key(next);
      if (!states.has(to)) states.set(to, next);
      transitions.add(from + "->" + to);
    }
  }
  assert.equal(states.size, 13);
  assert.equal(transitions.size, 29);
  console.log("reachable=13 unique_transitions=29");
});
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

:::details retry-release/compare-model.mjs

```js:retry-release/compare-model.mjs
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { events, initial, stepRetry } from "./step-retry.mjs";

const byId = new Map();
const modelEdges = [];
for (const line of readFileSync(process.argv[2],"utf8").split("\n")){
  const state = /^\s*(s\d+): state="([^"]+)" attempts=(\d+)/.exec(line);
  if(state)byId.set(state[1],state[2]+":"+state[3]);
  const edge = /^\s*(s\d+) --> (s\d+):/.exec(line);
  if(edge)modelEdges.push([edge[1],edge[2]]);
}
const edgeKey = (from,to) => from+" -> "+to;
const expected = new Set(modelEdges.map(([from,to])=>edgeKey(byId.get(from),byId.get(to))));
const key = job => job.state+":"+job.attempts;
const actualStates = new Map([[key(initial),initial]]);
const actualEdges = new Set();
for(const [from,job] of actualStates){
  for(const event of events){
    const next = stepRetry(job,event);
    const to = key(next);
    if(!actualStates.has(to))actualStates.set(to,next);
    if(from!==to)actualEdges.add(edgeKey(from,to));
  }
}
assert.deepEqual(new Set(actualStates.keys()),new Set(byId.values()));
assert.deepEqual(actualEdges,expected);
console.log(JSON.stringify({states:actualStates.size,unlabelledNonSelfTransitions:actualEdges.size,sameReachabilityGraph:true}));
```

:::

:::details retry-release/VERIFY.md

```markdown:retry-release/VERIFY.md
# Retry verification

Sync target: 51f3409a2ffc8864086201333dcea9e8179bc0e8

Run node --test and pinned Statechart with formal/DeliveryRetry.tla and its cfg, then compare-model.mjs with the generated chart.mmd.
The code comparison checks the reachable state identities and the unlabelled edges between distinct reachable states. Keep the negative model and code checks with the recorded run.
```

:::
