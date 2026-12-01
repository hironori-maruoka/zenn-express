---
title: "展示会案内を並行で試作し、採用案を選ぶ"
---

**機能地図**　「開発・改善」「設計・並列試作・レビュー」「進め方」

pstackは、AIに開発を任せる手順・分担・確かめ方を、同じ形で使い回せる仕組みです。[第8章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-fix)では、すでに動いているアプリの一箇所を直しました。初めて作る画面では、どの導線が使いやすいかも決める必要があります。pstackの **Arena** は、同じ仕事を複数の担当に一度に渡し、比較基準に沿って採用案を選び、必要な部分を取り込んで確かめるスキルです。本章では、来場者向けの展示会案内をこの手順で設計します。 [pstackの全体地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map) · [公式Arena](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md)

:::message
**実演結果**　Claude CodeのArenaで作った2案をChromeで操作しました。どちらも開演・経路の各回答に1クリックで到達し、会場データを変更した3ケースも通過しました。候補2を採用し、同じコミットの別コピーで再検証しました。
:::

## 実装の前に、答えと採点を決める

正面入口にいる来場者が、ホールBの「次の開演」と「段差のない行き方」を調べます。データの基準時刻は日本時間13:10です。ホールBの12:40の催しは過ぎており、次は13:30の「センサーで動く模型」です。経路は **正面入口 → エレベーターE1（1階） → エレベーターE1（2階） → ホールB**。階段S1を通る辺には `stepFree: false` が付いています。

各候補を採点するときは、「開演」と「経路」の操作をそれぞれ新しいブラウザーコンテキストで始めます。幅1280×高さ800 CSSピクセルの初期画面で読み込みが終わってから、答えが表示されるまでのアプリ内のクリックを、押し間違いも含めて一回ずつ数えます。スクロールは回数に含めず、必要だったことを記録します。ブラウザーのページ内検索やURLの直接入力は使いません。答えが初めから画面に出ていれば0クリックです。 [Playwrightのブラウザーコンテキスト](https://playwright.dev/docs/browser-contexts)

| 採点項目 | 1点の条件 | 残す記録 |
| --- | --- | --- |
| 開演の正確さ | ホールBの13:30と催し名が両方一致 | 実際の表示 |
| 経路の正確さ | 正面入口からホールBまでがデータの辺を `from` から `to` へ順につないだ経路で、全区間が段差なし | 画面に出た順路とデータの辺 |
| 開演までの操作 | 初期画面から2クリック以内 | 押したラベルと回数 |
| 経路までの操作 | 初期画面から2クリック以内 | 押したラベルと回数 |

元入力での採点は4点で合格です。この実演では主担当が採点します。制作担当への共通依頼には、2クリック以内という利用者要件と、制作物の条件を含めます。採点表、合格点、同点時の選び方は主担当の手元に置きます。

各候補で、4項目の得点に加え、検証用コピーの `venue.json` だけを変えたときの表示を確認します。以下の変更は元の入力から一つずつ加えます。ビルド前に `git status --short` で変更が `venue.json` のみであることを確かめ、`git diff -- venue.json` を記録します。各コピーのフォルダーから必要な再ビルドと再起動を行い、起動場所、参照した会場データのパス、表示と判定を残します。

- 13:30の催しを13:35の「模型の実演」に変えると、ホールBの次の開演と催し名が追従する。
- エレベーターE1の1階から2階への辺を `stepFree: false` に変えると、段差のない経路が見つからないと示す。
- `clock` を同日14:11に進めると、ホールBには次の催しがないと示す。

採用版の引き取りには、元入力での4点と、3つの入力変更のすべてに合格した証拠が必要です。結果を確かめられない項目があれば保留します。候補のうち、この条件を満たすものが複数なら、合格条件を保ちながら将来の変更を加えやすい案を選びます。判断が並ぶ場合は、データの読み込み、時刻と経路の判定、画面表示の境界が明瞭で、部品間の受け渡しが少ない案を優先し、根拠となるファイルを記録します。ほかの案に不足を補う部分や採る価値のある改善があれば、取り込みを検討します。両候補に不足を解決する実装がなければ、課題を再設定して再試作します。

:::details 共通の入力 venue.json

```json
{
  "name": "みなと技術展示会",
  "clock": "2026-11-30T13:10:00+09:00",
  "timeZone": "Asia/Tokyo",
  "entranceId": "entrance",
  "places": [
    { "id": "entrance", "label": "正面入口", "floor": 1 },
    { "id": "lift-1", "label": "エレベーターE1（1階）", "floor": 1 },
    { "id": "lift-2", "label": "エレベーターE1（2階）", "floor": 2 },
    { "id": "hall-a", "label": "ホールA", "floor": 1 },
    { "id": "hall-b", "label": "ホールB", "floor": 2 }
  ],
  "paths": [
    { "from": "entrance", "to": "hall-a", "kind": "通路", "stepFree": true },
    { "from": "entrance", "to": "hall-b", "kind": "階段S1", "stepFree": false },
    { "from": "entrance", "to": "lift-1", "kind": "通路", "stepFree": true },
    { "from": "lift-1", "to": "lift-2", "kind": "エレベーターE1", "stepFree": true },
    { "from": "lift-2", "to": "hall-b", "kind": "通路", "stepFree": true }
  ],
  "sessions": [
    { "placeId": "hall-b", "startsAt": "2026-11-30T12:40:00+09:00", "title": "展示機器のデモ" },
    { "placeId": "hall-a", "startsAt": "2026-11-30T13:20:00+09:00", "title": "計測機器の紹介" },
    { "placeId": "hall-b", "startsAt": "2026-11-30T13:30:00+09:00", "title": "センサーで動く模型" },
    { "placeId": "hall-b", "startsAt": "2026-11-30T14:10:00+09:00", "title": "模型の組み立て体験" }
  ]
}
```

:::

## 同じ依頼を二つの担当に渡す

[付録A](https://zenn.dev/h_m/books/pstack-blueprint/viewer/quick-setup)のClaude Code CLIで、専用の空フォルダーに教材を用意します。`git init` し、Gitの作者名とメールアドレスを設定します。ルートに `venue.json` を保存して `git add -- venue.json` と `git commit -m 'Add venue data'` を実行します。`git ls-tree --name-only HEAD` が `venue.json` の1件、`git status --short` が空になれば準備完了です。このコミットから分けた各worktreeの `./venue.json` を共通入力として、次の共通依頼を `/pstack:arena` に渡します。実装担当は、それぞれ一つの候補を作ります。

> 展示会の来場者向け案内を、指定の `venue.json` を使って試作してください。日本語の初期画面から、固定時刻を基準にしたホールBの次の開演時刻と催し名、正面入口からホールBまでの段差のない経路を、それぞれ2クリック以内で見つけられるようにしてください。経路は正面入口からホールBまでの経由地を順に表示してください。各区間は、`paths` の `stepFree: true` の辺を `from` から `to` へ進む一方向の移動です。会場データを読み込んでローカルで起動・操作できるアプリを実装し、ソース一式、必要な環境・起動と停止のコマンド・アクセス先、検討した代替案と採らなかった理由を残してください。会場に関する表示と判定はデータから求め、データを差し替えたときは再計算してください。該当する催しや段差のない経路がなければ、その旨を表示してください。元データはそのまま使います。作業はローカルで完結させてください。

公式手順では、主担当が作業表を作り、課題設定、候補の並行作成、読み取り専用担当による採点、元案の選択、部分の取り込み、検証を並べます。`TodoWrite` がない環境では、返信中の一覧を工程ごとに更新します。課題と採点基準を決めてから、二つの担当を同じメッセージ内で起動します。各担当には共通依頼の全文をそのまま渡し、個別の識別名、作業先、共通データの場所を添えます。Claude CodeではGit worktreeで分離し、`candidate-1`、`candidate-2` の識別名を採点表、画像、統合メモでも揃えます。 [公式Arena](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

:::details CLIで依頼を渡す例

**実演で使った構成。** 図書返却の章と同じClaude Code 2.1.332、Claude Pro、Sonnet 5.5を使いました。初期化ログに登録された `pstack:arena` と、同じセッションでスキル本文が展開された記録を照合しました。下の例は、版・権限・作業先を確認して非対話モードで起動する手順です。呼び出しごとの `effort` 指定には2.1.292以降が必要です。 [担当ごとのeffort](https://code.claude.com/docs/en/sub-agents#choose-an-effort-level)

起動は `venue.json` をコミットした教材リポジトリのルートで行います。Bashで実行し、Git、Node.js、`diff`、`sed`、`cat`、`mkdir`、Claude Code CLIを使います。例の `/path/to/plugins` は、付録Aの固定コミットに切り替えた公式クローンの絶対パスに置き換えます。専用クローンを切り替える場合は、クローン先で `git checkout --detach 4d5593ed7f5d978ab643800443aad3d8c131d289` を実行します。固定コミットのHEADとマニフェストの版を確認し、Claude Code用パッケージとCursor Team Kitの配下に未コミット変更・未追跡ファイルがないことを確かめます。Arenaとアダプターは固定コミットに収録されたファイルとも照合します。Claude Code用のArenaには、冒頭でリンクした共通原本にアダプターを読む指示が加わっています。

コミット前の `deslop` は別配布です。この例では、同じ固定クローンのCursor Team Kitから `SKILL.md` を読み、候補の起点や採用版の元案からの差分に適用します。 [poteto-modeの共通手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md) · [deslop](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/deslop/SKILL.md)

サブスクリプション認証を済ませ、例の `settings_file` を教材の外に置いたClaude Code設定JSONの絶対パスに置き換えます。以下は使用する `Agent` と、担当が作業先で使うGit操作を指定する例です。`/path/to/arena-r01` は教材と公式クローンの外に作る記録用ディレクトリの絶対パスに統一します。親ディレクトリは用意しておき、記録用ディレクトリはこの例で新規作成します。末尾の `arena-r01` は同じ教材内で試行ごとに変えます。 `/path/to/plugins` は固定クローンの場所に合わせます。 [CLIの設定オプション](https://code.claude.com/docs/en/cli-reference#cli-flags) · [Claude Codeの権限](https://code.claude.com/docs/en/permissions#how-path-patterns-match)

```json
{
  "permissions": {
    "allow": [
      "Agent(general-purpose)",
      "Agent(pstack:poteto-agent)",
      "Agent(pstack:comment-sicko)",
      "Bash(git worktree add -b *)",
      "Bash(git -C /path/to/arena-r01/worktrees/* add *)",
      "Bash(git -C /path/to/arena-r01/worktrees/* commit *)"
    ],
    "deny": ["Edit(//path/to/plugins/**)"]
  }
}
```

候補と採用版は `--add-dir` で加えた `worktrees` 配下に置き、`acceptEdits` で編集します。設定例の `Edit` の拒否規則はClaude Codeのファイル編集ツールに適用されます。Bashには担当worktree内で作業する指示を渡し、公式クローンは参照にだけ使うよう求めます。実行前後のGitの状態を照合し、公式クローンに差分があれば保留します。候補のビルドや起動に追加のコマンドが必要なら、その内容を確認して許可するか手動で実行します。初回の設定で候補生成に必要な操作が拒否されたときは、呼び出しと理由を記録して保留します。

```bash
(
set -eo pipefail
plugins_repo=/path/to/plugins
settings_file=/path/to/arena-settings.json
record=/path/to/arena-r01
pin=4d5593ed7f5d978ab643800443aad3d8c131d289
pstack_dir="$plugins_repo/harness/pstack/claude-code"
team_kit_dir="$plugins_repo/cursor-team-kit"
test -f "$settings_file"
test -z "$(git status --porcelain --untracked-files=all)"
test "$(git -C "$plugins_repo" rev-parse HEAD)" = "$pin"
test -z "$(git -C "$plugins_repo" status --porcelain --untracked-files=all -- harness/pstack/claude-code cursor-team-kit)"
test -f "$pstack_dir/docs/harness/claude-code.md"
test -f "$team_kit_dir/skills/deslop/SKILL.md"
test "$(node -p 'require(process.argv[1]).version' "$pstack_dir/.claude-plugin/plugin.json")" = 0.15.49
for file in skills/arena/SKILL.md docs/harness/claude-code.md; do
  git -C "$plugins_repo" show "$pin:harness/pstack/claude-code/$file" |
    diff -u - <(sed 's/\r$//' "$pstack_dir/$file")
done
mkdir "$record"
run_label=${record##*/}
worktree_root="$record/worktrees"
mkdir "$worktree_root"

prompt=$(cat <<'PROMPT'
展示会の来場者向け案内を、指定の venue.json を使って試作してください。日本語の初期画面から、固定時刻を基準にしたホールBの次の開演時刻と催し名、正面入口からホールBまでの段差のない経路を、それぞれ2クリック以内で見つけられるようにしてください。経路は正面入口からホールBまでの経由地を順に表示してください。各区間は、paths の stepFree: true の辺を from から to へ進む一方向の移動です。会場データを読み込んでローカルで起動・操作できるアプリを実装し、ソース一式、必要な環境・起動と停止のコマンド・アクセス先、検討した代替案と採らなかった理由を残してください。会場に関する表示と判定はデータから求め、データを差し替えたときは再計算してください。該当する催しや段差のない経路がなければ、その旨を表示してください。元データはそのまま使います。作業はローカルで完結させてください。
PROMPT
)
rubric=$(cat <<'RUBRIC'
Parent-only scoring. Use a fresh desktop browser context with no touch emulation and a 1280×800 CSS px viewport for each operation. Score 1 point each for (1) Hall B at 13:30 with the title センサーで動く模型, (2) a route that starts at the main entrance (entrance), ends at Hall B (hall-b), and follows a directed from-to edge with stepFree true for every displayed segment, (3) reaching the next session in at most two clicks, and (4) reaching the route in at most two clicks. Count every click on the app UI after loading, including mistaken clicks. Record scrolling separately and do not use browser Find or direct URL entry to locate the answer. Initial visibility counts as zero clicks. Score both candidates.
For each candidate and for the selected result, create three fresh copies at its result commit. Change only venue.json. Before rebuilding, check git status --short and save git diff -- venue.json for each copy. Rebuild and restart each copy as its launch instructions require. Record its launch directory, the input path, the change, and the resulting display. In the first copy, move the 13:30 Hall B event to 13:35 and rename it 模型の実演. In the second, mark the lift-1 to lift-2 edge stepFree false. In the third, set clock to 14:11 local time on the same day. Check for the new time and title, the absence of a step-free route, and the absence of a next event, respectively.
Prefer a candidate with four points and all three input-change checks passed. Among passing candidates, choose the easiest for a future maintainer to extend while preserving those checks. Break a tie by clear boundaries and smaller interfaces between data loading, time/route decisions, and rendering. Record the evidence and reasons. The selected result must pass all four checks and all three input-change checks. Keep this rubric with the parent. Give initial and replacement runners the entire common task verbatim, with only operational details such as their worktree, label, and the input path added.
RUBRIC
)
extra=$(cat <<EXTRA
Read the Claude Code adapter at $pstack_dir/docs/harness/claude-code.md and follow it to read the local poteto-mode SKILL.md. Before applying a principle, read its full local SKILL.md. The principles for this run include laziness-protocol, separate-before-serializing-shared-state, redesign-from-first-principles, and prove-it-works. Read and apply skills/unslop/SKILL.md to prose and skills/technical-writing/SKILL.md to documentation. Stop and record the file and reason if a required local file cannot be read. Use the official checkout only to read reference files.
Before launching any runner, make a task list for Frame, Fan out, Cross-judge, Pick, Graft, and Verify. Update it after each phase. Select two seats from the arena runners role or the mapped defaults. Record the omitted seat and reason. Apply the adapter model mapping, then follow Arena Phase A for same-family retry and dropout. Record the requested and effective models, effort, and substitutions. For an inherited seat use general-purpose without a model argument. When using pstack:poteto-agent, pass both mapped model and effort on every call.
Prepare two distinct worktrees under $worktree_root with git worktree add -b BRANCH PATH START_SHA, using the parent's starting commit for both. Prefix every branch name for this run with $run_label- and use a fresh suffix for each retry. Keep candidate-1 and candidate-2 as the scoring labels. Record the labels, absolute paths, starting HEADs, and venue.json blob IDs. Check that both starting HEADs and inputs match the parent before starting.
Start each runner prompt with this exact line: Read $pstack_dir/skills/poteto-mode/worker.md before anything else. For pstack:poteto-agent include the absolute path $pstack_dir/skills/poteto-mode/SKILL.md. Give the full common task verbatim along with the operational assignment and exclude the scoring rubric. In every shell call require git -C ASSIGNED_PATH or cd into the assigned worktree. Give the absolute path of its venue.json. Use absolute paths inside that worktree for all lesson files, and allow read-only access to the required pstack reference files. Keep the original input and the parent checkout unchanged.
Launch both fresh non-fork Agent calls in one assistant message. If a runner produces no artifact, record the dropout and fill the seat using the same selection rules. Use a new worktree at the same starting SHA and a new label. Give replacements the same verbatim task and boundaries, or rerun the pair. Compare only once two artifacts are ready. Before fixing the result SHA for either candidate, apply $pstack_dir/skills/no-comments/SKILL.md within that candidate worktree, scoped to its changes from the explicit starting SHA. Apply accepted fixes within the assigned scope. Then read $team_kit_dir/skills/deslop/SKILL.md as a read-only reference and apply it to the same diff before committing. Each runner returns its worktree, base and final result commits, launch instructions, and the alternatives it considered and why it rejected them. Score only the final committed results. Use clean checkouts of each result commit to gather browser evidence. If an authorized browser driver is unavailable, hand off both paths, commits, and launch instructions for the manual browser procedure. Stop before claiming a score or selected result without evidence.
After both candidates finish, apply the adapter to the cross-judge pool and check the effective model's vendor. A non-Claude name that maps to the parent model does not qualify. If a model is rejected, try a valid model of the same family, then the next eligible pool entry. If none qualifies, record why, read both artifacts and rationales end to end, and score both yourself. Otherwise start a read-only judge with both artifacts, the rubric, and evidence for actual browser behavior. Begin the judge's prompt with the same worker.md line as the runners. Prohibit file edits, then compare both candidate worktrees and the evaluation copies with their recorded clean commits. Discard any scores based on changed files. Re-run on clean copies, or document the reason and score those copies yourself. While the judge scores, read each artifact and rationale end to end and score both yourself. Compare scores and the recommended base before picking.
Re-read the unselected artifact. From the selected candidate's result commit, create a new branch and worktree under $worktree_root. Integrate only justified parts by hand, and record their origin as well as the parts left out and why. If integration changes the selected worktree, apply deslop to the integration diff and commit the changes with the original input intact. If nothing changes, retain the selected candidate commit as the final result. Verify the selected commit on the four original-input criteria and three input changes. Record the selected path and commit and link to the screenshots, operations, input copies or diffs, and findings. Preserve the two candidate artifacts separately.
EXTRA
)

printf 'Arena records: %s\n' "$record"
printf '%s\n\n%s\n' "$extra" "$rubric" > "$record/parent-prompt.txt"
claude --version > "$record/cli-version"
git rev-parse HEAD > "$record/start-sha"
if CLAUDE_CODE_FORK_SUBAGENT=0 claude -p --model claude-sonnet-5-5 \
    --setting-sources project --settings "$settings_file" --strict-mcp-config \
    --plugin-dir "$pstack_dir" --add-dir "$pstack_dir" --add-dir "$team_kit_dir" --add-dir "$worktree_root" \
    --append-system-prompt "$(cat "$record/parent-prompt.txt")" --permission-mode acceptEdits \
    --output-format stream-json --verbose \
    -- "/pstack:arena $prompt" > "$record/session.jsonl" 2> "$record/stderr"; then
  code=0
else
  code=$?
fi
printf '%s\n' "$code" > "$record/exit"
git rev-parse HEAD > "$record/end-sha"
git status --porcelain --untracked-files=all > "$record/parent-status"
test "$(cat "$record/start-sha")" = "$(cat "$record/end-sha")"
test ! -s "$record/parent-status"
test "$(git -C "$plugins_repo" rev-parse HEAD)" = "$pin"
test -z "$(git -C "$plugins_repo" status --porcelain --untracked-files=all -- harness/pstack/claude-code cursor-team-kit)"
exit "$code"
)
```

子担当に指定できるのはClaude Codeの `Agent` が示すモデルです。アダプターは `~/.claude/rules/pstack-models.md` の役割別設定を参照し、未設定ならスキルの既定値を対応表で変換します。役割別設定がコンテキストに見えなければ、主担当がルールファイルを明示的に読み、対象行がなければ既定値を使います。公式の既定は3枠です。本章は比較を2案に絞るため、使う2枠と外した枠、その理由を記録します。非Claude指定を変換した継承枠や `auto`、`inherit-parent` では `general-purpose` で起動して `model` を省きます。`pstack:poteto-agent` を使う場合は、変換後の `model` と `effort` を呼び出しごとに指定します。候補ごとに当初の指定、実際のモデル、置換理由を記録します。親に指定したSonnet 5.5のCLI応答は第8章で確認済みです。 [Claude Codeアダプターのモデル対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

表示されたフォルダーにCLIの版、標準出力、標準エラー、終了コード、起点と親の作業状態を保存します。`session.jsonl` の初期化記録でセッションID、プラグイン名とパス、ロードエラー、Arenaの登録を確認します。対応する設定ディレクトリの `projects/<workspace>/<session-id>.jsonl` に、`/pstack:arena` に対して固定版のスキル本文が展開された記録があるか確認します。対応する版では `UserPromptExpansion` のセッションID・コマンド名・トランスクリプトのパスも照合に使えます。終了0やコマンド名の入力だけでは起動の証拠になりません。スキル展開を確認できない場合は未確認として実演を保留します。 [非対話モードの出力](https://code.claude.com/docs/en/headless#get-structured-output) · [スキル本文が展開される時点](https://code.claude.com/docs/en/skills#skill-content-lifecycle) · [UserPromptExpansion](https://code.claude.com/docs/en/hooks#userpromptexpansion)

この例は教材側で作ったworktreeの絶対パスを候補に渡す方式です。通常の担当は親の作業ディレクトリから始まるため、Bash呼び出しごとに `git -C <作業先>` または `cd <作業先> && …` を使い、ファイル操作にも作業先の絶対パスを使います。初回担当と補充担当には親の会話を引き継ぐforkを使いません。親の記録で二つの `Agent` 呼び出しが同じメッセージにあり、共通依頼と作業先があること、担当の依頼に親用の採点表が入っていないことを照合します。 [担当の作業ディレクトリ](https://code.claude.com/docs/en/sub-agents#write-subagent-files) · [forkの会話引き継ぎ](https://code.claude.com/docs/en/sub-agents#how-forks-differ-from-other-subagents)

担当が返した開始SHAは、担当を起動する前に取った各候補のHEADの記録と、親の `start-sha` に照合します。完了後の作業先と終了SHAは `git worktree list --porcelain` で確かめます。各候補で `git rev-parse HEAD:venue.json` を使い、会場データが起点と同じ内容であることを確かめます。親のチェックアウトと固定プラグインの状態も読み戻します。候補の開始・完了は、親の同じメッセージにある二つの `Agent` の呼び出しIDと、取得できるタスク開始・完了の通知を対応させます。親の出力に担当の経過がなければ、アダプターが案内する当該ワークスペースのセッションの `subagents/` を読みます。モデルや開始・完了など、確認できなかった項目は「未確認」と記録します。主担当は両方の保存先を開けることを確かめてから採点します。

:::

## 元案を選び、必要な部分を取り込む

公式手順では、出力がなかった担当を脱落として記録し、残った候補で続けられます。本章は2案を揃える条件を追加しています。1案しか得られなければ、同じモデル選定ルールで補充担当を選び、共通依頼の全文を変更せずに渡します。新しいworktreeと `candidate-1-retry-1` のような識別名を割り当て、変更理由、モデル、作業先を記録します。並行試作からやり直す方法もあります。

両候補がそろったら、主担当が実画面を操作して採点します。候補が返したコミットをクリーンな検証用worktreeに開き、開始時のHEADと作業差分を記録します。入力変更用のコピーも同じコミットから作ります。元入力と3つの変更の操作・画像を、候補名とコミットに結び付けます。

今回のCLIには候補コミットの引き渡しまでを任せ、ブラウザー採点は各コミットから展開した検証用コピーで別に行いました。依存パッケージは不要で、どちらも `node server.js` で起動しました。ループバック上のサーバーをWindowsのChromeとPlaywright Coreで操作し、結果を1280×800 CSSピクセルで撮影しました。

それぞれの案が示した環境・ビルドと起動のコマンド、作業ディレクトリ、URLを試行ごとに記録します。静的な試作なら、検証用worktreeで `python3 -m http.server 4178 --bind 127.0.0.1` を実行し、`http://127.0.0.1:4178/` を開く方法があります。Playwrightでは操作のたびに `browser.newContext({ viewport: { width: 1280, height: 800 } })` を呼び、記録後に閉じます。手動確認ではすべてのシークレットウィンドウをいったん閉じてから、新しいシークレットウィンドウを開きます。開発者ツールで同じ画面寸法とデバイス種別「デスクトップ」を選びます。初期画面と答えの表示後を候補名と操作順で保存します。次の候補や試行に移る前にサーバーを停止します。 [Chromeのデバイスモード](https://developer.chrome.com/docs/devtools/device-mode)

手動確認のあと、元の教材ルートで同じセッションを開きます。初回の例はサブシェルで実行したため、以下でパスを初回と同じ値に設定し直します。`record` は初回に表示された記録用ディレクトリ、`session_id` は `session.jsonl` の初期化記録にあるIDです。親用の同じ指示ファイルを読み直し、初回の作業規則と採点表を引き継ぎます。

```bash
(
set -e
plugins_repo=/path/to/plugins
pstack_dir="$plugins_repo/harness/pstack/claude-code"
team_kit_dir="$plugins_repo/cursor-team-kit"
settings_file=/path/to/arena-settings.json
record=/path/to/arena-r01
worktree_root="$record/worktrees"
session_id='初期化記録のセッションID'
test -d "$pstack_dir" && test -d "$team_kit_dir" && test -d "$worktree_root" || exit 1
test -r "$settings_file" && test -r "$record/parent-prompt.txt" || exit 1
CLAUDE_CODE_FORK_SUBAGENT=0 claude --resume "$session_id" \
  --model claude-sonnet-5-5 --setting-sources project \
  --settings "$settings_file" --strict-mcp-config --permission-mode acceptEdits \
  --append-system-prompt "$(cat "$record/parent-prompt.txt")" \
  --plugin-dir "$pstack_dir" --add-dir "$pstack_dir" --add-dir "$team_kit_dir" --add-dir "$worktree_root"
)
```

再開時の依頼に、候補別のSHA・操作・判定・画像の保存先を添えます。主担当の記録を確認し、公式の採点工程（Cross-judge）から再開します。採点担当を省く条件に当てはまる場合は、理由を残して元案を選びます。採用版の確認も手動で行う場合は、取り込み済みのSHAで同様に確認し、結果を戻して検証を終えます。 [Claude Codeの再開時の指示](https://code.claude.com/docs/en/cli-reference#system-prompt-flags-in-resumed-conversations)

公式Arenaでは、両候補が揃ってから読み取り専用の採点担当を起動します。親のモデルが分かる場合は、`arena cross-judge pool` から親と異なるベンダーの最初の適格なモデルを選びます。指定が拒否されたら、同系列の有効なモデル、次の適格候補の順に試します。変換がある環境では変換後のモデルでベンダーを確かめます。親のモデルが不明なら、プールの最初の実モデルを使ってベンダー照合ができなかった旨を記録します。採点担当を確保できなければ省略理由を残します。 [公式Arenaの採点](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md)

この実演例の親はClaudeです。Claude Code用アダプターは非Claudeの指定を親のモデルに置き換えます。有効な別ベンダー担当を確保できない場合は、主担当の採点で進め、省略理由を統合メモに残します。確認できない設定やモデルは未確認と記録します。

別ベンダーの担当を置ける環境では、両候補と採点表を渡し、項目別の得点と推奨案を依頼します。実画面の操作を確認できるよう、変更を加えずに操作できるプレビューか、候補別に初期画面・到達画面・操作順・入力変更後の記録を添えます。記録から確かめられない項目は未確認として返してもらい、主担当が実操作で埋めます。採点担当の結果を待つ間に、主担当も両案を通読して採点します。Claude Code用アダプターで読み取り専用の担当に対応するのは `Explore` です。使う環境の読み取り専用機能と担当の実モデルを確認し、依頼に「ファイルを編集しない」と書きます。評価前後で候補と検証用worktreeのHEADと `git status` を照合します。変更があればその採点は保留し、記録済みのSHAからクリーンな検証用コピーを作って再採点します。採点担当を使えない場合は理由を残し、そのコピーを主担当が採点します。得点と推奨案が揃ったら主担当の採点と照合し、推奨が分かれたら両者の根拠と基準の曖昧さを調べてから選びます。

主担当は両候補の実装と設計メモを通読し、操作結果と根拠を照合します。同じ利用者要件に対する画面や構成の違いは、採点して比較します。候補同士の設計の方向性が大きく分かれた場合は、課題の指定に曖昧さがなかったかを確かめます。比べる対象が揃うよう課題を再設定し、並行試作と採点をやり直します。統合は、採る理由を説明できる部分に限ります。全条件に合格した候補があればその中から元案を選びます。合格候補がなく、方向性が揃っていて別案で不足を補える場合は、未達の案を統合の起点にできます。 [公式Arenaの採点・採用手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md)

選ばなかった候補をもう一度読みます。採る価値のある部分があれば元案の構造に合わせて手作業で組み込み、出所を記録します。検討して採らなかった部分と理由も残します。似た案に収束した場合は、共通案を採用した理由を記録します。

元案として選んだ候補のコミットから、採用版用のブランチとworktreeを新しく作ります。取り込みで差分が生じたら、元データを維持した状態で変更をコミットします。差分がなければ元案のSHAを使います。作業先と採用版のSHAを記録します。その版を起動して、4項目の表示と操作を画像に残します。入力変更は同じSHAから3つの検証用コピーを作り、一つずつ変更して必要な再ビルドと再起動を行います。統合メモには、採用版のSHAと試行ごとの入力（元の `venue.json` のblob ID、変更分のコピーか差分）、起動の手順とURL、操作と画像の保存先、判定を対応づけます。4項目と3つの変更の合格を確認してから引き取ります。

## 実測で選んだ案

親の同じメッセージに、2件の `Agent` 呼び出しがありました。どちらも `general-purpose` で親のSonnet 5.5を継承し、起点 `05a9d85` の別々のworktreeで同じ `venue.json` を使いました。初回の候補1はBashの権限拒否でコミットを残せず、同じ起点と依頼で別の担当を起動しました。比較したのは、補充の候補1bと、初回から残った候補2です。親が両案の `no-comments` と `deslop` を確認し、候補1bの単体テスト6件と候補2の5件の成功を記録しました。最終コミットを固定してから、ブラウザー検証へ渡しました。

| 確認項目 | 候補1b `d655fc8` | 候補2 `51d917c`・採用版 |
| --- | --- | --- |
| 次の開演 | 「ホールBの次の開演」を1回押し、13:30「センサーで動く模型」 | 同じ操作と結果。基準時刻から20分後と表示 |
| 段差のない経路 | 「段差のない経路」を1回押し、正面入口 → E1の1階 → E1の2階 → ホールB | 「正面入口からの段差のない経路」を1回押し、同じ順路と各区間の移動手段を表示 |
| 元入力での採点 | 4点 | 4点 |
| 開演を13:35に変更 | 13:35「模型の実演」を表示 | 13:35「模型の実演」を表示 |
| E1の途中の辺を段差ありに変更 | 段差のない経路なしと表示 | 段差のない経路なしと表示 |
| 基準時刻を14:11に変更 | これから始まる催しなしと表示 | これから始まる催しなしと表示 |

両案の経路に出た3区間を、`entrance → lift-1`、`lift-1 → lift-2`、`lift-2 → hall-b` の辺と照合しました。いずれも `stepFree: true` です。ネイティブの採点担当で別ベンダーを確保できないClaude Code構成だったため、今回の採点は、候補を書いていない操作者が行いました。

候補2では判定が `lib/guide.js` にまとまり、起動と画面表示から独立して変更できます。画面の結果領域には `aria-live` があり、経路の各区間を順番と移動手段つきで表示します。両案はデータの読み込みと幅優先探索の構成が近く、候補1bから移す実装はありませんでした。基準時刻と開演が同時のときは、始まる催しを画面に出す候補2の判断を採用しました。

候補2の `51d917c` を採用版として別の作業先に展開し、新しいブラウザーコンテキストで元入力の4項目と入力変更3件を再検証しました。すべて同じ判定でした。

![採用版でホールBの次の開演を表示した画面](/images/pstack-blueprint/arena-selected-next.png)

![採用版で正面入口からホールBまでの段差のない経路を表示した画面](/images/pstack-blueprint/arena-selected-route.png)

採用版の検証で不合格が出た場合は、次のように戻ります。

- 課題に指定漏れがあった場合は、課題を再設定し、並行試作と採点をやり直します。
- 検証で見つかった問題を候補の一方が解決していた場合は、取り込み工程に戻って反映し、同じ基準で検証します。
- 両候補に解決がなければ、課題と採点基準の不足を確認します。失敗した操作と必要な振る舞いを具体化して課題を再設定し、並行試作と採点からやり直します。

引き取る成果物は、元入力の4項目と入力変更3件を通した採用版と統合メモです。メモには、候補の起点・結果のSHA、各操作と判定、採用理由と取り込みの有無、採用版の再検証結果を残します。

自分の題材に移すときは、どの案にも共通する入力、利用者が最初に答えを見つけたい問い、成否が見える操作を一つずつ書き出すと、同じ採点表を作れます。[次章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/parallel-cli-prs)では、比較のために同じ仕事を配る代わりに、独立した変更を担当ごとに配り、二つのPRを引き取ります。
