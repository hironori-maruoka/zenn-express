---
title: "スキル 30 /maintain-formal-verification-skill ── 形式検証を維持する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 30 `/maintain-formal-verification-skill` |
| 何ができるか | 仕様変更が影響する性質と状態を見直し、適切な条件で検証をやり直す。 |
| 使うとき | 検証対象の実装や仕様が変わった後に、検証モデル・検査・対象コミットをそろえ直すとき。 |
| 呼び出し方 | `/pstack:maintain-formal-verification-skill` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Maintain formal verification skill は、既存の形式検証スキルを実装の変更に合わせて保守するという名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-formal-verification-skill/SKILL.md) |

## 実演

### 実行環境

正常モデルを著者が検査したTLCレポートを用意済み。検証には別のJava環境を使用。

### コマンドの概要と意図

**コマンド概要**　再試行の追加後に配送コードと形式モデルを照合する。

**実行する理由**　古い合格記録が変更後の実装まで保証するように読まれないよう、現行の分岐・検査・保証範囲を確認するためです。

**実務での入力例**

> `/pstack:maintain-formal-verification-skill` 配送ジョブに再試行を追加しました。
>
> 新しい分岐と形式モデルを照合し、既存テストと追加テストを実行してください。
>
> TLCの既存記録と今回の実測を分け、保証範囲を残してください。

:::details 実演で使った入力（当時の記録）

> /pstack:maintain-formal-verification-skill 先に製品側作業として教材 retry-release/step-retry.mjs と retry-release/step-retry.test.mjs が追加され、再試行が実装されました。固定版 /maintain-formal-verification-skill とアダプターを読み、変更した分岐と formal/DeliveryRetry.tla の対応、既存9件＋新4件の検査、新しいモデルの成立/失敗の外部実測、保証範囲を整理してください。コード・既存のスキル・やりとり原本は編集しないで、照合の記録 retry-release/verification-sync.md を一つ作る。bashで許可されるなら node --test retry-release/step-retry.test.mjs を実行し、結果を記録。TLCは著者の別実施ログを参照し、自分が走らせていない場合はそう明記。外部操作なし。

:::

### コマンド実行後の流れ

![モデルと実装の配達条件を、変更後も揃える。モデルを探索。再試行も含む配送の状態を調べる。実装のグラフと照合。自己ループとイベント名を除く。13状態・16遷移が一致。条件を壊した版。TLCの反例とテスト失敗。](/images/pstack-blueprint/illustrations/topic-60-maintain-formal-verification-skill.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　Claude Codeが分岐とNodeテストを確認"] --> S2["2　照合結果を記録しTLC再検査は保留"]
    S2 --> S3["3　後続で到達グラフと負例を検査"]
```

1. **Claude Codeが分岐とNodeテストを確認。** Claude Codeが再試行を加えた実装の分岐をモデルと照合し、Node.jsの既存9件と新規4件を実行する。
2. **照合結果を記録しTLC再検査は保留。** Claude Codeが照合結果を `verification-sync.md` に記録する。この対話ではJavaが使えず、対象コードより古いTLCレポートを参照し、TLCでの再検査は保留とする。
3. **後続で到達グラフと負例を検査。** 著者が後続の検査で、自己ループを除いた到達グラフをイベント名なしで実装と照合する。再試行中に配達できるように壊した版では、TLCとNode.jsのテストが違反を検出する。

### 実行結果

Claude Codeが実行したNode.jsのテストは13件すべて合格しました。後続の検査では、到達状態と遷移先が13状態と16遷移で一致し、同期先を `51f3409` と記録しました。負例ではTLCが `DeliveredOnlyFromDispatching` の違反を検出し、Node.jsのテストは2件が失敗しました。元に戻すと4件すべて合格しました。

**後続のグラフ照合ログ（抜粋）**

```text
{"states":13,"unlabelledNonSelfTransitions":16,"sameReachabilityGraph":true}
```

**再試行中に配達できるように変えた版のNode.jsログ（抜粋）**

```text
mutated code exit=1
ℹ tests 4
ℹ pass 2
ℹ fail 2
```

## 補足

旧モデルには再試行がない。現行の教材は再試行状態と失敗・再試行イベントを含む。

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
