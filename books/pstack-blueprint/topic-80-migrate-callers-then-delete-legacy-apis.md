---
title: "原則 15 migrate-callers-then-delete-legacy-apis ── 呼び出し元を移して旧APIを消す"
---

利用者を列挙して新APIに移し、旧APIや参照が残っていないことを調べる。

## 使うとき

既に外部公開された契約には影響と移行方法を別途検討する。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、配送の旧APIを消す順番を、呼び出し元の移行から決める場面を扱います。

### 操作

1. 旧名の参照をCLI、テスト、入力処理で列挙する。
2. 利用箇所を新しいAPIへすべて移行する。
3. 旧名を削除した後、基準のCLIと同じ出力になるか確認する。

### 実行結果

旧・新版とも cancel complete に対して cancelled。移行用テスト9件が合格した。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node .baseline-check/run.mjs cancel complete
node run.mjs cancel complete
node --test test/characterization.test.mjs test/step.test.mjs
```

教材の `.baseline-check/` は移行前のバックアップです。`rg -n 'oldStep' .baseline-check` を実行すると、`job.mjs` の定義、`run.mjs` のimportと `reduce` が見つかります。当初の記録でも、旧APIの直接利用はこのCLIだけで、テストはまだありませんでした。追加した特性化テストはCLIの契約を守るためのもので、旧APIの直接利用者とは別に追います。`rg -n 'oldStep' step.mjs run.mjs test` は製品の入口とテストを検索します。製品の呼び出しは移行済みで、残る検索結果があれば、比較専用の旧版参照と実行時の参照に分けます。`node .baseline-check/run.mjs cancel complete` と `node run.mjs cancel complete` はどちらも `cancelled` です。

## 判断の要点

互換層を残すかの判断は、残っている呼び出し元とその移行を確認してから行う。

## 教材ファイル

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

[原則「migrate-callers-then-delete-legacy-apis」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md)
