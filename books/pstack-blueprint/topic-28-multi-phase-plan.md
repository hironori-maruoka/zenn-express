---
title: "プレイブック 20 Multi-phase plan ── 段階計画"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 20 Multi-phase plan |
| 何ができるか | 依存関係、作業単位、各段階の合格条件を示した計画書を渡す。 |
| 使うとき | 複数の段階を持つ移行や変更で、順序・依存・各段階の合格条件を先に決めるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Multi-phase plan は「複数段階の計画」。各段階の依存と完了条件を定めます。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　配送APIの移行を依存順と合格条件付きで計画する。

**実行する理由**　内部の呼び出し先をまとめて変える前に、段階ごとに何を検査するか、どこで止められるかを決めるためです。

**実務での入力例**

> `/pstack:poteto-mode` 配送ジョブの内部APIを段階的に移行したいです。
>
> 現行の呼び出し元を調べ、各段階の依存関係と合格条件を整理してください。
>
> 取消後に配達できない契約も含め、実装前の引き渡しで止めてください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 配送ジョブの内部API移行を段階で計画し、引き渡しで止めてください。固定版 multi-phase-plan プレイブックと blast-radius スキルを参照し、現行呼出し元、独立の範囲、取消後の配達不可、互換性、型の条件、合格条件を挙げてください。実装はまだ不要です。

:::

### コマンド実行後の流れ

![APIを替える前に、壊せない挙動を決める。条件を列挙。取消のあとで配達しない。計画を二段にする。先に検査、次にAPI置換。計画を渡す。実装は次のセッションへ。](/images/pstack-blueprint/illustrations/topic-28-multi-phase-plan.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　取消と配達の外部条件を列挙"] --> S2["2　検査とAPI置換を別段階に分ける"]
    S2 --> S3["3　計画を渡して実装は別セッションへ"]
```

1. **取消と配達の外部条件を列挙。** 外から見える取消と配達の挙動を列挙する。
2. **検査とAPI置換を別段階に分ける。** 特性化テストの合格と旧APIの置き換えを別の確認点にする。
3. **計画を渡して実装は別セッションへ。** 計画を書いたところで止め、別の担当セッションが実装に進む。

### 実行結果

計画担当は実装前で停止。次の実行で旧・新CLIとも cancelled になることを確かめた。

**教材の検査ログ（抜粋）**

```text
cancelled
```

## 補足

配送ジョブは取消後に配達済みへ変化しない。この契約を移行前後の基準にした。

:::details plan/PLAN.md

```text:plan/PLAN.md
# 配送ジョブ内部API移行計画

目標: `oldStep(state, event)` を型付きの新しい遷移APIへ移し、旧APIを同じ波で消す。外から見える挙動は変えない。再試行は別変更で、この計画に含めない。
状態: 計画のみ。実装は未着手。実行はオペレーターの明示的な go から。

## PR 一覧と依存グラフ

着地順: PR1, PR2, PR3。PR1 と PR2 は独立で、どちらも trunk から分岐する。PR3 は両方を待つ。

| PR | 依存 | 触るファイル | レビュー待ち |
| --- | --- | --- | --- |
| PR1 特性化テスト | なし（trunk） | `test/characterization.test.mjs`（新規） | 不要 |
| PR2 新API追加 | なし（trunk） | `step.mjs`、`step.d.ts` かJSDoc、`test/equivalence.test.mjs`（新規） | 不要 |
| PR3 呼出し元移行と旧API削除 | PR1, PR2 | `run.mjs`、`job.mjs`（削除）、`test/equivalence.test.mjs`（削除または更新） | 必要 |

PR1 と PR2 は触るファイルが重ならない。重なりの調整は不要。

## PR1 特性化テスト

- [ ] 依存: なし。trunk から分岐。
- [ ] 触る: `test/characterization.test.mjs` のみ。
- [ ] 変更: 現行 `oldStep` の全 4 状態 × 3 イベント + 未知イベント 1 件を表で固定する。`run` の列も固定する。
- [ ] 見える結果: `node --test` が上の表と実行結果の全行で通る。
- [ ] 単体: 全表の行を assert する。`cancelled` 行は全イベントで `cancelled`。
- [ ] 実機: `node run.mjs cancel complete` が `cancelled`、`node run.mjs dispatch cancel complete` が `cancelled`、`node run.mjs bogus` が `ready` を出す。pass 条件は stdout の完全一致。
- [ ] 性能: 対象外とし、理由を PR に書く（純粋関数の表引き、I/O なし）。ここで「性能は検証済み」とは書かない。
- [ ] 負の確認: 一時的に `oldStep` の `cancel` 分岐を壊すとテストが落ちることを一度見せ、戻す。

## PR2 新API追加

- [ ] 依存: なし。trunk から分岐。
- [ ] 触る: `step.mjs`（新規）、型定義、`test/equivalence.test.mjs`（新規）。`job.mjs` と `run.mjs` は触らない。
- [ ] 変更: 型付きの `step` と遷移表を追加する。旧APIは残す。
- [ ] 見える結果: 全 4 状態 × 3 イベント + 未知入力で `step` と `oldStep` が同じ値を返す。
- [ ] 単体: 上記の等価テスト。未知イベントは境界の解析側で落ち、`step` には渡らないことを確認する。
- [ ] 実機: `step` を import する小さなスクリプトで `cancel complete` を畳み込み、`cancelled` を得る。pass 条件は stdout が `cancelled`。
- [ ] 型: 網羅検査が効くことを確認する。`Event` に値を一つ足して表を直さないと検査が落ちることを一度見せ、戻す。`tsc` が無ければ実行時テストで代替し、そう書く。
- [ ] 性能: 指標は 100 万イベントの畳み込み時間。プローブは `node` の小スクリプト。trunk の `oldStep` 版を先に測る。失敗の閾値はその測定値の 2 倍。数値は計画時点で未測定。

## PR3 呼出し元移行と旧API削除（レビュー待ち）

- [ ] 依存: PR1 と PR2 が着地済み。
- [ ] 触る: `run.mjs`、`job.mjs`（削除）、等価テストの整理。
- [ ] 着手前の確認: `rg -n "oldStep"` が `run.mjs` と `job.mjs` と PR2 のテストだけを返す。
- [ ] 変更: `run.mjs` が `parseEvent` と `step` を使う。`oldStep` と `job.mjs` を削除する。旧API専用のテストは消し、新しい契約を assert するテストだけ残す。
- [ ] 見える結果: `rg -n "oldStep"` が 0 件。PR1 の特性化テストが無修正で通る。
- [ ] 単体: PR1 のテストが一行も編集されずに通る。編集が要るなら互換性違反として止める。
- [ ] 実機: 次の stdout を `node run.mjs` で比較する。`dispatch complete` は `delivered`、`cancel complete` は `cancelled`、`dispatch cancel complete` は `cancelled`、`dispatch complete cancel` は `delivered`、`complete` は `ready`、`bogus` は `ready`。PR 前の trunk の出力との差分が空であることが pass 条件。
- [ ] 性能: PR2 で測った trunk 基準の 2 倍を超えたら失敗。
- [ ] レビュー: CLI の出力と削除範囲が絡むため、オペレーターのレビュー後にマージする。

## 合格条件（全体）

- 取消後の配達不可: `cancelled` からの全イベントが `cancelled`。PR1、PR2、PR3 の三か所で検証する。
- 互換性: PR1 のテストが PR3 の後も無修正で通り、CLI の stdout が trunk と一致する。
- 型: 閉じた共用体、網羅検査、境界での一度きりの解析。
- 削除: `rg -n "oldStep"` が 0 件。
- 範囲: 再試行に関する変更が差分に一行もない。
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
