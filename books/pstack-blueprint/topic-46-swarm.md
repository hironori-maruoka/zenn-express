---
title: "スキル 16 /swarm ── 独立作業を分担する"
---

異なる調査や検証を並列に頼み、共通の報告形式で根拠をまとめる。

## 使うとき

各担当が同じ案を競うなら /arena。

Claude Codeの入口名は `/pstack:swarm` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、独立した整形と計数を複数担当に割り当てる場面を扱います。

### 操作

1. 先行試行で /pstack:swarm の担当に別worktreeと各コミットを渡したが、Bashの制限で担当の検査は止まった。
2. 別試行では、教材の抽出コピーを整形と計数に分け、各担当へ単独のNode検査を渡した。
3. 著者が抽出元と担当の出力を照合した。計数担当のコミット参照は未確認として残した。

### 実行結果

別試行で各担当が2条件ずつ実行して合格。ツール制限で止まった先行試行は別に記録した。

## この章で追試する

以下は整形・計数を個別に確かめるローカル検査です。PRを試す場合は自分の検証用リポジトリでブランチを分け、CIログには git rev-parse HEAD の結果を記録します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node checks/format-probe.mjs
node checks/count-probe.mjs
```

Claude Codeに渡す入力例です。

> /pstack:swarm を使ってください。目的は「独立した整形と計数を複数担当に割り当てる」です。/pstack:swarm で別worktreeと対象コミットを渡す。入力、判断根拠、確認できた範囲を返してください。

自分の教材で作業場所を分けるときは、空の検証リポジトリを初期化し、基点をコミットします。基点で `git worktree add -b lesson/format ../pstack-format HEAD` と `git worktree add -b lesson/count ../pstack-count HEAD` を個別に実行します。整形worktreeに `checks/format*.mjs`、計数worktreeに `checks/count*.mjs` を置き、担当分だけコミットします。

それぞれ別担当へ「このフォルダーの担当ファイルと `git rev-parse HEAD` の値を報告し、整形なら `node checks/format-probe.mjs`、計数なら `node checks/count-probe.mjs` を単独で実行してください。終了結果と合否だけを返してください」と渡します。整形の期待値は内部空白の保持と日本語文字、計数は0件と2件です。

当時の担当コミットは整形 `6c6fd2d` と計数 `90bf48e` です。作業ツリーやGit参照を渡した先行試行では担当側のBash制限により `BLOCKED`。掲載の別試行では、著者が用意した抽出コピーのNode検査を担当が実行しました。計数担当にはGitで対象コミットを確認できない制約が残りました。実際の担当報告は `records/worker-probe.md` です。

## 判断の要点

同時に担当する条件には、依存がないことに加え、独立に成果を検査できる入口が必要。

## 教材ファイル

:::details records/worker-probe.md

```text:records/worker-probe.md
## Swarm report

**Done predicate:** two independent workers each run one probe on their own synthetic file, and I report the commands, stdout and outcome.

**Setup**
- The workers are two `general-purpose` agents on `opus` with high effort. I used that default because the model rule file lives outside the allowed workspace, so I didn't read it.
- Both ran locally, not in worktrees. The probes sit in the untracked `checks/` directory, which a worktree wouldn't contain.
- I read the adapter doc first. `TodoWrite` is disabled in this session, so I tracked the four phases here instead.
- Before fanning out, I read both commit diffs and both probe scripts. They add `format.mjs` (6c6fd2d) and `count.mjs` (90bf48e), each a single line.

| Worker | SHA | Command | Stdout | Exit | Verdict |
|---|---|---|---|---|---|
| A | 6c6fd2d | `node checks/format-probe.mjs` | `{"formatted":"a  b","unicodePreserved":true,"pass":2}` | 0 (inferred) | PASS |
| B | 90bf48e | `node checks/count-probe.mjs` | `{"empty":0,"two":2,"pass":2}` | 0 (inferred) | PASS on the probe, but B reports ISSUES |

Both workers read their assigned files before and after the run and found them unchanged. Both ran `git status --short` afterwards and saw only `?? checks/`, the same as at the start. Neither worker printed an exit code. Both inferred 0 from the absence of errors, which fits with the asserts not throwing.

**Issues**
1. **B couldn't inspect commit 90bf48e.** Its `git show 90bf48e` was denied. I read that commit myself before fanning out: it adds `count.mjs` with `export const count = (rows) => rows.length;`. That matches the text B read in `checks/count.mjs`, but it's my check, not B's.
2. **The probes print fixed JSON.** Passing is shown by the `assert.equal` calls not throwing, not by the printed values.
3. **Blob hashes were not compared.** The probes import the extracted copies in `checks/`, not the root files from the commits. I tried `git hash-object` to compare them, but it needed approval and I did not retry. The match rests on the file text being identical, which A and I checked by reading.
4. **A's first `git -C` call was denied.** It reran as plain `git show 6c6fd2d`, which worked.

**Gaps and dropouts:** none. Both workers returned the SHA and the method their briefs asked for. I did not run the probes myself.
```

:::

:::details checks/format.mjs

```js:checks/format.mjs
export const format = (name) => String(name).trim();
```

:::

:::details checks/count.mjs

```js:checks/count.mjs
export const count = (rows) => rows.length;
```

:::

:::details checks/format-probe.mjs

```js:checks/format-probe.mjs
import assert from "node:assert/strict";
import {format} from "./format.mjs";
const nonAscii = String.fromCodePoint(26085,26412,35486);
assert.equal(format("  a  b  "),"a  b");
assert.equal(format(" "+nonAscii+" "),nonAscii);
console.log(JSON.stringify({formatted:"a  b",unicodePreserved:true,pass:2}));
```

:::

:::details checks/count-probe.mjs

```js:checks/count-probe.mjs
import assert from "node:assert/strict";
import {count} from "./count.mjs";
assert.equal(count([]),0);
assert.equal(count(["x","y"]),2);
console.log(JSON.stringify({empty:0,two:2,pass:2}));
```

:::

[機能スキル「/swarm」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/swarm/SKILL.md)
