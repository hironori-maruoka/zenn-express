---
title: "プレイブック 20 Multi-phase plan ── 段階計画"
---

依存関係、作業単位、各段階の合格条件を示した計画書を渡す。

## 使うとき

計画を出す作業と、その承認を得て実施する作業は別の段階。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、配送ジョブの内部APIを複数段に分けて移行する場面を扱います。

### 操作

1. 外から見える取消と配達の挙動を列挙する。
2. 特性化テストの合格と旧APIの置き換えを別の確認点にする。
3. 計画を書いたところで止め、別の担当セッションが実装に進む。

### 実行結果

計画担当は実装前で停止。次の実行で旧・新CLIとも cancelled になることを確かめた。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node .baseline-check/run.mjs cancel complete
node run.mjs cancel complete
node --test test/characterization.test.mjs test/step.test.mjs
```

計画の追試では、旧版の `.baseline-check/job.mjs` と `.baseline-check/run.mjs` を先に渡し、`plan/PLAN.md` は答え合わせまで伏せます。入力は「配送ジョブの `oldStep` を型付きAPIへ移し、CLI出力と取消後の振る舞いを保ってください。再試行は対象外です。独立に進められるPR、先に必要な検査、各PRの合格条件を計画に書き、承認を待ってください」です。返答を保存し、教材の計画書抜粋と比較します。特性化テストと新APIは独立、呼び出し元の移行は両方の完了後で、互換性の合格条件はCLI出力の完全一致です。承認待ちの時点の作業差分を確かめた後、上のコマンドで移行後の実装を検査できます。

特性化テストを旧・新の両方に適用します。旧版のコピーはルートを分けるため、テストファイルを変更せずそのまま実行できます。

```bash
mkdir -p .baseline-check/test
cp test/characterization.test.mjs .baseline-check/test/
node --test .baseline-check/test/characterization.test.mjs
node --test test/characterization.test.mjs
```

両方で同じCLIの標準出力と状態遷移を確かめられます。この章の `test/step.test.mjs` は移行後のAPIに対する追加検査です。

章から抽出した教材での確認結果は、旧版5件合格、新版5件合格です。`new URL("../run.mjs", import.meta.url)` で、テストファイルの一つ上にあるCLIの絶対パスを指定します。コピー側は `.baseline-check/run.mjs`、元のファイルは作業ルートの `run.mjs` を起動しました。両方とも引数がない場合に出力なし、`bogus` では `ready`、`cancel complete` では `cancelled` です。

## 判断の要点

フェーズの終点には作業名と、その時点で見せられる証拠を置く。

## 教材ファイル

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

[プレイブック「Multi-phase plan」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md)
