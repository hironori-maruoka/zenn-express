---
title: "スキル 16 /swarm ── 独立作業を分担する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 16 `/swarm` |
| 何ができるか | 異なる調査や検証を並列に頼み、共通の報告形式で根拠をまとめる。 |
| 使うとき | 独立できる複数の作業を同時に依頼し、それぞれの成果を確認するとき。 |
| 呼び出し方 | `/pstack:swarm` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Swarm は「群れ」。独立した作業を複数の担当に分けて進める様子を表します。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/swarm/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　独立した整形と件数計算の検査を並行で分担する。

**実行する理由**　担当ごとに入力と検査を分け、どちらの結果かを追えるようにするためです。

**実務での入力例**

> `/pstack:swarm` 名前整形と件数計算のローカル差分を別々の担当に検査させてください。
>
> 各担当は割り当てたテストだけを実行してください。
>
> 実行コマンドと成否を、担当別にまとめてください。

:::details 実演で使った入力（当時の記録）

**入力 1**

> /pstack:swarm 教材の二つの独立変更をレビューします。固定版 swarm、interrogate、separate-before-serializing-shared-state、opening-a-pr、babysit、autopilot-full を参照し、各ローカルworktreeで変更とテストが分離されていることを実際に確認してください。可能なら実装者とは別の二人の読み取り担当に検査を分けて、結果を統合します。GitHubへの書き込みとマージは対象外なので未実施と明記。

**入力 2**

> /pstack:swarm 固定版 /swarm で、ローカルだけの2コミットを独立した2担当に検査してもらいます。担当Aには単純なコマンド「node checks/format-probe.mjs」だけ、Bには「node checks/count-probe.mjs」だけを実行するように指定してください。シェルで連結、引用、Unicodeを使うコマンドを組み立てないでください。テストは各自に割り当てた合成ファイルだけ。対象はA 6c6fd2d、B 90bf48e のコミットから著者が抽出したファイルです。作業前と後に本人が指定範囲を読む。両担当の実際のコマンド、標準出力と成否を統合で報告してください。外部接続やファイルの変更なし。

:::

### コマンド実行後の流れ

![整形と計数を別担当が、別の場所で確かめる。整形の担当。前後の空白を処理。担当分の2条件に合格。計数の担当。空と要素ありを検査。担当分の2条件に合格。](/images/pstack-blueprint/illustrations/topic-46-swarm.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　担当に振り分けるが初回の実行は停止"] --> S2["2　別試行で整形と計数の検査を分ける"]
    S2 --> S3["3　担当別の出力と抽出元を照合"]
```

1. **担当に振り分けるが初回の実行は停止。** 先行試行で /pstack:swarm の担当に別worktreeと各コミットを渡したが、Bashの制限で担当の検査は止まった。
2. **別試行で整形と計数の検査を分ける。** 別試行では、教材の抽出コピーを整形と計数に分け、各担当へ単独のNode検査を渡した。
3. **担当別の出力と抽出元を照合。** 著者が抽出元と担当の出力を照合した。計数担当のコミット参照は未確認として残した。

### 実行結果

別試行で各担当が2条件ずつ実行して合格。ツール制限で止まった先行試行は別に記録した。

**教材の検査ログ（抜粋）**

```text
{"formatted":"a  b","unicodePreserved":true,"pass":2}
{"empty":0,"two":2,"pass":2}
```

## 補足

整形は内部空白の維持、計数は0件と2件の入力を題材にした。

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
