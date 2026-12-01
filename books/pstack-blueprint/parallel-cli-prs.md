---
title: "CLIの独立した変更を、検証済みPRとして受け取る"
---

**機能地図**　「PR・出荷」「分担・検証・長時間作業」「委任」「運用や作業手順を改善」

[前章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/exhibition-arena)では、同じ課題を複数の担当に渡して選択肢を作る手順を扱いました。本章では、ログ整形CLIの独立した変更を二人に割り当てます。各PRの実装、独立検証、CIを結び付け、どのコミットまで引き取れるかを判断します。

:::message
**実演結果**　Claude Codeの2担当が別々のworktreeで変更し、非公開のGitHubにPRを1件ずつ開きました。最初のCIは両方成功しましたが、監査を受けてテストを改善しました。更新後のheadで独立検証・CI・監査を確認し、両PRを未マージで引き渡せる状態にしました。
:::

## 変更の境界と合格条件を決める

教材はNode.jsで動く、小さなログ整形CLIです。初期版の `--level WARN` は対象の2行を表示し、未知のレベル指定はエラーとして終了2になります。この二つの挙動を基準に、同じ `main` のコミットから変更を切り分けます。

| 担当と作業範囲 | 利用者の操作 | 合格条件 |
| --- | --- | --- |
| PR A。引数の `--count` と抽出後の件数出力 | `node cli.mjs --level WARN --count sample.txt`。INFOの1行だけの入力でも同じ操作 | 標準出力がサンプルでは `2`、INFOだけなら `0`。どちらも末尾に改行、終了0 |
| PR B。未知のレベルを指定したときの使い方案内 | `node cli.mjs --level UNKNOWN sample.txt` | 終了2。標準エラーに `Usage:`、有効レベルの `INFO`、`WARN`、`ERROR`、入力ファイル引数とその指定例 |
| 両PRの既存挙動 | `node cli.mjs --level WARN sample.txt` | `WARN retry scheduled` と `WARN cache miss` の2行、終了0 |

ローカルとCIはNode.js 24.11.0に揃え、`node --version` を記録します。Bash、Git、認証済みのGitHub CLIと、対象リポジトリでブランチのpush・PR作成・CIを扱う権限を用意します。`repo` に許可済みの `owner/repo` を入れ、`gh repo view "$repo" --json nameWithOwner,visibility,defaultBranchRef` で接続先と非公開設定を確認します。

`gh` とは別に、Gitが使うHTTPSまたはSSHの認証も確認します。`git remote get-url --all origin` と `git remote get-url --push --all origin` を読み戻し、取得先と送信先のすべてが許可されたリポジトリを指す場合に進めます。 [Gitのリモート確認](https://git-scm.com/docs/git-remote) · [HTTPSでのGitHub CLI認証連携](https://cli.github.com/manual/gh_auth_setup-git)

教材と後掲のワークフローをローカルの `main` にコミットし、検証用リポジトリに `git push origin main` で反映します。GitHub上の既定ブランチが `main` で、`gh api "repos/$repo/git/ref/heads/main" --jq '.object.sha'` がローカルの `git rev-parse main` と一致することを確かめます。このSHAを二つの担当の共通の起点にします。

変更範囲は各担当の `cli.mjs` 内の操作と、担当別のテストファイルです。共通のサンプル入力、整形モジュール、ワークフローはそのまま使います。ここで引き取る証拠の範囲は各PR単体です。後日片方を取り込んだら、残るPRの更新後のheadで両機能と既存挙動を再検証します。

:::details 教材の初期ファイル

`cli.mjs`

```javascript
import { readFile } from 'node:fs/promises';
import { parseArgs } from 'node:util';
import { formatSelected } from './format.mjs';

const levels = new Set(['INFO', 'WARN', 'ERROR']);

try {
  const { values, positionals } = parseArgs({
    options: { level: { type: 'string', default: 'WARN' } },
    allowPositionals: true,
  });
  if (positionals.length !== 1) throw new Error('Specify one input file.');
  if (!levels.has(values.level)) throw new Error(`Unknown level: ${values.level}`);

  const source = await readFile(positionals[0], 'utf8');
  const lines = source.split(/\r?\n/);
  const selected = lines.filter(line => line.startsWith(`${values.level} `));
  process.stdout.write(formatSelected(selected));
} catch (error) {
  process.stderr.write(`${error.message}\n`);
  process.exitCode = 2;
}
```

`format.mjs`

```javascript
export function formatSelected(lines) {
  return lines.length ? `${lines.join('\n')}\n` : '';
}
```

`sample.txt`

```text
INFO queued report
WARN retry scheduled
ERROR report not ready
WARN cache miss
INFO finished
```

:::

## 同じ起点から二つのPRを進める

本章は **Autopilot-stackを参照した教材用の短縮手順** です。公式のAutopilot-stackはAutopilot-fullを土台にして、現在のheadで検証とCIが通ったところで止めます。依存する変更だけを先行PRの上に重ねます。今回の2件は独立しているので、両方とも `main` をベースにします。

教材では、担当分け、完成時の自己検証、独立した実コマンドの検証、差分監査、CI、未マージでの引き渡しを扱います。原本は早い段階でPRを開いてCIと実装を並行させます。教材では各変更が小さく、完成時の証拠の照合に集中するため、自己検証後に最初のPRを開き、full swarmと定期監視を省きます。 [Autopilot-stack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) · [Autopilot-full](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

[付録A](https://zenn.dev/h_m/books/pstack-blueprint/viewer/quick-setup)に従い、pstack v0.15.49を読み込んだClaude Code CLIで、以下を `/pstack:poteto-mode` に渡します。先に対象リポジトリを確認し、PR作成とCIの実行が許可された範囲を依頼に含めます。

教材のリポジトリのルートで、`pstack_dir` に公式のClaude Code用パッケージの絶対パスを入れ、`claude --plugin-dir "$pstack_dir" --add-dir "$pstack_dir"` で起動します。下の依頼の先頭に `/pstack:poteto-mode` を付け、対象の `owner/repo` と起点のSHAを添えます。今回の実演ではClaude Code 2.1.332、Claude Pro、Sonnet 5.5を使いました。Claudeの担当にローカルの実装・コミット・自己検証を任せ、pushとPRの作成は外側の操作で行いました。

> Autopilot-stackを参照した教材用の短縮手順で、ログ整形CLIの独立した2変更を進めます。対象はこの検証用リポジトリです。Aの `--level WARN --count` は、標準出力にサンプルなら2、INFOの1行だけなら0を改行付きで出し、終了0にしてください。Bは未知のレベル指定で終了2とし、標準エラーに `Usage:`、有効レベルINFO・WARN・ERROR、入力ファイル引数とその指定例を出してください。通常のWARN抽出は終了0とし、`WARN retry scheduled` と `WARN cache miss` をこの順序で各行の末尾に改行を付けて出します。回帰テストでは出力全体の一致を確認してください。
>
> 指定の `main` のSHAから、担当とworktreeを分け、A・Bを同じメッセージの二つのAgent呼び出しで並行に起動します。各担当は編集前のHEADを記録し、共通の起点と一致することを確認してください。呼び出しIDと開始・完了を記録します。PRはGitHub CLIでmain向けに一つずつ作ります。各担当は、自分の合格条件と通常抽出を確認するテストを別のファイルに置きます。Aは `test/count.test.mjs`、Bは `test/usage.test.mjs` です。変更対象は担当の処理に関わる `cli.mjs` と担当のテストです。サンプル入力、`format.mjs`、CIワークフローはそのまま使います。Node.js 24.11.0の `node:test` と `node:assert/strict` を使い、テストや補助コードはそのファイル内に収め、追加依存なしで `node --test test/*.test.mjs` を完成headで実行します。自己検証したheadをpushして初回PRを開きます。
>
> どちらのPRにも実装を書いていない担当の実コマンド検証と、別ベンダーの担当による読み取り専用の差分・テスト監査を行います。この監査はCodex CLIで行い、必要なら読者が同じheadで別に実行して記録を戻します。full swarmと定期監視は省略します。自己検証、独立検証、成功したCI、監査のSHAがPRの現行headと一致し、引き渡しを妨げる指摘が解消したら、未マージで引き渡してください。自動マージやマージキューには登録しません。引き渡し後にpushを再開するには、依頼者の許可を得てください。

原本のCursor cloud agentの `environment: "cloud"` は、Claude Codeでは分離したworktreeに対応します。クラウド側のマシンや管理画面自体が必要な工程は、アダプターに沿って `Skipped in Claude Code: <step>. <reason>.` で記録します。原本ではOriginが対象を解決できれば一貫して `origin pr` を使い、その条件を満たさなければ `gh` に切り替えます。本章では手順例をGitHub CLIに揃えるため、教材上の変更として `gh` に固定します。PR作成には `gh pr create` を使います。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md) · [Opening a PR](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md)

主担当はA・Bを同じメッセージ内の二つの `Agent` 呼び出しで起動します。各担当は編集前に `git rev-parse HEAD` を実行します。指定した起点と違う場合は、自分の作業先でそのSHAから作業ブランチを用意し、再照合してから編集します。担当別の作業先、呼び出しID、開始・完了の記録から、稼働時間が重なったか確認します。証拠がなければ並行実行は未確認と記録します。 [Autopilot-fullの並行実装](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

各実装担当は完成したコードで差分を見直し、`git fetch origin main` で最新の基点を取得します。`git rev-parse FETCH_HEAD` のSHAを確保し、自分のブランチをそのSHAにリベースします。成功時に、このSHAをリベース後の基点として記録し、差分が担当の範囲に収まっていることを確かめます。その後に完成時のSHAを報告し、そのSHAで自己検証します。原本はその前に `deslop` と `/no-comments` による見直しを置きます。この章で適用できる工程、代替や省略の理由は実行時に記録します。作業先と担当、初期の起点SHA、リベース後の基点と完成時のSHA、自己検証のコマンドと結果を引き継ぎます。

教材で最初のPRを開くときは、自己検証したコミットを担当ブランチへpushし、`gh pr create --repo "$repo" --base main --head "$branch" --title "$title" --body-file "$body_file"` でPRを作ります。`repo` と `branch` は許可された対象、`title` と `body_file` は用意した件名と本文ファイルです。pushには `git push origin "HEAD:refs/heads/$branch"` を使います。作成したPRの基点ブランチ名とheadを読み戻し、現在の `main` のSHAも後述のGitHub APIで取得します。リベース後の基点と自己検証のheadが両方一致してから独立検証へ渡します。すでに開いたPRをリベースして更新するときは、後述の手順を使います。 [gh pr create](https://cli.github.com/manual/gh_pr_create)

## 独立検証とCIの両方を、同じheadで確かめる

どちらのPRにも実装を書いていない検証者に、対象headと、そのPRのリベース後の基点のSHAを渡します。各SHAを新しい検証用worktreeにチェックアウトし、実行前に作業差分が空であることを記録します。基点の結果は変更前の観測として残し、追加機能の合否はheadで判定します。教材の初期コードでは `--count` が終了2になり、未知レベルも終了2ですが使い方案内は出ません。通常のWARN抽出は基点とheadの両方で合格を確かめます。

:::details 実コマンドの出力を保存する例

各PRの基点とheadのworktreeのルートから、同じ例をBashで実行します。`expected_sha` は対象の基点またはheadのSHAに置き換えます。出力を一時フォルダーに分けるので、同じ引数を基点と対応するPRで比較できます。

```bash
(
set -e
expected_sha='検証対象のSHA'
record=$(mktemp -d)
printf 'Verification records: %s\n' "$record"
git rev-parse HEAD > "$record/sha"
test "$(cat "$record/sha")" = "$expected_sha"
git status --porcelain --untracked-files=all > "$record/status-before"
test ! -s "$record/status-before"
node --version > "$record/node-version"
test "$(cat "$record/node-version")" = v24.11.0
run() {
  label=$1
  shift
  if "$@" > "$record/$label.stdout" 2> "$record/$label.stderr"; then
    code=0
  else
    code=$?
  fi
  printf '%s\n' "$code" > "$record/$label.exit"
}
run normal node cli.mjs --level WARN sample.txt
run count node cli.mjs --level WARN --count sample.txt
printf '%s\n' 'INFO queued report' > "$record/only-info.txt"
run count_zero node cli.mjs --level WARN --count "$record/only-info.txt"
run usage node cli.mjs --level UNKNOWN sample.txt
git rev-parse HEAD > "$record/sha-after"
test "$(cat "$record/sha-after")" = "$expected_sha"
git status --porcelain --untracked-files=all > "$record/status-after"
test ! -s "$record/status-after"
)
```

表示された一時フォルダーを `record` に指定します。基点と各headで、通常の抽出が次の照合を通ることを確かめます。

```bash
record='/出力された一時フォルダー'
printf '%s\n' 'WARN retry scheduled' 'WARN cache miss' > "$record/expected-normal"
cmp "$record/expected-normal" "$record/normal.stdout" &&
  test "$(cat "$record/normal.exit")" = 0
```

PR Aのheadでは、`printf '%s\n' 2` と `printf '%s\n' 0` で期待値を作り、同じ方法で `count.stdout` と `count_zero.stdout` を改行まで照合し、両方の終了コードが0であることを確認します。PR Bのheadでは、`usage.exit` が2で、`usage.stderr` を開いて `Usage:`、有効レベル3件、入力ファイルの引数とその指定例が揃うことを確かめます。対応する基点では、Aの件数オプションが終了2になり、Bの未知レベルが終了2で使い方案内を出さない状態を記録します。検証担当は、基点とheadのSHA、実コマンド、出力と判定を報告し、引き渡しメモに記録先を添えます。

:::

原本のAutopilot-fullは、完成時のheadで独立した複数の検証担当を起動し、ゲートの再確認、利用者の操作、差分監査、根拠の集約を求めます。教材では、実コマンドの独立検証と、別ベンダーによる読み取り専用の差分・テスト監査を扱います。監査も現行headのクリーンなworktreeを使い、終了後に残った差分とHEADを照合します。主担当は各PRの検証SHA・結果と、監査の担当ベンダー・対象SHA・所見・根拠を集約します。 [Swarm](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/swarm/SKILL.md) · [Shipping](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md)

別ベンダーの監査は、認証済みのCodex CLIに、照合済みの差分・コード・テスト・合格条件を渡しました。この例では監査にOpenAIのモデル提供元を明示します。実装担当A・Bと監査担当の各セッションで、使用モデルと提供元を起動記録と有効な接続設定から確認します。ゲートウェイを使う場合は、実際のモデルと提供元が分かる経路側の記録も照合します。それぞれの確認結果を引き渡しメモに添え、実装と監査の提供元が異なると確認できなければ保留します。下の例は、テキスト教材だけを置いた検証用リポジトリの、現行headを開いたクリーンなworktreeのルートで実行します。

監査前に、PRの基点ブランチ名が `main`、`headRefOid` が検証済みのSHAであることを確認します。リベース後の基点は、同じリポジトリの `refs/heads/main` をGitHub APIで直接取得したSHAと照合します。 [GitHubのGit参照取得API](https://docs.github.com/en/rest/git/refs#get-a-reference)

不一致なら監査と引き渡しを保留します。基点が動いた場合は、後述の手順で現在の基点にリベースします。headだけが動いた場合は、進めた担当と理由を確かめます。許可された更新と分かったら、その公開済みコミットを取得して独立検証と監査をやり直し、同じheadの自己検証とCIも照合します。由来を確認できない更新や、監査に必要なアクセスとセッションがない場合は保留を続け、理由を記録します。

:::details 監査の入力と出力を対応づける例

Bash 5系を使います。`bash --version` で確認します。この例はNUL区切りのファイル名を `mapfile -d` で読み取ります。

```bash
(
set -e
audit_base='リベース後の基点SHA'
audit_head='検証済みのhead SHA'
audit_pr='A または B'
repo='owner/repo'
pr='対象のPR番号'
case "$audit_pr" in
  A)
    expected_test='test/count.test.mjs'
    scope='cli.mjsの件数オプションの受理と抽出後の件数出力'
    criterion='--level WARN --count はサンプルで2、INFO queued reportのみの入力で0。ともに標準出力の末尾に改行、終了0。'
    ;;
  B)
    expected_test='test/usage.test.mjs'
    scope='cli.mjsの未知レベル時の使い方案内'
    criterion='--level UNKNOWN sample.txt は終了2。標準エラーにUsage:、有効レベルINFO・WARN・ERROR、入力ファイル引数とその指定例。'
    ;;
  *) printf '%s\n' 'audit_pr にAまたはBを指定してください。' >&2; exit 2 ;;
esac
record=$(mktemp -d)
printf 'Audit records: %s\n' "$record"
expected_pair=$(printf '%s\t%s' main "$audit_head")
pr_snapshot() {
  gh pr view "$pr" --repo "$repo" --json baseRefName,headRefOid \
    --jq '[.baseRefName, .headRefOid] | @tsv'
}
main_sha() {
  gh api "repos/$repo/git/ref/heads/main" --jq '.object.sha'
}
pr_snapshot > "$record/pr-before"
main_sha > "$record/main-before"
test "$(cat "$record/pr-before")" = "$expected_pair"
test "$(cat "$record/main-before")" = "$audit_base"
git rev-parse HEAD > "$record/head-before"
test "$(cat "$record/head-before")" = "$audit_head"
test "$(git merge-base "$audit_base" "$audit_head")" = "$audit_base"
git status --porcelain --untracked-files=all > "$record/status-before"
test ! -s "$record/status-before"
git ls-tree -rz --name-only "$audit_head" > "$record/paths"
mapfile -d '' -t audit_files < "$record/paths"
git cat-file -e "$audit_head:$expected_test"
{
  printf 'PR: %s\nBase: %s\nHead: %s\n' "$audit_pr" "$audit_base" "$audit_head"
  printf '%s\n' '記載のPRだけを監査します。テストが共通条件と対象PRの追加条件を実際に確かめるか、差分に担当外の変更、利用者が遭遇する不具合、出荷する文書の誤りがあるかを確認し、対象SHA・判定（合格／要対応）・該当箇所・根拠を返してください。'
  printf '%s\n' '共通条件: --level WARN sample.txt は、WARN retry scheduled と WARN cache miss の2行を標準出力に出して終了0。'
  printf '追加条件: %s\n' "$criterion"
  printf '変更範囲: %s と %s。sample.txt、format.mjs、CIワークフローは固定。\n' "$scope" "$expected_test"
  git diff "$audit_base" "$audit_head" || exit 1
  for file in "${audit_files[@]}"; do
    printf '\n--- %s ---\n' "$file"
    git show "$audit_head:$file" || exit 1
  done
} > "$record/audit-input.txt"
if codex exec -c 'model_provider="openai"' --ephemeral --sandbox read-only \
    --output-last-message "$record/audit-result.md" - \
    < "$record/audit-input.txt" > "$record/audit-run.log" 2> "$record/audit-stderr.log"; then
  code=0
else
  code=$?
fi
printf '%s\n' "$code" > "$record/audit.exit"
git rev-parse HEAD > "$record/head-after"
git status --porcelain --untracked-files=all > "$record/status-after"
pr_snapshot > "$record/pr-after"
main_sha > "$record/main-after"
test "$(cat "$record/pr-after")" = "$expected_pair"
test "$(cat "$record/main-after")" = "$audit_base"
test "$(cat "$record/head-after")" = "$audit_head"
test ! -s "$record/status-after"
test "$code" -eq 0
test -s "$record/audit-result.md"
)
```

監査入力には、ワークフローと `test/` 直下のテストを含む、対象headの追跡ファイルをすべて添えます。監査前後のPRと `main` を読み戻し、基点かheadが変わった場合は証拠の採用を保留します。両方が一致し、監査セッションの終了コード0と出力ファイルを確認できたら所見と根拠を読みます。PRと `main` の前後の記録、監査の入出力、実際のモデルと提供元、終了コードの記録先を引き渡しメモに添えます。

:::

GitHub Actionsのワークフローは、PRの作成やheadの更新で起動します。`pull_request` で通常参照されるマージ用コミットと区別するため、この教材のジョブは `github.event.pull_request.head.sha` をチェックアウトし、実際に検査したSHAをログに出します。両PRで `test/*.test.mjs` に担当の検査を置きます。対象PRに所定のチェックが現れなければ、引き渡しを保留してワークフローの配置とイベントを調べます。 [GitHub Actionsのpull_requestイベント](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)

:::details CIと引き渡しを照合する例

以下を `.github/workflows/cli-evidence.yml` に置く例です。使用するアクションは固定コミットで指定しています。 [checkout v6.1.0](https://github.com/actions/checkout/releases/tag/v6.1.0) · [setup-node v7.1.0](https://github.com/actions/setup-node/releases/tag/v7.1.0)

```yaml
name: CLI evidence
on: pull_request
permissions:
  contents: read
jobs:
  cli:
    runs-on: ubuntu-latest
    env:
      EXPECTED_SHA: ${{ github.event.pull_request.head.sha }}
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1
        with:
          node-version: '24.11.0'
      - name: Verify PR head
        shell: bash
        run: |
          actual=$(git rev-parse HEAD)
          printf 'CHECKED_OUT_SHA=%s\n' "$actual"
          test "$actual" = "$EXPECTED_SHA"
          node --test test/*.test.mjs
```

引き渡し直前に、権限のあるリポジトリの `owner/repo`、対象PR番号、当該PRのチェック詳細から得た「CLI evidence」実行のIDを指定し、Bashで読み戻します。

```bash
repo='owner/repo'
pr='対象のPR番号'
gh pr view "$pr" --repo "$repo" \
  --json number,state,isDraft,mergedAt,autoMergeRequest,headRefOid,baseRefName,baseRefOid,statusCheckRollup
gh api "repos/$repo/git/ref/heads/main" --jq '.object.sha'
gh pr checks "$pr" --repo "$repo" --json name,state,link,workflow
```

後者の一覧の `workflow: CLI evidence`、`name: cli` の行を読み、`state: SUCCESS` と `link` を記録します。その詳細リンクから実行IDと、当該実行の `cli` のジョブIDを確認し、次の例に入れます。

```bash
run_id='対象PRのチェック詳細から得た実行ID'
job_id='その実行に属するcliジョブのID'
gh run view "$run_id" --repo "$repo" \
  --json event,workflowName,headSha,status,conclusion,url,jobs
gh api "repos/$repo/actions/runs/$run_id" \
  --jq '{id, event, repository: .repository.full_name, pr_numbers: [(.pull_requests // [])[] | .number]}'
gh run view --repo "$repo" --job "$job_id" --log |
  grep -E 'CHECKED_OUT_SHA=[0-9a-f]{40}([[:space:]]|$)'
```

チェック詳細の `/actions/runs/` の直後が実行IDです。詳細がジョブのURLなら `/job/<ID>` が続きます。対象PRのチェック詳細URLを起点に、同じリポジトリの実行URL・IDと、その実行の `jobs` にある `cli` ジョブのID・URLを照合します。ワークフローは `CLI evidence`、イベントは `pull_request` で、実行とジョブが完了・成功していることを確認します。ログの `CHECKED_OUT_SHA` が対象PRのheadと一致することも確かめ、メタデータの `headSha` と別々に記録します。APIの `pr_numbers` に番号がある場合は、対象PRも含まれることを追加で照合します。空ならその旨を記録し、チェック詳細からたどった実行・ジョブと、ここまでの照合結果で判断します。対応関係やSHAを確かめられない場合は引き渡しを保留します。 [ワークフロー実行のAPI](https://docs.github.com/en/rest/actions/workflow-runs#get-a-workflow-run) · [PRのチェック一覧](https://cli.github.com/manual/gh_pr_checks)

引き渡し直前にPRと `refs/heads/main` を再度読み戻します。このCIで検査するのはhead単体です。現在の `main` はリベース後に検証と監査で使った基点、`headRefOid` は独立検証・CIログの `CHECKED_OUT_SHA`・監査のSHAと、それぞれ一致することを確かめます。実装担当の自己検証にも同じ現行headの成功記録が必要です。独立検証とCIは合格、監査は判定と根拠が揃い、引き渡しを妨げる指摘が解消済みであることを条件にします。PRは `baseRefName: main`、`state: OPEN`、`isDraft: false`、`mergedAt: null` で引き渡します。欠ける条件があれば保留し、引き渡し後のpushには依頼者の許可を求めます。

`autoMergeRequest` が `null` であることも確認します。マージキューを使うリポジトリなら、対象PRがキューに登録されていないことをPR画面で確認します。作業中に自動マージやキューへの登録は行いません。 [GitHubの自動マージ](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request) · [GitHubのマージキュー](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)

監査で合格条件を満たさない箇所、利用者が遭遇する不具合、出荷する文書の誤りが見つかったら、直して再検証するまで引き渡しを保留します。それ以外の指摘は、後続に回す理由と引き継ぎ先を記録して判断します。

引き渡し前に基点が変わったら、引き渡しを保留します。実装担当は自分のブランチを現在の `main` にリベースし、新しいheadをコミットした状態で自己検証します。既存のPRへ反映するときは、自分がそのブランチに最後にpushしたSHAを `previous_head`、自分のPRブランチ名を `branch` として、次のように指定します。

```bash
git push --force-with-lease="refs/heads/$branch:$previous_head" \
  origin "HEAD:refs/heads/$branch"
```

指定したSHAとリモートの先端が異なりpushを拒否された場合は、保留して理由を確認します。反映できたら、既存のPRと `refs/heads/main` を読み戻して、現在の `main` のSHAとPRの `headRefOid` が今回の基点とheadに一致することを確かめます。その版の独立検証・監査と、更新で起動したCIの証拠を取り直します。基点が再び動いた場合も保留に戻します。 [Autopilot-fullの担当とリベース](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md) · [Gitのforce-with-lease](https://git-scm.com/docs/git-push)

:::

**判断例。** PRのheadが検証後の追加コミットで変わった場合は、以前の成功を保留にします。本章では新しいheadで実装担当の自己検証、実コマンドの独立検証、別ベンダー監査を行い、CIを読み戻します。PRの現行headとこれらの証拠のSHAを揃え、自己検証・独立検証・CIが合格し、監査で引き渡しを妨げる指摘が解消され、所定の未マージ状態であることを確かめて渡します。Autopilot-fullには同一パッチの判定を再利用できる条件もあります。 [Autopilot-fullの判定の扱い](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

## 実測で見えた、CI成功のあとに直すこと

`/pstack:poteto-mode` の本文展開と、A・Bの2件の `Agent` 呼び出しが同じ親メッセージにあることをログで確かめました。両方の開始通知が、どちらか一方の完了通知より先に出ました。実装前に両担当が読んだHEADは、GitHubの `main` と同じ `7b32b6a` でした。実演中に `main` は動かず、リベースは発生しませんでした。

最初の試行では、担当が一つのBash呼び出しにシェル変数の代入と複数のコマンドを入れ、権限の確認を通過できませんでした。再試行では、担当worktreeの絶対パスをコマンドに直接書き、一度に一つだけ実行するよう指示しました。両担当がローカルでコミットを作り、テストが通りました。両変更の `no-comments` は省略し、`deslop` に沿って担当の変更を見直しました。

最初のheadはAが `1eb2868`、Bが `1f4f0f6`。CIは両方成功しました。OpenAIのCodex CLIで差分を監査すると、両方のテストが既存WARN出力の行数だけを確かめていました。行の順番や内容が変わっても2行なら通ります。テストの判定を、標準出力の全文と末尾改行の一致に変更して、同じPRのheadを更新しました。

| 最終確認 | PR A `count` | PR B `usage` |
| --- | --- | --- |
| 現行head | `9df7adfdbec97234ac03bab1fce53d18677ed22b` | `72a2425616cbf731e2c46bce2c0d5f1d8f3dab71` |
| 実装担当のテスト | 3件中3件通過 | 2件中2件通過 |
| 独立検証 | サンプルは `2\n`、INFOだけなら `0\n`、ともに終了0 | 未知のレベルで終了2。標準エラーに使い方、有効レベル、入力ファイルの指定例 |
| 共通の独立検証 | 通常のWARN出力が2行と末尾改行まで一致し、終了0 | 同じ |
| GitHub Actions `CLI evidence` | `pull_request` の `cli`。ログの `CHECKED_OUT_SHA` が現行headと一致し3件通過 | 同じ照合で2件通過 |
| 読み取り専用の再監査 | Codex CLIが、件数仕様と出力全文の回帰テストを確認 | Codex CLIが、使用法の仕様と出力全文の回帰テストを確認 |
| 引き渡し | main向け、オープン、非ドラフト、未マージ | 同じ |

一時フォルダーに取った記録は、引き渡し前に受け手が開ける保存先にまとめます。引き渡しメモには、PRごとに基点・headと、独立検証・CI・監査の証拠を対応づけた参照先を添えます。検証担当だけがアクセスできる一時パスを、受け手に渡す参照先に使わないようにします。

作業後に同じセッションを開き、Claude Codeで `/pstack:reflect` を実行しました。担当用の指示に権限で通るコマンド形式を残すことと、維持する出力の回帰テストには全文と終了ステータスの期待値を書くことが提案されました。今回の再実行とテスト修正から、次の案件でも役立つ条件を抽出した例です。Reflectは既存スキルへの変更案を出した時点で止め、適用は承認後に行います。 [Reflectの公式手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reflect/SKILL.md)

三つの題材に共通するのは、依頼を書いた人が成果と合格条件を決め、引き取るときに証拠の範囲を確かめることです。pstackを一言で説明するなら、**AIに開発を任せる手順・分担・確かめ方を、同じ形で使い回せる仕組み**です。手元の仕事に適用するときは、[全体地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)から、次に必要な手順を探せます。
