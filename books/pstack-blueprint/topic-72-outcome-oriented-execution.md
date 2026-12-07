---
title: "原則 07 outcome-oriented-execution ── 成果まで確かめる"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 07 outcome-oriented-execution |
| 何ができるか | 中間成果の数より、利用者が最終的に何をできるかと、その確認条件を優先する。 |
| 使うとき | 段階的な移行で、検査可能な最終構造と途中の完了条件を決めるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Outcome-oriented execution は「成果を基準に進めること」。移行の途中で保つ範囲を決め、検証できる最終構造に収束させます。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-outcome-oriented-execution/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　配送APIの移行を利用経路と検査の達成で判断する。

**実行する理由**　移行の途中で旧APIも新APIも使われる状態を残さず、利用者への契約を守って完了と判断するためです。

**実務での入力例**

> `/pstack:poteto-mode` 配送の内部API移行を進めてください。
>
> 旧呼び出しが残らず、現在の入口から同じ配送と取消の結果が出ることを確認してください。
>
> 実施できなかった検査は分けて報告してください。

:::details 実演で使った入力（当時の記録）

最初の実装セッションはターン上限に達しました。2つ目の入力は、移行後の状態を点検した対話です。

**入力 1**

> /pstack:poteto-mode 教材操作者として作成済み PLAN.md の実行を承認します。固定版 refactoring プレイブックと redesign-from-first-principles、outcome-oriented-execution、type-system-discipline、migrate-callers-then-delete-legacy-apis を読み、現在の振る舞いを先にテストで固定してから内部APIを移し、旧呼出し元が残らず、同じ公開インターフェイスの検査が通るところまで進めてください。この段階では仕様を増やさないでください。

**入力 2**

> /pstack:poteto-mode 配送の内部移行の続きです。refactoring と migrate-callers-then-delete-legacy-apis の実ファイルを確認し、現在の作業ファイルを点検して、移行前の呼び出しと同じ結果かをテストしてください。実装済み・未実装と、型の検査を実際にできたかを証拠で分けて報告してください。仕様変更はしない。

:::

### コマンド実行後の流れ

![コード変更だけでなく、利用者の結果まで引き取る。コードを確認。新APIを使う入口へ移行。利用者の結果。旧・新CLIともcancelled。検査を照合。移行9件とPR #10のCIが合格。](/images/pstack-blueprint/illustrations/topic-72-outcome-oriented-execution.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　初回：新APIへの移行と挙動維持を条件にする"] --> S2["2　別の対話：旧APIの残存と取消の挙動を確認"]
    S2 --> S3["3　後続の教材PR：現行コミットのCIを確認"]
```

1. **初回の対話で完了条件を決める。** 呼び出し元を新しい内部APIに移し、利用者がCLIから得る結果を保つことを条件にしました。実装を進めた最初の対話はターン上限に達しました。
2. **別の対話で、移行先と利用者に見える挙動を点検する。** `run.mjs` が新APIを呼び、実行コードには旧APIへの参照が残っていないことを確認しました。旧・新のCLIに `cancel complete` を渡すと、両方が `cancelled` を返し、移行用テストも合格しました。
3. **後続の教材PRでCIを確認する。** 教材PR #10でCIが現行コミットを検査し、合格したことを別に確認しました。

### 実行結果

新APIへの移行をコードで確認しました。両CLIは `cancelled` を返し、移行用テスト9件と教材PR #10のCIが合格しました。

**教材の検査ログ（抜粋）**

```text
cancelled
ℹ pass 9
```

## 補足

移行後の構造は、新しい状態遷移APIにCLIから入る。旧版の動作は履歴との比較に使った。

:::details records/exact-head.tsv

```text:records/exact-head.tsv
PR	branch	base	headRefOid	CHECKED_OUT_SHA	CI run	独立判定	OPEN確認時刻 (UTC)	統合時刻 (UTC)
10	lesson/95-refactor	main	8e01d6a0d6930ddb2cfefa63022ec6a52cea7b6b	8e01d6a0d6930ddb2cfefa63022ec6a52cea7b6b	46661456674	対象外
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
