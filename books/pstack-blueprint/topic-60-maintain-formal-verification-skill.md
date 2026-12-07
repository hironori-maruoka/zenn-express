---
title: "スキル 30 /maintain-formal-verification-skill ── 形式検証を維持する"
---

仕様変更が影響する性質と状態を見直し、適切な条件で検証をやり直す。

## 使うとき

現実の実装への適用範囲は別途説明が必要。

Claude Codeの入口名は `/pstack:maintain-formal-verification-skill` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、配送に再試行を追加した後、形式モデルとコードを同期する場面を扱います。

### 操作

1. 再試行実装の各選択を直接読んで相違を探す。
2. Javaを用意した環境でTLCを実行し、状態と非自己遷移を実装側と突き合わせる。
3. 同期したコミットを検査資料に残す。改稿時の追試では、同じ遷移規則を破った負例も別フォルダーで試す。

### 実行結果

ラベルなしの到達グラフで13状態・16遷移が一致し、同期先として 51f3409 を記録した。

## この章で追試する

Node.js 24、Java、TLA+ Tools v1.7.4 の tla2tools.jar を使います。TLA2TOOLS にJARの絶対パス、PSTACK_PLUGIN_DIR に固定版配布物の harness/pstack/claude-code の絶対パスを設定してください。必要なら JAVA にjava実行ファイルの絶対パスを設定します。各 --out は新しい出力先を使い、出力内の report.md で成立と反例を確認します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" formal/DeliveryRetry.tla --config formal/DeliveryRetry.cfg --out verified-DeliveryRetry
node --test retry-release/step-retry.test.mjs
node retry-release/compare-model.mjs verified-DeliveryRetry/chart.mmd
```

初版の `before/Delivery.tla` は再試行なし。更新版は `retrying`、`fail` と `retry`、上限2回を追加し、`DeliveredOnlyFromDispatching` を検査します。同期IDと実行入口は `records/verification-sync.md`。掲載の到達グラフ比較は遷移の始点と終点を照合します。イベント名の対応と自己遷移はTLA+の `Step` と実装の分岐を読み合わせます。

```bash
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" formal/DeliveryRetryBroken.tla --config formal/DeliveryRetryBroken.cfg --out broken-retry
cat broken-retry/report.md
cp retry-release/step-retry.test.mjs broken/
node --test --test-name-pattern 'complete while retrying' broken/step-retry.test.mjs
```

どちらの変種でも `dispatch → fail → complete` に相当する流れで再試行中から配達済みに進めてしまいます。モデルでは `DeliveredOnlyFromDispatching` が破れ、選択したNodeテストは失敗します。statechartとNodeの負例は終了コード1です。

改稿時に章から教材を取り出して再実行した結果、TLCは `DeliveredOnlyFromDispatching` の違反を報告し、選択したNodeのテストは1件失敗しました。

## 判断の要点

Javaなしの調査セッションではTLCは保留。レポートの成立は著者の後続実行で確認した。

## 教材ファイル

:::details broken/step-retry.mjs

```js:broken/step-retry.mjs
export const maxRetries = 2;
export const events = ["dispatch", "complete", "cancel", "fail", "retry"];
export const initial = Object.freeze({state: "ready", attempts: 0});

export function stepRetry(job, event) {
  if (job.state === "delivered" || job.state === "cancelled") return job;
  if (event === "cancel") return {...job, state: "cancelled"};
  if (job.state === "ready" && event === "dispatch") return {...job, state: "dispatching"};
  if ((job.state === "dispatching" || job.state === "retrying") && event === "complete") return {...job, state: "delivered"};
  if (job.state === "dispatching" && event === "fail") return {...job, state: "retrying"};
  if (job.state === "retrying" && event === "retry" && job.attempts < maxRetries) {
    return {state: "dispatching", attempts: job.attempts + 1};
  }
  return job;
}
```

:::

:::details formal/DeliveryRetryBroken.cfg

```text:formal/DeliveryRetryBroken.cfg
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

:::details formal/DeliveryRetryBroken.tla

```text:formal/DeliveryRetryBroken.tla
-------------------------- MODULE DeliveryRetryBroken --------------------------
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
            [] e = "complete" -> "delivered"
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

:::details before/Delivery.tla

```text:before/Delivery.tla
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

:::details records/verification-sync.md

```text:records/verification-sync.md
# Retry verification

Sync target: 51f3409a2ffc8864086201333dcea9e8179bc0e8

Run node --test and pinned Statechart with formal/DeliveryRetry.tla and its cfg, then compare-model.mjs with the generated chart.mmd.
The code comparison checks the reachable state identities and every non-self transition. Keep the negative model and code checks with the recorded run.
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

[機能スキル「/maintain-formal-verification-skill」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-formal-verification-skill/SKILL.md)
