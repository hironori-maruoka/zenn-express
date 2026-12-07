---
title: "プレイブック 08 Refactoring ── 振る舞いを保つ内部変更"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 08 Refactoring |
| 何ができるか | 既存の動作を観測可能なテストで固定してから、内部構造を移す。旧APIは呼び出し元と一緒に片付ける。 |
| 使うとき | 利用者が観測できる振る舞いを保ちながら、内部の設計やAPIを移すとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Refactoring は「外から見える振る舞いを保ちながら内部構造を変えること」。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/refactoring.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　配送ジョブの内部APIを移した差分を確認する。

**実行する理由**　呼び出し先の整理で、取消や配達など既存利用者の操作結果が変わっていないかを確かめるためです。

**実務での入力例**

> `/pstack:poteto-mode` 配送ジョブの内部APIの移行が途中です。
>
> 移行前後で同じ操作とテストを実行し、外から見える結果を比べてください。
>
> 残っている呼び出し元と、実行できなかった検査を挙げてください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 配送の内部移行の続きです。refactoring と migrate-callers-then-delete-legacy-apis の実ファイルを確認し、現在の作業ファイルを点検して、移行前の呼び出しと同じ結果かをテストしてください。実装済み・未実装と、型の検査を実際にできたかを証拠で分けて報告してください。仕様変更はしない。

:::

### コマンド実行後の流れ

![配送の内部を替えても、取消結果は同じ。旧CLI。cancel complete → cancelled。内部の移行。呼び出しを新APIへ。新CLI。cancel complete → cancelled。](/images/pstack-blueprint/illustrations/topic-16-refactoring.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　移行後のCLIの入口を読む"] --> S2["2　旧APIへの参照が残る場所を調査"]
    S2 --> S3["3　旧・新CLIに同じ入力を渡す"]
```

1. **移行後のCLIの入口を読む。** 移行後の状態で点検を依頼する。この時点で `run.mjs` は新しい状態遷移APIを使っている。
2. **旧APIへの参照が残る場所を調査。** 旧APIへの参照を検索し、リポジトリ内の実行コードには残らず、残った説明用の参照を区別する。
3. **旧・新CLIに同じ入力を渡す。** 旧・新CLIに同じ入力を渡し、移行用テストを実行する。

### 実行結果

移行後の確認では、旧・新CLIとも `cancel complete` に `cancelled` を返し、移行用テスト9件が通った。型検査はこのセッションで実行できなかった。

**教材の検査ログ（抜粋）**

```text
ℹ fail 0
cancelled
ℹ pass 9
```

## 補足

`cancel complete` は取消後に完了イベントが届く入力。`cancelled` が維持されるかを確かめた。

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
