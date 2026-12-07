---
title: "原則 03 redesign-from-first-principles ── 前提から構造を組み立て直す"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 03 redesign-from-first-principles |
| 何ができるか | 新しい制約が最初からあった場合のモデルを描き、追加の分岐で延命する案と比較する。 |
| 使うとき | 追加分岐や補修が重なり、守りたい制約から設計を組み立て直したいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | First principles は「根本の前提・原理」。Redesign はそこに立ち戻って設計し直すことです。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-redesign-from-first-principles/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　配送の内部APIを状態とイベントから見直す。

**実行する理由**　既存の分岐に条件を追加し続ける前に、配送の状態を一貫して扱える構造へ移すためです。

**実務での入力例**

> `/pstack:poteto-mode` 配送の内部APIを、新しい状態とイベントに合わせて見直したいです。
>
> 承認済みの移行計画に沿って呼び出しを切り替えてください。
>
> 取消後に配達できない契約を同じテストで確認してください。

:::details 実演で使った入力（当時の記録）

最初の実装セッションはターン上限に達しました。2つ目の入力は、移行後の状態を点検した対話です。

**入力 1**

> /pstack:poteto-mode 教材操作者として作成済み PLAN.md の実行を承認します。固定版 refactoring プレイブックと redesign-from-first-principles、outcome-oriented-execution、type-system-discipline、migrate-callers-then-delete-legacy-apis を読み、現在の振る舞いを先にテストで固定してから内部APIを移し、旧呼出し元が残らず、同じ公開インターフェイスの検査が通るところまで進めてください。この段階では仕様を増やさないでください。

**入力 2**

> /pstack:poteto-mode 配送の内部移行の続きです。refactoring と migrate-callers-then-delete-legacy-apis の実ファイルを確認し、現在の作業ファイルを点検して、移行前の呼び出しと同じ結果かをテストしてください。実装済み・未実装と、型の検査を実際にできたかを証拠で分けて報告してください。仕様変更はしない。

:::

### コマンド実行後の流れ

![取消を終端と決め、配達の構造を組み直す。守る前提。取消のあとは配達しない。新しい構造。入力受付と状態遷移を分ける。移行後に点検。両CLIでcancelled、9件合格。](/images/pstack-blueprint/illustrations/topic-68-redesign-from-first-principles.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　初回：取消で終わる状態遷移を設計"] --> S2["2　受付と遷移を分けて移行、対話は上限で停止"]
    S2 --> S3["3　別の対話：移行後の旧・新CLIを照合"]
```

1. **初回の対話で取消を終端として設計する。** 承認済みの移行計画から、取消後は完了イベントを受けても配達済みにならない状態遷移を整理しました。
2. **受付と遷移を分けた時点で、対話は上限に達する。** 入力を検査する処理と配送状態を変える処理を分け、新しいAPIを `run.mjs` から使うところまで差分が残りました。
3. **別の対話で残った差分を点検する。** 移行後のコードを開き、旧・新CLIに `cancel complete` を渡しました。違う内部構造で同じ `cancelled` が返ることを確認しました。

### 実行結果

cancel complete の結果は両版でcancelled。特性化・移行の9件が通った。

**教材の検査ログ（抜粋）**

```text
cancelled
ℹ pass 9
```

## 補足

取消済みを終端状態とし、受け取った完了イベントで配達済みへ戻らない構造を保った。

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
