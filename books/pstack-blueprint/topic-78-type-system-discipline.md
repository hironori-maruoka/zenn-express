---
title: "原則 13 type-system-discipline ── 型で扱う状態と操作を限定する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 13 type-system-discipline |
| 何ができるか | 状態や操作の違いを型に表し、あり得ない値が通らないことを検査する。 |
| 使うとき | 境界の生データを、内部で安全に扱える型やイベントに絞るとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Type System Discipline は「型システムの規律」。不正な値を内部に持ち込まない設計を指します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-type-system-discipline/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　配送イベントを入口で検査し、内部で扱える操作を型で限定する。

**実行する理由**　実行時に外部から来る文字列と、コードが内部関数に渡す引数で、未知のイベントを防ぐ方法が異なるためです。

**実務での入力例**

> `/pstack:poteto-mode` 配送ジョブが未知のイベントを扱わないようにしたいです。
>
> 外から来た文字列は入口で検査する設計にしてください。
>
> さらに、内部関数に無効なイベントを直接渡すコードを型検査で拒否できるか確認してください。

:::details 実演で使った入力（当時の記録）

最初の実装セッションはターン上限に達しました。2つ目の入力は、移行後の状態を点検した対話です。

**入力 1**

> /pstack:poteto-mode 教材操作者として作成済み PLAN.md の実行を承認します。固定版 refactoring プレイブックと redesign-from-first-principles、outcome-oriented-execution、type-system-discipline、migrate-callers-then-delete-legacy-apis を読み、現在の振る舞いを先にテストで固定してから内部APIを移し、旧呼出し元が残らず、同じ公開インターフェイスの検査が通るところまで進めてください。この段階では仕様を増やさないでください。

**入力 2**

> /pstack:poteto-mode 配送の内部移行の続きです。refactoring と migrate-callers-then-delete-legacy-apis の実ファイルを確認し、現在の作業ファイルを点検して、移行前の呼び出しと同じ結果かをテストしてください。実装済み・未実装と、型の検査を実際にできたかを証拠で分けて報告してください。仕様変更はしない。

:::

### コマンド実行後の流れ

![生の入力の判定と、内部関数の型検査を分ける。実行時の入口。外から文字列が届く。受付のparseEventで内容を検査。許された操作をイベント型へ。別に行った静的型検査。内部関数にteleportを直接渡す。イベント型の外なのでTS2345。](/images/pstack-blueprint/illustrations/topic-78-type-system-discipline.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　初回：受付で生の入力をイベント型へ変換"] --> S2["2　別の対話：型検査は承認待ち"]
    S2 --> S3["3　後続で正常例と無効な直接呼び出しを比較"]
```

1. **初回の移行で、生の入力を受付でイベント型に変換する。** 許可されたイベントだけが配送処理に渡る形へ変更しました。実装の対話はターン上限に達しました。
2. **別の対話で移行後のコードを点検する。** `/pstack:poteto-mode` で作業ファイルを確認しました。この対話で型検査の実行は承認待ちでした。
3. **後続で正常例と無効な直接呼び出しを比較。** 後続の教材検査で基準コードと無効な `teleport` を別々に型検査する。

### 実行結果

後続の静的型検査では、基準コードは合格し、内部関数に `teleport` を直接渡すと `TS2345` が返りました。この抜粋で示すのは静的型検査の結果です。外部入力を扱う `parseEvent` の実行時判定は別の確認項目です。

**教材の検査ログ（抜粋）**

```text
invalid-event.mts(2,15): error TS2345: Argument of type '"teleport"' is not assignable to parameter of type 'Event'.
```

## 補足

`parseEvent` は文字列が許されたイベントかを判定する入口。`teleport` は教材の無効イベント。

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

:::details invalid-event.mts

```ts:invalid-event.mts
import { step } from "./step.mjs";
step("ready", "teleport");
```

:::
