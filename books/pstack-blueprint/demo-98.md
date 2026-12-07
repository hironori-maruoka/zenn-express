---
title: "98. 独立した変更を並行で検証し、PRの証拠を読む"
---

表示名を整える関数と、行数を数える関数の2件を同時に検証します。作業対象を分けた場合、片方がもう片方の途中ファイルや変更を含まずに検証できるかを確認します。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Opening a PR](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-21-opening-a-pr)（教材PR）、[Babysit](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-22-babysit)（driveで失敗・合格を観察）、[Autopilot-full](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-24-autopilot-full)（担当ごとの作業から承認後の統合まで） |
| 機能スキル | [/swarm](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-46-swarm)（今回のローカル実演）、[/interrogate](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-47-interrogate)（今回のローカル実演） |
| 原則 | [separate-before-serializing-shared-state](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-81-separate-before-serializing-shared-state) |

![整形と計数を分け、PRの証拠を一件ずつ追う。整形の系列。初回 #1はBLOCKER→修正push→READY。追試 #14はOPEN時に独立判定・同じheadのCIが合格。承認後、検証用ブランチへ同じheadで統合。計数の系列。初回 #2は独立した変更でCI合格。追試 #15はOPEN時に独立判定・同じheadのCIが合格。承認後、検証用ブランチへ同じheadで統合。](/images/pstack-blueprint/illustrations/demo-98.png)

本文の実演記録をもとにした説明図。

## 共有前に作業場所を分ける

Separate Before Serializing Shared State を使い、共通の基点からGit worktreeを二つ作りました。各ツリーの変更を別コミットに保存し、別々の作業ディレクトリでテストしました。

| 作業 | コミット | 差分 | その場所での実行 |
|---|---|---|---|
| 表示名の整形 | `6c6fd2d` | `format.mjs` | `format OK` |
| 行数の計数 | `90bf48e` | `count.mjs` | `count OK` |

`/swarm` では変更を書いていない別担当に、一つずつコミットを割り当てました。両担当は参照ファイルを確認して期待SHAと一致させました。担当のツールで差分と実行のBashコマンドが制限されたため、担当結果は `BLOCKED` です。表のテストは著者が独立に実行しました。別の試行では、著者がコミットとバイト単位で一致する教材ファイルを用意し、`/swarm` の2担当が `node checks/format-probe.mjs` と `node checks/count-probe.mjs` を個別に実行しました。出力は整形・計数ともに2条件合格でした。担当のBashが実行できる単独コマンドへ絞ると、担当自身の出力を観察できました。

## PRで合格を判断するとき

Opening a PR は対象ブランチと再現手順をPRに載せる工程です。Babysit では対象SHAのCIとレビューを確認し、修正を積んだら新SHAで確認し直します。Autopilot-full では独立したPRを別担当で進め、操作の権限と証拠がそろった段階で扱います。`/interrogate` では別の2担当に契約を破る例を探すよう依頼しました。担当はBashの許可で停止しました。主担当が実行できた検査では、整形で内部空白・空文字・日本語を保ち、計数で空配列を含む想定例が通りました。続けて著者が同じコミットのファイルを二つの独立セッションに渡し、各担当のNode実行を確認しました。整形は全角空白、日本語、結合文字などを使っても指定どおりでした。計数は普通の配列では合格し、穴のある配列では配列の長さ3と値のある要素2が異なる例を返しました。この教材では穴の扱いを決めていないため、実行結果を残し、不具合判定と修正は保留しました。

## 既出のGitHub実演でCIと変更を照合する

別の教材で、ログCLIの件数表示と使い方のエラー表示を分離し、非公開GitHubリポジトリのPR #1・#2にしました。初回CIは両方成功しましたが、別セッションのレビューが回帰テストの弱さを指摘しました。WARN出力の件数だけを見ていた検査を、順序と末尾改行を含む全文比較へ更新しました。GitHub Actionsで両PRの新しいhead SHAが実際にチェックアウトされ、3/3件と2/2件が合格しました。観察時点の両PRはmain向けでOPENかつ未マージでした。

上は既刊教材です。新版では、整形と計数の2件も個人の非公開GitHubにPRとして作りました。整形のPR #1はhead `81ce7d4` で失敗し、Babysitの `drive` を宣言して固定版の `watch-pr` を起動すると `BLOCKER / failing-checks` が返りました。整形だけを直し、同じPRのhead `8a8d1be` を監視し直すと `READY` になりました。独立した計数のPR #2はhead `07e09c9` で合格しました。別worktreeでも両headを用いてテストを実行しました。所有者が許可した後にheadを照合して両PRを `main` へマージし、GitHub上で `MERGED` を確認しました。

| 既出のログCLI教材 | PRのheadRefOid | CIで記録したCHECKED_OUT_SHA | テスト |
|---|---|---|---:|
| PR #1 件数表示 | `9df7adf` | `9df7adf` | 3/3 |
| PR #2 エラー時の使い方 | `72a2425` | `72a2425` | 2/2 |

表のSHAは短縮表示です。実際の比較では完全なSHAを使いました。

追試では同じheadのPR #14・#15を別の検証用trunk `proof/98-main` に向けて開きました。実装を担当していない別々のCodexセッションが、headと一致する作業ツリーの `node --test format.test.mjs` と `node --test count.test.mjs` の結果をそれぞれ判定しました。整形は外側の空白を削って内部空白を保持し、計数は0件・2件を返すことから、両方を `PASS` としました。PRが `OPEN` の状態で、この判定とCIのSHA・合格がそろったことを記録しました。その後、同じheadを指定して2件を `proof/98-main` に統合しました。

新版のActionsは各PRのhead SHAをcheckoutし、同じSHAをログに出しています。整形の実行は失敗 `46661186456` → 合格 `46661839672`、計数は合格 `46661190759` です。監視の `READY` と、所有者承認後に行う統合を別々に観察しました。

## 手元で確かめる

自分の変更で検査するなら、各 worktree の基点とhead SHAを控え、`git diff --name-only <基点> <head>` で担当の範囲を確かめます。CIへつなぐ場合は、成功の印だけで判断せず、ジョブログのチェックアウトSHAをPRの現在のheadと比べます。

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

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
