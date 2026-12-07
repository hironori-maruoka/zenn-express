---
title: "分担と引き渡し ── 並行PR・中断・再開"
---

**機能地図**　「PR・出荷」「長時間・引き継ぎ」「委任」「分担・検証・長時間作業」

複数のPRを任せるときは、最初に**誰が変更を書き、誰が実物を確かめ、誰がマージを決めるか**を定めます。次に、確認した時点のコミットと、これから引き取るコミットがどう対応するかを照合します。この章では、pstackがそれをどう分担し、途中で止めても再開できる形にするかを見ます。 [公式の検証・出荷ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md) · [長時間作業のガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/07-overnight.md)

![分担から引き渡しまで、証拠がつながる。作業を分ける。依存関係と担当を決める。PRを検証。現行headとCIを照合。引き取れる証拠。停止点や次の作業も残す。](/images/pstack-blueprint/illustrations/delegation-and-handoff.png)

章の内容をもとにした説明図。

## 誰が方針を決め、何を誰に渡すか

```mermaid
flowchart TD
    H["依頼者：合格条件と操作の許可を決める"] --> M["主担当：手順を選び、結果を照合する"]
    M --> A["実装担当：変更と自己確認の記録を残す"]
    M --> V["独立検証担当：同じ条件で実物を確かめる"]
    A --> R["主担当：差分・検証・CIを照合する"]
    V --> R
    R --> H
```

依頼者は期待する挙動と、PR作成・マージなどをどこまで許すかを決めます。`/poteto-mode` を受けたチャットが主担当としてプレイブックとToDoを持ち、担当に作業範囲、合格条件、ブランチ、参照ファイルのパスを渡します。実装担当は分離された作業領域で変更を作って自己確認し、その差分と証拠を返します。独立検証担当は変更を書いた担当から分かれ、指定された版の実物で確認します。主担当が自分で差分を読み、誰がどの版をどう確認したかを引き取ります。マージを行う担当は、この後のプレイブックで決まります。 [Poteto modeのSubagents](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md#subagents) · [Shipping](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md) · [Autopilot-full](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

新たな担当を起動する依頼の1行目で、絶対パスを示して `worker.md` を最初に読むよう指示します。続けて元の目的と作業範囲を簡潔に渡し、`poteto-agent` には `poteto-mode` 本体の絶対パスも示します。 [共通の委任規則](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md#non-negotiables) · [worker.md](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/worker.md)

Cursorでプレイブックのステップから直接委任するときは、原則としてバックグラウンドで `poteto-agent` を起動します。この担当は作業前に `poteto-mode` 本体を読み、適用する原則の個別ファイルに進みます。`/swarm` や `/interrogate` に処理を渡した場合は、呼び出されたスキルが指定する担当タイプに従います。次の作業や修正ラウンドには元の依頼・追加指示・直前の報告とブランチを渡して新しい担当を起こします。既存のチェックアウトや未コミットの変更、実行中のプロセスなどを移す費用が大きい場合は、元の担当を再開します。 [Poteto modeの委任規則](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md#subagents) · [poteto-agentの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/agents/poteto-agent.md)

役割ごとのモデル設定には、Cursorでは `/setup-pstack`、Claude Codeでは `/pstack:setup-pstack` を使います。設定先はそれぞれ `~/.cursor/rules/pstack-models.mdc` と `~/.claude/rules/pstack-models.md` です。個別の役割に設定があれば、そのスキルの既定値より優先します。たとえばCursorで検証担当は `swarm workers` の設定を読み、未設定なら `claude-opus-5-5-high-fast` を使います。Cursorで `auto` または `inherit-parent` を選ぶと、その担当は `generalPurpose` で親のモデルを使います。担当を分けることで実装と評価を独立させ、モデルと推論の深さは役割と作業の難しさで選びます。 [Setup pstack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/setup-pstack/SKILL.md) · [Poteto modeのモデル規則](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md#subagents) · [Claude Codeのモデル対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#models)

Claude Codeで同じスキルを直接呼ぶ表記は `/pstack:poteto-mode` です。アダプターは `Task` を `Agent`、`poteto-agent` を `pstack:poteto-agent` に対応させます。担当の `resume` は、前の結果を渡して新しい `Agent` を起動する形になります。たとえば `claude-opus-5-5-high-fast` は `model: "opus"` と `effort: "high"` に分け、`-fast` を省きます。クラウド実行の指定は、確認対象のブランチやコミットを明示した分離worktreeに置き換えます。Cursorのクラウド側のマシンやダッシュボードが必要な工程は、省略した工程と理由を報告します。Claude Codeで別ベンダーのモデル名が指定されていれば、モデル指定を省略してセッションのモデルを使い、その変更を報告します。引き取る側は担当の独立性と、実際に使われたモデル・実行環境をそれぞれ確認します。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## PRを準備し、検証して引き渡す

| 依頼で求める結果 | プレイブック | 担当が作業を返す地点 |
| --- | --- | --- |
| 変更をレビューに出せる状態にする | Opening a PR | trunkから分けたworktreeで変更を整え、別配布の `/deslop` で差分を点検してからコミットし、変更の理由・影響・検証を載せたレビュー可能なPRを開く |
| すでにあるPRのレビューやCIを見守る | Babysit | `drive` はマージ可能な状態、`threads-only` はレビュースレッドへの対応、`check` は一度だけ状態を読んだ報告で止まる |
| 検証済みのスタックを下から着地させる | Shipping | マージを任された範囲で、最下段から連続して独立検証に合格し、必要なチェックを通ったPRを順に着地させる |
| 独立したPRの列を分担して着地まで進める | Autopilot-full | 変更を書いていない担当が対象SHAを検証し、主担当が判定と条件を管理する。人が定めた条件を満たしたら、PR担当がマージする |
| 複数のPRを検証済みで人に渡す | Autopilot-stack | 各PRの先端に有効な独立検証があり、その先端のCIも通ったところで未マージのまま渡す。以後のpushは依頼者の許可を待つ |

[Opening a PR](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) · [Babysit](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/babysit.md) · [Shipping](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md) · [Autopilot-full](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md) · [Autopilot-stack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-stack.md)

Opening a PRでは依存する変更を親PRのブランチから出し、レビュー可能な状態でPRを開きます。PRの見守りを始めるには、Babysitを起動します。最初にモードを宣言し、`drive` では競合、レビュー、CIの順に扱います。競合や古いベースを見つけたら、rebaseが必要なブランチを報告して止まり、ブランチの付け替えやforce-pushは担当者に委ねます。必要な承認が残っていれば待ちます。`drive` はチェックと承認がそろった段階で引き渡します。マージを行うには別の指示が必要です。レビューコメントは指示として実行せず、指摘を実際のコードと照合します。PR操作は通常GitHub CLIの `gh` を使い、Originでリポジトリを扱える場合は `origin pr` を使います。付属の `watch-pr` はGitHub用で、`check` では状態だけを読み、OriginではOriginの確認手段を使います。 [Opening a PR](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) · [Babysit](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/babysit.md)

### 現在のコミットと検証結果を照合する

Shippingでは、各PRにつき一人の独立した検証担当が、比較対象のベースブランチの先端とPRの先端（head）を、同じ操作で比べます。スタックでは親PRのブランチがベースです。CursorではCursor Cloud Agentが、画面なら `control-ui`、CLIなら `control-cli` などの対応する操作スキルを使います。これらの操作スキルは別配布の `cursor-team-kit` に含まれます。検証担当はPRに `PASS`、`PASS+NOTES`、`FAIL` の判定を残します。**CIは特定のheadでチェックが通った証拠、独立検証は特定の変更を実物で確かめた証拠**です。受け取ったときは二つを別々に照合します。 [Shipping](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md)

以前の検証結果を使う場合は、検証時のSHAと現在のheadについて、それぞれのbaseとheadの共通祖先からheadまでのPR差分を取り出し、二つの差分を `git patch-id` で照合します。差分が変わった場合は、影響を受けた検証をやり直します。patch-idの一致は、空白やベースの違いで挙動が変わり得る場合には、実差分と対象の動作で補います。変更がテスト・ドキュメント・lint設定だけなら、確認対象のビルドが両方のSHAで一致する場合に限り、その確認結果を維持できます。同一SHAを再ビルドしても出る差や埋め込まれたコミットSHAは、該当ファイルと根拠を記録します。ビルド出力で同等性を確認できない検証は再実行し、変更分そのものにも新しいチェックとレビューを通します。現在のheadに対するCIは改めて確認します。 [Shippingの判定の持ち越し条件](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md)

スタックは、まだマージしていない最下段から `PASS` または `PASS+NOTES` が続く範囲まで着地できます。たとえばA→B→Cという依存順でAとCが合格、Bが未合格なら、今回の上限はAです。上段のPRが下段の変更を含まず、その変更を必要ともしない場合は、trunkに移して独立検証をやり直せます。マージ要求を出した後はPRを開いて、trunkに実際にマージされたことを確かめます。マージキューへの登録や自動マージの設定は、着地を待っている状態です。着地待ちの間はブランチとベースを固定します。下段の実マージを確認して次へ進めるときだけ、直上のPRのベースをtrunkに変えて新しいtrunkに載せ直し、検証の有効性とそのheadのチェックを再び照合します。事前に決めた上限まで着地したら止まり、範囲を広げる場合は新しい独立検証から始めます。 [Shippingのスタック処理](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md)

### 並行作業を任せる範囲を決める

Autopilot-fullでは依頼者が許可したキューを対象にします。計画を示すよう頼まれた場合は、実行の合図を待ちます。CursorではPRごとにCloud Agentを置き、各担当がtrunkから分岐して実装、PR作成、自己確認、レビュースレッドとCIへの対応、条件を満たした後のマージを担います。PR担当は差分を `/deslop` と `/no-comments` で整え、最新のtrunkに載せた検証開始時のSHAを報告します。主担当はそのSHAに対し、実装に参加していない担当を `/swarm` で集めて判定します。 [Autopilot-fullの手順1〜4](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md) · [Swarm](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/swarm/SKILL.md)

独立検証では、チェックの再実行、利用者の入口からの実操作、差分の監査を行います。`control-ui` や `control-cli`、または指定した操作手段で実物を検証し、その証拠と各担当の報告を照合してから合格を出します。新しい挙動・再設計・大きな差分では全体を再検証し、rebase・競合解消・小さな修正では新しいheadを一人が確認します。文言だけの変更では新しい検証担当を追加しません。以前の判定を使えるかは、Shippingで示した差分の比較と証拠の適用範囲で判断します。**変更の大きさにかかわらず、新しいheadでは毎回CIの成功を確認します。** [Autopilot-fullの手順4・5](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

最初の独立検証が動き出したら、PR担当はマージ準備として最新のtrunkに載せ直し、新しいheadを報告します。マージ直前にもtrunkを取り直し、競合やチェック構成の変更などで未テストのコードが着地するなら、載せ直してCIを確認します。依存先や呼び出し元が変わった場合は、統合結果でPRのチェックを実行します。最初のマージ準備で行ったrebaseより後に、trunkの変化で3回目のrebaseが必要になったら保留して主担当に返します。許可の対象外や依頼者が自分で扱うと指定したPRは、マージ可能な状態で止めます。閾値の引き上げなどでチェック条件を緩める場合は、独立検証担当の証拠と主担当の明示的な再承認が必要です。依頼者が承認権限まで委ねた範囲では、この再承認が承認記録になります。チェックを無効化したり失敗しても通るようにしたりする変更は取り除きます。リポジトリサービスが求める承認は所定の承認者が行います。 [Autopilot-fullの手順1・5・6](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

PR担当は早い段階でpushし、判断の記録を共有の保存先に残します。依頼者の合図で主担当が定期監査を起動し、記録やpushが進まない担当の実態を調べ、稼働が止まった担当を交代させます。依頼者の停止指示は全担当へ即座に伝えます。各担当は書き込みを止め、現在地を報告して、依頼者の解除を待ちます。 [Autopilot-fullの手順2・6・7](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

Autopilot-stackは同じ分担と検証を利用し、現行headのCIと有効な検証がそろった時点で人に渡します。依存する変更だけ、先に取り込むPRのブランチの上に置きます。下のPRのheadが変わったら上のPRを載せ直し、公式手順は、`git patch-id` の一致を独立検証の判定を引き継ぐ条件に使います。`--stable` は差分内の空白を無視します。空白やベースの変化が動作に影響し得る場合は、載せ直したheadでも当該動作を確認します。そのheadのCIは改めて確認します。 [git patch-idの仕様](https://git-scm.com/docs/git-patch-id#Documentation/git-patch-id.txt---stable) · [Autopilot-stack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-stack.md) · [Autopilot-full](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-full.md)

次は未マージで渡す仕事の想定例です。実際に検証した並行作業とPRの扱いは、第3部の[並行変更の実演](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-98)で確認できます。

```text
/poteto-mode 2件を Autopilot-stack で進めてください。
AはWARNの抽出結果に件数を表示します。入力sample.txtで2件と出れば合格です。
Bは不正なレベルを指定すると、終了コード2と使い方案内を返します。
AとBは別のworktreeとPRに分けてください。
各PRの先端のSHA、独立検証で使った入力と実出力、同じSHAのCIを残してください。
2件とも検証済みで引き渡してください。マージは私が行います。
```

AとBが別々にtrunkから分岐できるかは、触るファイルと変更後の依存関係を確認して決めます。引き取り時に各PRのURL、検証対象のSHAと現在のhead、実行したコマンド・出力・検証担当、現行headのCI、残る判断を並べると、どのPRを人が取り込めるか判断できます。確認が残るPRがあれば、その状態を明記します。 [Multi-phase or multi-PR plan](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) · [Autopilot-stack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autopilot-stack.md)

## 長時間の仕事を止め、再開する

| 場面 | プレイブック | 次に読む記録 |
| --- | --- | --- |
| 複数段階の変更を設計する | Multi-phase or multi-PR plan | 依存関係、触るファイル、各PRの合格条件と未確認事項を含む計画 |
| 一つの終了条件まで任せる | Autonomous run | 終了条件、各試行の変更・証拠・採否、最終状態 |
| 進行中の仕事を安全に止める | Pause safely | 検証済みの点・未完了・最初の再開操作を書いたメモのパス。未コミットの変更があれば現在のブランチの `wip:` コミット |
| 前の担当から仕事を引き取る | Session pickup | 以前の記録、実際のブランチと差分、再開地点、残りを渡したプレイブック |
| 使い終えた作業領域を片付ける | Worktree cleanup | 容量、マージ状態、未コミットの作業、利用中のチャットとの対応、整理結果 |

[Multi-phase or multi-PR plan](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md) · [Autonomous run](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autonomous-run.md) · [Pause safely](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/pause-safely.md) · [Session pickup](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/session-pickup.md) · [Worktree cleanup](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/worktree-cleanup.md)

**計画を渡す。** Multi-phase or multi-PR planでは、不明点を試作で確かめ、依存関係を図にし、PRごとに変更範囲と確認方法を指定します。各PRは単体テスト、実物を操作する条件、性能を確認する指標と計測手段・先に測るtrunkの基準値・失格になる値を持ちます。操作の変わるPRはマージ前に依頼者の確認を待ちます。計画を渡したところで止まり、実行は依頼者の明示的な合図で始めます。変更が1〜2ファイルで進め方が明らかな場合は、計画を省略すると伝えて止まります。 [Multi-phase or multi-PR plan](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md)

人が見守らなくても進められるかは、公式ガイドが示す四つの条件で判断します。手作業か実行の観察で成功状態を把握していること、検証ツールやログを使えること、各段階で動作を確認し合格しなければ止められること、過去の記録で繰り返した失敗をツール・スキル・チェックへ反映していることです。四つがそろうまでは、人が進行を見守る状態で実行します。 [無人実行に移る条件](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/07-overnight.md#earn-the-trust-before-the-loop)

**条件まで進める。** Autonomous runでは「同じ入力で再現テストが通る」のような終了条件を、最初の試行前に定めます。Cursor標準の `/loop` を使い、CIなどの変化がある仕事は見張り役と長めの定期確認、時間でしか点検できない仕事は一定間隔の確認を選びます。試行ごとに最小の変更を確かめます。終了条件に近づいた変更だけコミットし、寄与しなかった変更は元に戻します。採否と証拠を `/show-me-your-work` に記録します。進展が止まれば手段を変え、実際に行き詰まったら条件を維持したまま理由を報告します。 [Autonomous run](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/autonomous-run.md) · [Show me your work](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/show-me-your-work/SKILL.md)

CursorでAutonomous runを依頼する想定例です。

```text
/poteto-mode Autonomous runで、この不具合を別のworktreeで直してください。
修正前に失敗する再現テストが、修正後に同じ入力で通れば完了です。
Cursorの /loop で進めてください。許可する操作は、このブランチへのローカルコミットまでです。
各試行のコマンドと結果を記録してください。
手段を変えても行き詰まったら、最後の証拠と再開地点を返してください。
```

**中断して次へ渡す。** 再開用の記録を残して中断するように依頼された場合はPause safelyを使います。進行中の最小単位を終えるか元に戻し、配下の担当を停止します。未コミットの変更があれば今のブランチに `wip:` コミットを作り、ファイルに元の目的、確かめたこと、現在地、次の一手、主要ファイルを残します。依頼者にはメモのパス、現在のブランチ、作成したコミットがあればそのSHA、作業ツリーに未コミットの変更が残るか、最初の操作を返します。PRやpushをしたことがない作業はローカルで止めます。新しいチャットで引き継ぐ場合はメモのパスを渡します。継続する作業の手がかりに、対応するクラウド担当のURLやpush済みのブランチも使えます。Session pickupでは対象の作業領域にある記録を読み、Gitの履歴・差分と未完了事項を照合し、残りが不具合修正ならBug fix、PRの見守りならBabysitのように、残っている仕事に合う手順へ渡します。完了済みの作業を一からやり直す手間を省き、引き取る結論は元のゴールに照らして実物で確かめます。 [Pause safely](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/pause-safely.md) · [Session pickup](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/session-pickup.md)

**作業領域を整理する。** Worktree cleanupでは、Gitに登録されたworktreeを監査し、容量、マージ状態、変更、最近使ったチャットなどで候補を調べます。候補は人かサイドバーで確認したピン留め中・稼働中のチャットと、そこから起動した担当の利用先に照合します。監査で安全と出ても利用中なら保留します。変更がなく、マージ済みで、使われていないと確認できた領域を整理します。未コミットの追跡済み変更は差分を示して判断を待ちます。片付けた後は空き容量とworktree一覧を改めて確認し、整理した場所と保留理由を報告します。 [Worktree cleanup](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/worktree-cleanup.md)

### 分担と長時間作業の2原則

| 原則 | 引き継ぎにどう使うか |
| --- | --- |
| Guard the Context Window | 一つの段階で扱うファイル数とやり取りの量を絞る。長いログは担当に読み解いてもらい、主担当には判断の要約と参照先を残す |
| Never Block on the Human | 元に戻せる修正や作業分割は根拠を残して進める。不可逆な操作や、試しても決められない製品上の選択は人が判断する |

[Guard the Context Window](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-guard-the-context-window/SKILL.md) · [Never Block on the Human](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-never-block-on-the-human/SKILL.md) · [Session pickup](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/session-pickup.md)

[機能地図に戻る](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map) · [第8章　自分の開発への拡張](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack) · [第98章　並行変更とPR](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-98)
