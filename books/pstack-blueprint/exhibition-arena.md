---
title: "展示会案内を並行で試作し、採用案を選ぶ（実演結果は未掲載）"
---

**機能地図**　「開発・改善」「設計・並列試作・レビュー」「進め方」

[第8章](./library-return-fix)では、すでに動いているアプリの一箇所を直しました。初めて作る画面では、どの導線が使いやすいかも決める必要があります。pstackの **Arena** は、同じ仕事を複数の担当に一度に渡し、比較基準に沿って採用案を選び、必要な部分を取り込んで確かめるスキルです。本章では、来場者向けの展示会案内をこの手順で設計します。 [公式Arena](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md)

:::message
**実演結果（TBD）**　会場データから期待値を確認済みです。2案の生成・実画面での採点・採用後の再検証は実施後に追記します。以下はそのまま使える題材と検証手順です。
:::

## 実装の前に、答えと採点を決める

正面入口にいる来場者が、ホールBの「次の開演」と「段差のない行き方」を調べます。データの基準時刻は日本時間13:10です。ホールBの12:40の催しは過ぎており、次は13:30の「センサーで動く模型」です。経路は **正面入口 → エレベーターE1（1階） → エレベーターE1（2階） → ホールB**。階段S1を通る辺には `stepFree: false` が付いています。

各候補を採点するときは、ページを新しく開き、幅1280×高さ800 CSSピクセルで始めます。「開演」と「経路」はそれぞれ初期画面から試します。候補の選択やページの起動は準備です。画面に最初から出ている情報は0クリックと数えます。

| 採点項目 | 1点の条件 | 残す記録 |
| --- | --- | --- |
| 開演の正確さ | ホールBの13:30と催し名が両方一致 | 実際の表示 |
| 経路の正確さ | 正面入口からホールBまでがデータの辺で順につながり、全区間が段差なし | 画面に出た順路とデータの辺 |
| 開演までの操作 | 初期画面から2クリック以内 | 押したラベルと回数 |
| 経路までの操作 | 初期画面から2クリック以内 | 押したラベルと回数 |

4点を合格とします。この実演では主担当が採点します。制作担当への共通依頼に含めるのは、2クリック以内という利用者要件と、制作物の条件です。採点表、合格点、同点時の選び方は主担当の手元に置きます。

各候補で、4項目の得点に加え、検証用コピーの `venue.json` だけを変えたときの表示を確認します。以下の変更は元の入力から一つずつ加え、各コピーをそのフォルダーから起動します。候補の手順に沿って必要な再ビルドと再起動を行い、起動場所、参照した会場データのパス、変更内容、表示と判定を記録します。

- 13:30の催しを13:35の「模型の実演」に変えると、ホールBの次の開演と催し名が追従する。
- エレベーターE1の1階から2階への辺を `stepFree: false` に変えると、段差のない経路が見つからないと示す。

4点かつ両方の変更に追従した候補を優先します。合格候補が複数なら、4項目と入力変更への追従を保ちながら将来の変更を加えやすい案を選びます。判断が並ぶ場合は、データの読み込み、時刻と経路の判定、画面表示の境界が明瞭で、部品間の受け渡しが少ない案を優先し、根拠となるファイルを記録します。ほかの案に不足を補う部分や採る価値のある改善があれば、取り込みを検討します。両候補に不足を解決する実装がなければ、課題を再設定して再試作します。引き取る採用版には4項目と2変更への追従がすべて必要です。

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

[付録A](./quick-setup)のClaude Code CLIで、専用の空フォルダーに教材を用意します。`git init` し、Gitの作者名とメールアドレスを設定します。ルートに `venue.json` を保存して `git add -- venue.json` と `git commit -m 'Add venue data'` を実行します。`git ls-tree --name-only HEAD` が `venue.json` の1件、`git status --short` が空になれば準備完了です。このコミットから分けた各worktreeの `./venue.json` を共通入力として、次の依頼を `/pstack:arena` に渡します。

> 展示会の来場者向け案内を、同じ `venue.json` から二つの候補として並行に試作してください。日本語の初期画面から、固定時刻を基準にしたホールBの次の開演時刻と催し名、正面入口からホールBまでの段差のない経路を、それぞれ2クリック以内で見つけられるようにしてください。経路は正面入口からホールBまでの経由地を順に表示し、表示が隣り合う場所の各組は paths の stepFree: true の辺に対応させてください。会場データを読み込んでローカルで起動・操作できるアプリを実装し、ソース一式、必要な環境・起動と停止のコマンド・アクセス先、検討した代替案と採らなかった理由を残してください。会場に関する表示と判定はデータから求め、データを差し替えたときは再計算してください。該当する催しや段差のない経路がなければ、その旨を表示してください。元データはそのまま使います。作業はローカルで完結させてください。

公式手順では、主担当が担当を起動する前に課題と採点基準を定め、作業表に「課題設定 → 候補の並行作成 → 別ベンダーの読み取り専用担当による採点 → 元案の選択 → 部分の取り込み → 検証」を並べます。親のベンダーが分かっている場合は、まずプールから親と異なるベンダーの候補を選びます。その候補が拒否されたら同系列の有効なモデルを試し、変換後の実モデルも別ベンダーか確認します。その候補が使えない場合は、プール内の次の適格候補を試します。そこで担当を確保できなければ、省略理由を記録します。親のモデルが分からないときは最初の実モデルを使い、ベンダー照合が未実施であることを記録します。`TodoWrite` がない環境では、返信中に一覧を持ち、工程の完了ごとに更新します。二つの担当を同じメッセージ内で起動し、同じ課題を渡します。Claude CodeではGit worktreeで分離し、`candidate-1`、`candidate-2` の識別名を採点表、画像、統合メモでも揃えます。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

:::details CLIで依頼を渡す例

**実演前の起動例（TBD）。** この例は実行環境の許可設定が確定する前の手順案です。実行前に Agent の起動、worktreeの作成と編集、Bashとブラウザーの操作・撮影が許可されるか確認します。設定できない操作があれば起動前に保留します。また、この一行の依頼を非対話モードで渡し、Arenaが実際に起動したことを示す確認結果もTBDです。

起動は `venue.json` をコミットした教材リポジトリのルートで行います。Bashで実行し、Git、Node.js、`diff`、`sed`、`cat`、`mktemp`、Claude Code CLIを使います。例の `/path/to/plugins` は、付録Aの固定コミットに切り替えた公式クローンの絶対パスに置き換えます。専用クローンを切り替える場合は、クローン先で `git checkout --detach 4d5593ed7f5d978ab643800443aad3d8c131d289` を実行します。固定コミットのHEADとマニフェストの版を確認し、Claude Code用パッケージの配下に未コミット変更・未追跡ファイルがないことを確かめます。Arenaとアダプターは固定コミットに収録されたファイルとも照合します。Claude Code用のArenaには、冒頭でリンクした共通原本にアダプターを読む指示が加わっています。

サブスクリプション認証と、非対話モードでの教材編集、`Agent` の起動、worktreeの準備、Bashでの教材起動に必要な権限を、使う環境側で事前に設定します。例にある `acceptEdits` は編集の権限モードです。`Agent` とBashを含む具体的な許可設定は、実演で確認してからTBD欄に記録します。必要な操作が拒否された場合は、呼び出しと理由をログに残し、その回を中断します。

```bash
(
set -eo pipefail
plugins_repo=/path/to/plugins
pin=4d5593ed7f5d978ab643800443aad3d8c131d289
pstack_dir="$plugins_repo/harness/pstack/claude-code"
test "$(git -C "$plugins_repo" rev-parse HEAD)" = "$pin"
test -z "$(git -C "$plugins_repo" status --porcelain --untracked-files=all -- harness/pstack/claude-code)"
test -f "$pstack_dir/docs/harness/claude-code.md"
test "$(node -p 'require(process.argv[1]).version' "$pstack_dir/.claude-plugin/plugin.json")" = 0.15.49
for file in skills/arena/SKILL.md docs/harness/claude-code.md; do
  git -C "$plugins_repo" show "$pin:harness/pstack/claude-code/$file" |
    diff -u - <(sed 's/\r$//' "$pstack_dir/$file")
done

prompt=$(cat <<'PROMPT'
展示会の来場者向け案内を、同じ venue.json から二つの候補として並行に試作してください。日本語の初期画面から、固定時刻を基準にしたホールBの次の開演時刻と催し名、正面入口からホールBまでの段差のない経路を、それぞれ2クリック以内で見つけられるようにしてください。経路は正面入口からホールBまでの経由地を順に表示し、表示が隣り合う場所の各組は paths の stepFree: true の辺に対応させてください。会場データを読み込んでローカルで起動・操作できるアプリを実装し、ソース一式、必要な環境・起動と停止のコマンド・アクセス先、検討した代替案と採らなかった理由を残してください。会場に関する表示と判定はデータから求め、データを差し替えたときは再計算してください。該当する催しや段差のない経路がなければ、その旨を表示してください。元データはそのまま使います。作業はローカルで完結させてください。
PROMPT
)
rubric=$(cat <<'RUBRIC'
Parent-only scoring. Use a fresh 1280×800 CSS px viewport for each task. Score 1 point each for (1) Hall B at 13:30 with the title センサーで動く模型, (2) a route that starts at the main entrance (entrance), ends at Hall B (hall-b), and follows data edges with stepFree true for every displayed segment, (3) reaching the next session in at most two clicks, and (4) reaching the route in at most two clicks. Initial visibility counts as zero clicks. Score both candidates.
In fresh copies, change only venue.json. Rebuild and restart each copy as its launch instructions require. Record its launch directory, the input path, the change, and the resulting display. In one copy, move the 13:30 Hall B event to 13:35 and rename it 模型の実演. In the other, mark the lift-1 to lift-2 edge stepFree false. Check that the first copy shows the new time and title and that the second says there is no step-free route.
Prefer a candidate with four points and both input-change checks passed. Among passing candidates, choose the easiest for a future maintainer to extend while preserving those checks. Break a tie by clear boundaries and smaller interfaces between data loading, time/route decisions, and rendering. Record the evidence and reasons. The selected result must pass all four checks and both input-change checks. Give runners the common task and only their operational assignment, keeping this scoring brief with the parent.
RUBRIC
)
extra="Read the Claude Code adapter at $pstack_dir/docs/harness/claude-code.md. Follow it to read the local poteto-mode SKILL.md and, before applying each, the full SKILL.md in skills/principle-laziness-protocol, skills/principle-separate-before-serializing-shared-state, skills/principle-redesign-from-first-principles, and skills/principle-prove-it-works. If a required file cannot be read, stop and record the file and reason. For design notes and the synthesis memo, read and apply the full local skills/technical-writing/SKILL.md and skills/unslop/SKILL.md when applicable; record the reason and stop if a required file cannot be read. Before launching any runner, make a task list for Frame, Fan out, Cross-judge, Pick, Graft, and Verify, then update it after each phase. The official defaults have three seats; this lesson compares exactly two. Select two from the arena runners role, or the mapped defaults if the role is missing. Record any excluded seat and the reason. On rejection use a supported model of the same family or record a dropout and restore two candidates before comparing. Record substitutions and reasoning effort, following poteto-mode. Before launching, prepare separate worktrees from the current commit and record their absolute paths under candidate-1 and candidate-2. Start each Agent brief with this exact line: Read $pstack_dir/skills/poteto-mode/worker.md before anything else. For pstack:poteto-agent also include the absolute path $pstack_dir/skills/poteto-mode/SKILL.md. In one assistant message, issue both Agent calls with each runner's assigned absolute path and the relative input ./venue.json. Give both the same brief, including the two-click user requirement. If a launched runner produces no artifact, record the dropout. This lesson requires two artifacts: pick a valid replacement using the same model selection rules, assign a new worktree and a retry label such as candidate-1-retry-1, and issue the same task. Record the model, label, path and reason; alternatively rerun the pair. Score only once two artifacts are available. Ask each runner to commit its output locally and return its path, commit ID, launch instructions, and a short rationale that names alternatives considered and rejected and why. Keep scoring with the parent. Check the cross-judge pool and apply the adapter and use the effective model after conversion to check vendor eligibility for a read-only judge. A non-Claude name that maps to the parent model does not qualify. If none is available, record why Phase C is skipped and have the parent score both. If one is available, send both candidates and the scoring rubric to that read-only judge. In its brief prohibit file edits; record and compare the HEAD and git status of both candidate worktrees before and after judging. Request criterion scores and a recommended base, compare with the parent scores, and record differences and their reasons. Before picking, read each candidate and rationale end to end. Re-read the candidate that was not picked and integrate only justified changes by hand, recording their origin. Verify the selected artifact on all four original-input checks and both input changes after integration; record outcomes and evidence. Preserve the artifacts, scores, and selected output separately."

log_file=$(mktemp /tmp/pstack-arena.XXXXXX.jsonl)
printf 'Arena log: %s\n' "$log_file"
claude -p --model claude-sonnet-5-5 \
  --setting-sources project --strict-mcp-config \
  --plugin-dir "$pstack_dir" --add-dir "$pstack_dir" \
  --append-system-prompt "$extra"$'\n'"$rubric" --permission-mode acceptEdits \
  --output-format stream-json --verbose \
  -- "/pstack:arena $prompt" > "$log_file"
)
```

子担当に指定できるのはClaude Codeの `Agent` が示すモデルです。アダプターは `~/.claude/rules/pstack-models.md` の役割別設定を参照し、未設定ならスキルの既定値を対応表で変換します。起動例の `--setting-sources project` でユーザー側のルールが自動で入るかはTBDです。役割別設定がコンテキストに見えなければ、主担当がルールファイルを明示的に読み、対象行がなければ既定値を使います。公式の既定は3枠です。本章は比較を2案に絞るため、使う2枠と外した枠、その理由を記録します。非Claudeの指定はセッションモデルを継承するので、置換と実際の担当モデルも記録します。親に指定したSonnet 5.5のCLI応答は第8章で確認済みです。

表示された一時ファイルにCLIの出力を保存します。同じメッセージ内の起動は親のツール呼び出し、候補の所在は担当が返した絶対パスとコミット、`git worktree list` から照合します。親の出力に担当の経過がなければ、アダプターが案内する当該ワークスペースのセッションの `subagents/` に記録があるか確認します。モデルや開始・完了など、確認できなかった項目は「未確認」と記録します。主担当は両方の保存先を開けることを確かめてから採点します。

:::

## 元案を選び、必要な部分を取り込む

公式手順では、出力がなかった担当を脱落として記録し、残った候補で続けられます。本章は2案を揃える条件を追加しています。1案しか得られなければ、同じモデル選定ルールで補充担当を選び、新しいworktreeと candidate-1-retry-1 のような識別名を渡して同じ課題を依頼します。変更理由、モデル、作業先を記録します。並行試作からやり直す方法もあります。

両候補がそろったら、主担当が実画面を操作して採点します。候補と採用版のブラウザー操作・撮影は、第9章と同じローカルChromeとPlaywright Coreを使う計画です。起動方法と権限の実測はTBDです。それぞれが示した環境と起動方法を記録し、その手順で開きます。Python 3がある環境で静的な試作を開く場合は、候補のフォルダーで `python3 -m http.server 4178 --bind 127.0.0.1` を実行し、ブラウザーで `http://127.0.0.1:4178/` を開けます。Chromeの開発者ツールで画面寸法を1280×800に指定し、初期画面と答えの表示後をスクリーンショットにして候補名と操作順で保存します。次の候補に移る前にサーバーを停止し、同じ画面寸法と基準時刻で立ち上げ直します。

公式Arenaの採点工程は、親と異なるベンダーの読み取り専用担当を選びます。この実演例の親はClaudeです。実行時はモデルルールの `arena cross-judge pool` とアダプターの変換を確認します。Claude Code単独の例では非Claudeの指定も親のモデルに置き換わります。利用できる別ベンダーの担当がいないことを確認できた場合は、別ベンダー評価を省き、主担当が採点する教材用の手順に切り替えます。ここに示したClaude Code単独の例は別ベンダー採点の実施を前提にせず、省略理由を統合メモに残します。確認できない設定やモデルは未確認と記録します。

別ベンダーの担当を置ける実行環境に切り替えて運用する場合は、両候補と採点表を渡し、項目別の得点と推奨案を得ます。Claude Codeで読み取り専用の担当を使う場合のアダプターの対応先は Explore です。別環境では、その環境の読み取り専用機能と担当の実モデルを確認します。担当への指示に「ファイルを編集しない」と書き、評価前後の各候補worktreeでHEADと git status を比較し、終了時に残った差分を記録します。主担当の採点と比較し、推奨が分かれたら両者の根拠と基準の曖昧さを調べてから選びます。

主担当は両候補の実装と設計メモを通読し、操作結果と根拠を照合します。同じ課題に対する設計の違いは採点と比較の対象です。候補が課題の想定から大きく発散した場合は、課題の指定不足を確認して再設定し、並行試作と採点をやり直します。統合は、採る理由を説明できる部分に限ります。全条件に合格した候補があればその中から元案を選びます。合格候補がなく、方向性が揃っていて別案で不足を補える場合は、未達の案を統合の起点にできます。 [公式Arenaの採点・採用手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md)

選ばなかった候補をもう一度読みます。採る価値のある部分があれば元案の構造に合わせて手作業で組み込み、出所を記録します。採る部分がなければ、その判断をメモします。似た案に収束した場合は、共通案を採用した理由を記録します。

取り込み後の採用版を元の会場データで起動し、4項目を検証します。候補と同じ粒度で、表示された時刻と催し名、順路と各辺、押したラベルと回数、画面寸法、画像、各判定を保存します。続けて採用版の検証用コピーを二つ用意し、先の変更を一つずつ加えて、それぞれから必要な再ビルド・再起動を行います。参照した会場データのパス、表示、判定、画像を元の会場データでの結果と対応付けて保存します。元データは採用版に維持し、4項目と2つの変更結果がそろってから引き取ります。

**判断例。** 両案とも4点で、2つの入力変更に追従したとします。片方は会場データを読む箇所と案内を組み立てる箇所が分かれ、もう片方はエレベーターの階が一目で分かる画面です。今後も時刻や経路の判定を画面から独立して修正しやすい案を元にし、階の見せ方を取り込みます。採用版を開き直し、同じ4項目と入力変更への追従を測ります。この例は採用基準を説明するための仮定です。

採用版の検証で不合格が出た場合は、次のように戻ります。

- 課題に指定漏れがあった場合は、課題を再設定し、並行試作と採点をやり直します。
- 検証で見つかった問題を候補の一方が解決していた場合は、取り込み工程に戻って反映し、同じ基準で検証します。
- 両候補に解決がなければ、課題と採点基準の不足を確認します。失敗した操作と必要な振る舞いを具体化して課題を再設定し、並行試作と採点からやり直します。

引き取る成果物は、同じ4項目と2つの入力変更への追従を確認した採用版と、判断をまとめた短い統合メモです。実行したら、表の各項目を統合メモにも残します。

| 実行後に記録する項目 | 実演結果 |
| --- | --- |
| pstackの版・固定コミットとパッケージの照合結果・Arenaの起動を確認した記録・同一メッセージの起動・担当モデル・各担当の開始と完了・識別名・worktreeの準備方法と割り当て・各コミット・画像 | TBD |
| 実行環境で使用した権限設定とブラウザーの操作・撮影手段 | TBD |
| 4項目の各判定・実際の時刻と催し名・順路と対応する辺・押したラベルと回数・画面寸法と画像・候補の起動手順・別ベンダー評価の結論または省略理由 | TBD |
| 各候補の2つの入力変更への追従結果と表示の記録 | TBD |
| 元案と選定理由・取り込んだ部分と出所・採らなかった案と理由・候補の収束や脱落 | TBD |
| 採用版の4項目と会場データ変更への追従の再確認・証拠 | TBD |

自分の題材に移すときは、どの案にも共通する入力、利用者が最初に答えを見つけたい問い、成否が見える操作を一つずつ書き出すと、同じ採点表を作れます。[次章](./parallel-cli-prs)では、比較のために同じ仕事を配る代わりに、独立した変更を担当ごとに配り、二つのPRを引き取ります。
