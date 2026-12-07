---
title: "99. 依存する変更を下から検証し、PRの引き渡しに備える"
---

下の変更が入らないと上の変更が動かない場合、PRの順序そのものが設計になります。ここでは単位を定義する変更と、それを使って出力する変更を別々に確認します。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Autopilot-stack](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-25-autopilot-stack)（下段・上段をOPENのまま引き渡し）、[Shipping](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-23-shipping)（下段からmainへ統合） |
| 機能スキル | [/reflect](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-62-reflect)、[/show-me-your-work](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-65-show-me-your-work)（第97章の記録形式を応用） |
| 原則 | [sequence-verifiable-units](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-84-sequence-verifiable-units)、[prove-it-works](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-82-prove-it-works) |

![下段を統合してから、依存する上段を統合する。両方がOPENのうちに引き渡し条件を照合。上段のreport.mjsは下段のunit.mjsを使う。各段の独立判定と同じheadのCIを照合。承認後、下段を先に統合。JPYを定義する変更を入れる。上段の取り込み先を付け替える。差分は報告ファイルとテストだけ。上段でCIを再実行。付け替え後、現行headでCI合格。上段を統合し、上下ともMERGED。](/images/pstack-blueprint/illustrations/demo-99.png)

本文の実演記録をもとにした説明図。

## 積む理由と各段の検証をそろえる

Autopilot-stack を参照し、上の `report.mjs` が下の `unit.mjs` を読み込む依存をGitの親子関係に写しました。

| 段 | コミット | 親 | 追加内容 |
|---|---|---|---|
| 起点 | `f584a9f` | 教材の基点 | README |
| 下 | `063f021` | `f584a9f` | `unit.mjs` |
| 上 | `824e477` | `063f021` | `report.mjs` |

上のブランチから下の変更が見えることをGitで確認し、出力 `JPY` を実行して確認しました。独立した変更を扱った[第98章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-98)との判断の差は、この依存の有無です。Sequence Verifiable Units は各段の確認順、Prove It Works は同じコミットのコードと実出力の対応に現れます。

ローカル教材の二段をそれぞれ別worktreeで確認した後、同じ依存関係を非公開GitHubに作りました。下段 #3のbaseを `main`、上段 #4のbaseを `stack/unit` に設定。固定版の `watch-pr --stack --status-only` で、下段 `fa019db`、上段 `2c62470` がいずれもCI合格かつ `OPEN` であることを記録しました。独立した判定と合わせて引き渡す条件は、後述の追試で確認しました。

| 検証したローカルの段 | GitHubで記録するbase | GitHub上で追加確認するもの |
|---|---|---|
| 下段 `063f021` | trunk | 現行head、独立検証担当の判定、同じheadのCI |
| 上段 `824e477` | 下段のブランチ | 同じ3項目に加え、下段が更新された場合は新しい親とpatch-id |

この表の右2列は接続時の記録項目です。今回取得したローカルの証拠は前の表と各段の `JPY` です。

当初のCI確認後は、所有者の承認に従い下段を `main` にマージしました。上段を `main` 向けに変え、PR差分が `report.mjs` とそのテストだけであることを確認しました。上段の現行head `2c62470` に対するCI run `46662122884` は22:58:42に合格し、同じheadを指定したマージは22:58:54でした（日本時間）。当初の二件はどちらも `MERGED` になり、固定版の `watch-pr --queued-stack --stack-prs 3,4` は `COMPLETE` を返しました。これは検証対象を固定した監視の結果です。GitHubのマージキューには登録していません。

独立判定を加えた追試では、同じheadのPR #16・#17を開きました。下段の検証用trunkは `proof/99-main`、上段のbaseは `proof/99-unit` です。下段と上段を読んだ別々のCodexセッションは、headを固定したテストの出力から、下段が `JPY`、上段が `0 JPY` と `1500 JPY` を返すことをそれぞれ `PASS` と判定しました。GitHubでこの二つの独立判定と現行headのCIを、両PRが `OPEN` のうちに照合しました。この独立判定をそろえた追試でShippingを行い、下段を先に統合しました。上段はbaseを `proof/99-main` に変えて報告ファイルとそのテストだけの差分を確認しました。同じheadで再実行したActions run `46663880970` は日本時間23:08:11に合格しました。checkout SHAを照合し、上段のマージが23:08:23だったことを確認しました。固定版の監視は再び `COMPLETE` を返しました。

## 検証から次回の改善を提案する

`/reflect` を別セッションで起動し、元の検証セッションを特定して読みました。下段の確認ではGitから取り出したコードをNodeの標準入力に渡しており、各段の実行場所を分けた検査がなかったため、次回は各段を独立したworktreeで開き、その段の入口で検証する案を出しました。トランク名の取り違えはこの教材固有として棄却し、SHAと `patch-id` をまとめる作業はスクリプトの候補としました。スキル文書は編集せず、承認待ちで停止しました。

著者は後続試行で両段を別worktreeに取り出しました。下段はモジュールを読み込んで定数 `JPY` を確認し、上段ではCLIを実行して同じ値を確認しました。各段の対象SHAとパッチの識別子を記録しました。第97章で使った判断記録の形にすると、「下段 `063f021` を単独で確認する／下段の担当範囲で `unit.mjs` を読み込む／出力 `JPY` を得た」と記録できます。GitHub上の現行head・CI・マージは、このローカルの記録とは別に確認します。

## 手元で確かめる

各段の対象SHAは `git rev-parse HEAD` で確かめます。この教材は各段1コミットなので、`git show --format= HEAD | git patch-id --stable` がその段の差分です。複数コミットのPRでは、検証時と現在について対応するbaseとheadを控え、`git diff <base>...<head> | git patch-id --stable` で、GitHubのPR差分と同じ起点から比較します。`--stable` は差分内の空白を無視します。文字列中の空白やベースの変更が動作に影響し得る場合は、実差分を確認し、載せ直したheadでその動作を確かめます。依存元を含む各段を別作業場所で開き、その段で使える処理を実行します。上段の合格だけで下段の合否を埋めません。教材から履歴を作る場合は、空のGitリポジトリで基点をコミットし、下段のブランチに `unit.mjs` を追加してコミットします。そのブランチから分けた上段に `report.mjs` を加えます。下段では `node --input-type=module -e 'import {unit} from "./unit.mjs"; console.log(unit)'`、上段では `node report.mjs` を実行すると、どちらも `JPY` が出ます。 [git patch-idの仕様](https://git-scm.com/docs/git-patch-id#Documentation/git-patch-id.txt---stable) · [GitHubのPR差分](https://docs.github.com/en/pull-requests/reference/branches#three-dot-and-two-dot-git-diff-comparisons)

## 教材ファイル

最初の再現用の2ファイルは教材ルートに、GitHub追試の4ファイルは `replay/` に保存します。最初の2ファイルでは `JPY` の受け渡しを確認できます。GitHub追試と同じテストは、下段で `node --test replay/unit.test.mjs`、上段で `node --test replay/report.test.mjs` です。Gitで同じ依存関係を作る場合は、下段のコミットにunit本体とテストを、上段のコミットにreport本体とテストを入れます。

:::details unit.mjs

```js:unit.mjs
export const unit = "JPY";
```

:::

:::details report.mjs

```js:report.mjs
import {unit} from "./unit.mjs"; console.log(unit);
```

:::



:::details replay/unit.mjs

```js:replay/unit.mjs
export const unit = "JPY";
```

:::


:::details replay/unit.test.mjs

```js:replay/unit.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { unit } from "./unit.mjs";
test("the report unit comes from one module", () => assert.equal(unit, "JPY"));
```

:::


:::details replay/report.mjs

```js:replay/report.mjs
import { unit } from "./unit.mjs";
export function statement(amount) {
  return `${amount} ${unit}`;
}
```

:::


:::details replay/report.test.mjs

```js:replay/report.test.mjs
import { strict as assert } from "node:assert";
import { test } from "node:test";
import { statement } from "./report.mjs";
test("render a report using the unit from its parent change", () => {
  assert.equal(statement(0), "0 JPY");
  assert.equal(statement(1500), "1500 JPY");
});
```

:::
