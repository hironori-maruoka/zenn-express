---
title: "【作成中】CLIの独立した変更を、検証済みPRとして受け取る"
---

**機能地図**　「PR・出荷」「分担・検証・長時間作業」「委任」「運用や作業手順を改善」

[前章](./exhibition-arena)では、同じ課題を複数の担当に渡して選択肢を作りました。本章では、ログ整形CLIの独立した変更を二人に割り当てます。各PRの実装、独立検証、CIを結び付け、どのコミットまで引き取れるかを判断します。

:::message
**実演結果（TBD）**　以下は教材と実行手順です。GitHub上のPR、検証担当の観測、CIと別ベンダー監査の結果は、実施後に掲載します。
:::

## 変更の境界と合格条件を決める

教材はNode.jsで動く、小さなログ整形CLIです。初期版の `--level WARN` は対象の2行を表示し、未知のレベル指定はエラーとして終了2になります。この二つの挙動を基準に、同じ `main` のコミットから変更を切り分けます。

| 担当と作業範囲 | 利用者の操作 | 合格条件 |
| --- | --- | --- |
| PR A。引数の `--count` と抽出後の件数出力 | `node cli.mjs --level WARN --count sample.txt`。INFOの1行だけの入力でも同じ操作 | 標準出力がサンプルでは `2`、INFOだけなら `0`。どちらも末尾に改行、終了0 |
| PR B。未知のレベルを指定したときの使い方案内 | `node cli.mjs --level UNKNOWN sample.txt` | 終了2。標準エラーに `Usage:`、有効レベルの `INFO`、`WARN`、`ERROR`、入力ファイル引数とその指定例 |
| 両PRの既存挙動 | `node cli.mjs --level WARN sample.txt` | `WARN retry scheduled` と `WARN cache miss` の2行、終了0 |

ローカルとCIはNode.js 24.11.0に揃え、`node --version` を記録します。Bash、Git、認証済みのGitHub CLIと、対象リポジトリでブランチのpush・PR作成・CIを扱う権限を用意します。まず検証用の非公開リポジトリの `main` に教材と後掲のワークフローをコミットし、そのSHAを共通の起点としてから二つのブランチを作ります。`gh repo view --json nameWithOwner,visibility,defaultBranchRef` で接続先、非公開設定、既定ブランチを確認します。両担当が同じファイルの別の箇所を編集するため、担当外の変更は差分で確認します。ここで引き取る証拠の範囲は各PR単体です。後日片方を取り込んだら、残るPRを更新したheadで両機能と既存挙動を再検証します。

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

教材では、担当分け、完成時の自己検証、独立した実コマンドの検証、差分監査、CI、未マージでの引き渡しを扱います。対象が小さいため、原本のfull swarmと定期監視は省く計画です。実演後は実際に使った工程と証拠を記録します。 [Autopilot-stack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) · [Autopilot-full](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

[付録A](./quick-setup)に従い、pstack v0.15.49を読み込んだClaude Code CLIで、以下を `/pstack:poteto-mode` に渡します。先に対象リポジトリを確認し、PR作成とCIの実行が許可された範囲を依頼に含めます。

教材のリポジトリのルートで、`pstack_dir` に公式のClaude Code用パッケージの絶対パスを入れ、`claude --plugin-dir "$pstack_dir" --add-dir "$pstack_dir"` で起動します。下の依頼の先頭に `/pstack:poteto-mode` を付け、対象の `owner/repo` と起点のSHAを添えます。実演で使用した権限設定とツールは実施後に記録します。

> Autopilot-stackを参照した教材用の短縮手順で、ログ整形CLIの独立した2変更を進めます。対象はこの検証用リポジトリです。Aの `--level WARN --count` は、標準出力にサンプルなら2、INFOの1行だけなら0を改行付きで出し、終了0にしてください。Bは未知のレベル指定で終了2とし、標準エラーに `Usage:`、有効レベルINFO・WARN・ERROR、入力ファイル引数とその指定例を出してください。通常のWARN抽出は両方で同じ2行を出します。指定の `main` のSHAから、担当とworktreeを分けて、GitHub CLIでmain向けのPRを一つずつ作ります。各担当は、自分の合格条件と通常抽出を確認するテストを `test/` 直下の `*.test.mjs` に置きます。Node.js 24.11.0の `node:test` と `node:assert/strict` を使い、テストや補助コードはそのファイル内に収め、追加依存なしで `node --test test/*.test.mjs` を完成headで実行します。どちらのPRにも実装を書いていない別担当の実動作確認と差分監査の証拠を集約します。full swarmと定期監視は省略します。検証したSHA、PRの現在のhead、CIの結果を照合し、PRを未マージの状態で引き渡してください。引き渡し後にpushを再開するには、依頼者の許可を得てください。

原本のCursor cloud agentの `environment: "cloud"` は、Claude Codeでは分離したworktreeに対応します。クラウド側のマシンや管理画面自体が必要な工程は、アダプターに沿って `Skipped in Claude Code: <step>. <reason>.` で記録します。原本ではOriginが対象を解決できれば一貫して `origin pr` を使い、その条件を満たさなければ `gh` に切り替えます。本章では手順例をGitHub CLIに揃えるため、教材上の変更として `gh` に固定します。PR作成には `gh pr create` を使います。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md) · [Opening a PR](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md)

各実装担当は完成したコードで差分を見直し、`git fetch origin main` で最新の基点を取得します。`git rev-parse FETCH_HEAD` のSHAを確保し、自分のブランチをそのSHAにリベースします。成功時に、このSHAをリベース後の基点として記録し、差分が担当の範囲に収まっていることを確かめます。その後に完成時のSHAを報告し、そのSHAで自己検証します。原本はその前に `deslop` と `/no-comments` による見直しを置きます。この章で適用できる工程、代替や省略の理由は実行時に記録します。作業先と担当、初期の起点SHA、リベース後の基点と完成時のSHA、自己検証のコマンドと結果を引き継ぎます。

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

各版で `normal`、PR Aとその基点で `count` と `count_zero`、PR Bとその基点で `usage` の記録（標準出力・標準エラー・終了コード）を照合します。検証担当は、PRのリベース後の基点と検証SHA、実際のコマンドと結果を報告し、引き渡しメモに記録先を添えます。

:::

原本のAutopilot-fullは、完成時のheadで独立した複数の検証担当を起動し、ゲートの再確認、利用者の操作、差分監査、根拠の集約を求めます。教材では、実コマンドの独立検証と、別ベンダーによる読み取り専用の差分・テスト監査を扱います。監査も現行headのクリーンなworktreeを使い、終了後に残った差分とHEADを照合します。主担当は各PRの検証SHA・結果と、監査の担当ベンダー・対象SHA・所見・根拠を集約します。 [Swarm](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/swarm/SKILL.md) · [Shipping](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md)

別ベンダーの監査は、認証済みのCodex CLIに、照合済みの差分・コード・テスト・合格条件を渡す計画です。下の例は、テキスト教材だけを置いた検証用リポジトリの、現行headを開いたクリーンなworktreeのルートで実行します。監査前に対象PRを読み戻し、実装担当が記録したリベース後の基点と検証済みheadが、`baseRefOid` と `headRefOid` にそれぞれ一致することを条件にします。不一致なら監査と引き渡しを保留し、現在の基点にリベースして証拠を取り直します。監査に必要なアクセスやセッションを用意できない場合も、理由を記録して引き渡しを保留します。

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
  A) criterion='--level WARN --count はサンプルで2、INFO queued reportのみの入力で0。ともに標準出力の末尾に改行、終了0。' ;;
  B) criterion='--level UNKNOWN sample.txt は終了2。標準エラーにUsage:、有効レベルINFO・WARN・ERROR、入力ファイル引数とその指定例。' ;;
  *) printf '%s\n' 'audit_pr にAまたはBを指定してください。' >&2; exit 2 ;;
esac
record=$(mktemp -d)
printf 'Audit records: %s\n' "$record"
expected_pair=$(printf '%s\t%s' "$audit_base" "$audit_head")
pr_snapshot() {
  gh pr view "$pr" --repo "$repo" --json baseRefOid,headRefOid \
    --jq '[.baseRefOid, .headRefOid] | @tsv'
}
pr_snapshot > "$record/pr-before"
test "$(cat "$record/pr-before")" = "$expected_pair"
git rev-parse HEAD > "$record/head-before"
test "$(cat "$record/head-before")" = "$audit_head"
test "$(git merge-base "$audit_base" "$audit_head")" = "$audit_base"
git status --porcelain --untracked-files=all > "$record/status-before"
test ! -s "$record/status-before"
git ls-tree -rz --name-only "$audit_head" > "$record/paths"
mapfile -d '' -t audit_files < "$record/paths"
has_test=false
for file in "${audit_files[@]}"; do
  case "$file" in
    test/*/*) ;;
    test/*.test.mjs) has_test=true ;;
  esac
done
test "$has_test" = true
{
  printf 'PR: %s\nBase: %s\nHead: %s\n' "$audit_pr" "$audit_base" "$audit_head"
  printf '%s\n' '記載のPRだけを監査します。テストが共通条件と対象PRの追加条件を実際に確かめるか、差分に担当外の変更、利用者が遭遇する不具合、出荷する文書の誤りがあるかを確認し、対象SHA・判定（合格／要対応）・該当箇所・根拠を返してください。'
  printf '%s\n' '共通条件: --level WARN sample.txt は、WARN retry scheduled と WARN cache miss の2行を標準出力に出して終了0。'
  printf '追加条件: %s\n' "$criterion"
  git diff "$audit_base" "$audit_head" || exit 1
  for file in "${audit_files[@]}"; do
    printf '\n--- %s ---\n' "$file"
    git show "$audit_head:$file" || exit 1
  done
} > "$record/audit-input.txt"
if codex exec --ephemeral --sandbox read-only \
    --output-last-message "$record/audit-result.md" - \
    < "$record/audit-input.txt" > "$record/audit-run.log"; then
  code=0
else
  code=$?
fi
printf '%s\n' "$code" > "$record/audit.exit"
git rev-parse HEAD > "$record/head-after"
git status --porcelain --untracked-files=all > "$record/status-after"
pr_snapshot > "$record/pr-after"
test "$(cat "$record/pr-after")" = "$expected_pair"
test "$(cat "$record/head-after")" = "$audit_head"
test ! -s "$record/status-after"
test "$code" -eq 0
test -s "$record/audit-result.md"
)
```

監査入力には、ワークフローと `test/` 直下のテストを含む、対象headの追跡ファイルをすべて添えます。監査前後のPRを読み戻し、基点とheadが動いた場合は現行版の監査証拠としての採用を保留します。両方が一致し、監査セッションの終了コード0と出力ファイルを確認できたら所見と根拠を読み、基点・headのSHA、PR前後、監査入出力と終了コードの記録先を引き渡しメモに添えます。最後に引き渡し時点のPRも読み戻します。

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
  --json number,state,isDraft,mergedAt,headRefOid,baseRefName,baseRefOid,statusCheckRollup
gh pr checks "$pr" --repo "$repo" --json name,state,link,workflow
```

後者の一覧の `workflow: CLI evidence`、`name: cli` の行を読み、`state: SUCCESS` と `link` を記録します。その詳細リンクから実行IDと、当該実行の `cli` のジョブIDを確認し、次の例に入れます。

```bash
run_id='対象PRのチェック詳細から得た実行ID'
job_id='その実行に属するcliジョブのID'
gh run view "$run_id" --repo "$repo" \
  --json event,workflowName,headSha,status,conclusion,url,jobs
gh api "repos/$repo/actions/runs/$run_id" \
  --jq '{id, event, repository: .repository.full_name, pr_numbers: [.pull_requests[].number]}'
gh run view --repo "$repo" --job "$job_id" --log |
  grep -E 'CHECKED_OUT_SHA=[0-9a-f]{40}([[:space:]]|$)'
```

チェック詳細の `/actions/runs/` の直後が実行IDです。詳細がジョブのURLなら `/job/<ID>` が続きます。PRのチェック詳細URLと、読み戻した実行URL・ID、`jobs` にある同じ `cli` ジョブのID・URLを照合します。APIが返した `repository` と `pr_numbers` も対象リポジトリとPR番号に照合し、対応が取れなければ保留します。ワークフローは `CLI evidence`、イベントは `pull_request`、実行とジョブが完了・成功していることを確認します。メタデータの `headSha` と、当該 `cli` ジョブのログで実際に検査した `CHECKED_OUT_SHA` は別々に記録し、SHA照合には後者を使います。

引き渡し直前にPRを読み戻します。このCIで検査するのはhead単体です。`baseRefOid` はリベース後に検証と監査で使った基点、`headRefOid` は独立検証・CIログの `CHECKED_OUT_SHA`・監査のSHAと、それぞれ一致することを確かめます。実装担当の自己検証にも同じ現行headの成功記録が必要です。独立検証とCIは合格、監査は判定と根拠が揃い、引き渡しを妨げる指摘が解消または判断済みであることを条件にします。PRは `baseRefName: main`、`state: OPEN`、`isDraft: false`、`mergedAt: null` で引き渡します。欠ける条件があれば保留し、引き渡し後のpushには依頼者の許可を求めます。

監査で合格条件を満たさない箇所、利用者が遭遇する不具合、出荷する文書の誤りが見つかったら、直して再検証するまで引き渡しを保留します。それ以外の指摘は、後続に回す理由と引き継ぎ先を記録して判断します。

読み戻した基点が変わっていたら、その時点で引き渡しを保留します。現在の `main` にリベースしてheadを固定し、その版で自己検証、独立検証、監査、CIを取り直します。引き渡し直前に基点が再び動いた場合も、同じ判定に戻ります。

:::

**判断例。** PRのheadが検証後の追加コミットで変わった場合は、以前の成功を保留にします。本章では新しいheadで実装担当の自己検証、実コマンドの独立検証、別ベンダー監査を行い、CIを読み戻します。PRの現行headとこれらの証拠のSHAを揃え、自己検証・独立検証・CIが合格し、監査の指摘が解消または判断済みで、所定の未マージ状態であることを確かめて渡します。Autopilot-fullには同一パッチの判定を再利用できる条件もあります。 [Autopilot-fullの判定の扱い](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

| 実行後に添える証拠 | PR A | PR B |
| --- | --- | --- |
| 起点SHA、リベース後の基点、実装担当・worktree、PRと現在のhead | TBD | TBD |
| 実装担当の自己検証のSHA・コマンド・結果・記録先 | TBD | TBD |
| 独立検証者、検証SHA、実コマンドと結果 | TBD | TBD |
| PRのチェック詳細、ワークフロー、イベント、実行URL・IDと、検査したSHA・判定 | TBD | TBD |
| 別ベンダー監査の担当・対象SHA・所見と根拠・指摘の解消や判断・記録先 | TBD | TBD |
| 未マージの状態と、引き渡しの判断 | TBD | TBD |

引き渡し後は、実行記録から手順の改善候補を一つ選び、どの場面で適用するかを残します。例えば、検証後の追加pushで古いSHAの証拠が混ざった場合は、引き渡しチェックリストに「最後にPRを読み戻す」を加え、次回は現行headとの照合結果を記録します。この改善に結び付いた実演上の観測はTBDです。

三つの題材に共通するのは、依頼を書いた人が成果と合格条件を決め、引き取るときに証拠の範囲を確かめることです。pstackを一言で説明するなら、**AIに開発を任せる手順・分担・確かめ方を、同じ形で使い回せる仕組み**です。手元の仕事に適用するときは、[全体地図](./pstack-map)から、次に必要な手順を探せます。
