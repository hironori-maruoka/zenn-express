---
title: "pstackの全体像 ── プレイブック・スキル・原則"
---

AIに「この不具合を直して」と頼んで差分が返ってきたとします。差分から変更内容は読めます。修正前に同じ症状を再現できたか、なぜその箇所を変えたのか、修正後に何を動かしたのかは、実行結果を見て初めて分かります。毎回そこまで指示しているなら、その進め方は再利用できます。

**pstackは、AIに開発を任せるときの手順・分担・確かめ方を、繰り返し使える形で備えたプラグインです。** Lauren Tan（poteto）が公開したもので、CursorとClaude Codeへの導入方法が公式に用意されています。本書は次の地図と同じ **v0.15.49** を基準にします。 [pstack公式README](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md)

![一通の依頼で働く三つの要素。プレイブック。仕事全体の順番を決める。スキル。各工程の進め方を定める。原則。途中の判断を支える。](/images/pstack-blueprint/illustrations/pstack-map.png)

章の内容をもとにした説明図。

プレイブックで仕事の順を決め、スキルで各工程を進め、原則で途中の判断をします。その進め方を繰り返し使い、成果は実行の証拠で確かめます。

## pstackの機能地図

[![pstack v0.15.49の機能地図。依頼から完了までの流れ、22のプレイブック、35の機能スキル、24の原則、導入・運用・拡張を示す図](/images/pstack-blueprint/feature-map.png)](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/)

[全体地図を開く](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/) · [原則24件の一覧から選ぶ](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/#principles)

*開発の手順と分担を使い回し、余分なコードを抑え、成果を実行の証拠で確かめる。*

:::details 機能地図の詳細をテキストで読む

**依頼から完了まで**

**目的・合格条件 → エージェントが /poteto-mode に沿って原則一覧を確認 → 手順を選んで作業リストに記録 → 必要なスキルを参照 → 実行証拠で判定**

- 既定にない・大規模・横断・無人の仕事は /figure-it-out へ。手順を設計し、実行・検証・判断記録まで行う。別件は new task で手順を選び直す。

**22のプレイブック**

- 仕事全体の順番を決める

**調査・診断  3**

- 読み取り調査・実行中の症状診断
- 採取済みトレースの分析

**開発・改善  7**

- 機能追加・不具合修正（検証後PR）・性能改善
- 指標を反復改善・挙動を保つ構造整理・試作
- 移行前に基準画像を固定し、移行前後・実装間の状態別差分ゼロを検証

**スキル開発  2**

- スキル作成・改訂／スキル・プロンプト変更のブラインド評価

**PR・出荷  5**

- PR作成・Babysit（check 状態／threads-only 指摘／drive 準備）・出荷
- 許可済みの独立PRを並行。パッチの独立検証・現行ヘッドのCI・必須承認後にマージ
- 課題を並行実装してPR作成・検証。依存時だけ積み、マージは人へ

**長時間・引き継ぎ  5**

- 自律実行・安全な中断・複数段階の計画
- 作業再開・worktreeと不要なiOSシミュレーター整理
- 複数段階の計画は依存関係・検証条件を渡す。実装は明示指示後。
- 反復ごとに実物で検証。前進分はコミット、未達は戻し全反復を記録。

**35の機能スキル**

**＋外部連携（コード整理1・操作2）**

- 工程から参照、またはコマンドで呼ぶ。自然文からの自動起動は /setup-pstack のみ。

**導入・依頼を整える  7**

- /poteto-mode　手順選択・進行
- /setup-pstack　モデル・推論量設定
- /poteto-help　入口と使い方を案内
- /in-your-own-words　目的を言い直す
- /sharpen　依頼の検証方法まで詰める
- /reframe　専門用語と類例で課題を再定義
- /figure-it-out　手順設計・実行・監査

**実装・履歴・進捗を理解する  6**

- /how　仕組みの解説
- /why　変更理由を記録から調査
- /teach　仕組みと理由を図解
- /recall　複数チャット・共有記録から経緯を復元
- /ketchup　このチャットの前回以降・要判断事項
- /ketchup-video　進捗を字幕動画に

**設計・並列試作・レビュー  5**

- /architect　利用側・型・構造を設計
- /arena　同一課題の複数案を比較・統合
- /swarm　並列分担・競作・混成を集約
- /interrogate　変更・設計の欠陥を実証
- /blast-radius　波及を調べ、安全前提を実証

**実装と文章を整える  6**

- /tdd　明示依頼／安価なローカルテストのあるバグ。失敗→修正→確認
- /typescript-best-practices　型の規律
- /no-comments　不要コメント削除、制約の型・テスト化を提案
- /unslop　AI文体を整理
- /bro　専門語を平易に言い換え
- /technical-writing　技術文書を整える

**実測・実動作・形式検証  6**

- /benchmark-checklist　測定値を吟味
- /statechart　形式モデル・証明を検査し図示
- /create-verification-skill　実動作検証を生成・試走
- /maintain-verification-skill　実動作を再確認し更新
- /create-formal-verification-skill　形式検証を作る
- /maintain-formal-verification-skill　再検証・ずれ判別
- 実コードの直接検証に使える検証器がなければ、生成入力でそのコードを試験する。
- 試験で確認した範囲を明示し、形式検証の保証と区別。

**運用や作業手順を改善  5**

- /automate-me　履歴から独自モード
- /reflect　教訓から既存スキルの改訂案
- /correct　再発防止を仕組みに反映
- /make-bot-ui　Bot操作画面を作る
- /show-me-your-work　判断記録・監査

**24の原則**

- 開始時に参照。原則名で軌道修正し、理由を報告。

**進め方  10**

- 最小変更・基礎設計・第一原理から再設計
- 前提検証・先に削る・読む負担を減らす
- 移行を段階検証し目標の設計へ収束・体験優先
- 代替案を比較・繰り返せる道具を作る

**設計  6**

- 対象を構造で表す・境界で検証・型で制約
- 再実行しても同じ結果・移行後に旧API廃止
- 共有状態をまず分離

**検証  5**

- 実動作で確認・根本原因を修正・小単位で検証
- 観測できる挙動をテスト・測定値の根拠を説明

**委任 2 ／ 仕組みの改善 1**

- 大量処理は委任し要点を戻す・可逆は自走、不可逆は確認
- 繰り返す教訓を仕組みに組み込む
- 原則は個別ファイルでも参照可。

**導入・呼び出し**

- Cursor　/add-plugin pstack。都度呼出し・継続カスタムモード。
- Claude Code　/plugin marketplace add cursor/plugins
- /plugin install pstack@cursor-plugins
- 未設定は既定モデル。/setup-pstack で役割別のモデル・推論量を調整。
- 不足する実動作・形式検証スキルは作成を提案。プロジェクトで保守。
- 設定後は新規チャットで /poteto-mode。Claude Codeは /pstack:poteto-mode。
- Claude Codeの手動呼出しは /pstack:…、内部は SKILL.md を読む。
- 非Claude枠は親モデルで実行。CursorのPR操作はCLIで代替。
- Claude Codeはクラウド分担を同じ実行環境内のGit worktreeに置き換える。専用VMやダッシュボードを要する工程は省略する。
- AutomationsやBugbotの起動は省略。既存Bugbot指摘はPRで処理。
- Claude Codeの第三者配布は自動更新が初期OFF。手動更新・有効化可。
- Agent Skills対応ツールでも定義を参照可。Codexには有志移植版。
- 並列委任・審査はトークン消費増。推論量・モデル・審査人数で調整。

**分担・検証・長時間作業**

- 主担当が結果責任。poteto-agent は同じ手順・原則を読んで実装等を分担。
- Comment Sicko はコード内コメントを審査。出荷検証は実装者以外。
- 実行・差分・判断の証拠を残す。未実行は未確認と報告。
- 実アプリ操作・合格証拠の機能マップを作り、実動作検証を再利用。
- 形式検証は性質を絞り、モデル検査、実コードの直接検証、証明などから手法を選ぶ。
- TLA+ 状態・最短反例（実装の反例はコードで再現）。Lean 4 v4.34.1 補題依存・証明木・警告。
- Cursorクラウドは担当別VM・ブランチ。ローカルは Git worktree。
- 未使用の統合済み・放棄確認済みを整理。固定／進行中・追跡済み未コミットは保留。
- Cursor Projectsは常設調整役が共通ルールを渡しクラウドへ委任。
- 監督下で自己検証と失敗時の停止を確認。無人時は終了・停止条件と権限を設定。
- /loop は開始済みの仕事をイベント・間隔で再確認。Automationsは定刻・イベントで起動。
- Shippingは依存PRの根元から連続合格分をマージ。旧判定外は再検証。
- /poteto-mode のPR状況確認はBabysitへ。競合・古いベースは報告して停止、マージは別手順。
- Babysitの同梱監視はGitHub向け。Originが解決するリポジトリはOrigin CLI。
- 競作・反証は複数モデル可。/arena は可能なら別ベンダーが独立採点。
- 判断TSVを対話と照合。別ベンダーのモデルが使える環境では独立監査。

**外部連携・自動化・拡張**

- pstackが参照する別配布3件は cursor-team-kit から。コミット前の差分整理は /deslop。
- 35＋1の「1」は /deslop。操作用 control-cli・control-ui で実動作検証を支える。
- Cursor標準　/loop 反復、/create-skill 作成、/autopilot PR監視。
- BabysitはBugbot指摘を検証し修正・根拠付き棄却・人へ確認。Plan Mode併用可。
- Bennyは初期未設定。対象リポジトリと同梱 FOR_AGENTS.md をCursorへ指定。
- 対象repoでpstackを有効化し共有スキル確認。Slack・課題管理・画面操作・機能マップを設定。
- 資材・設定をコミット。承認後にCursor Automationsを2本作成、スレッド試験後に有効化。
- ①は指定Slackの新規親投稿、②は同じ投稿か設定時に選んだ対応トリガーで起動。
- ①は分類・重複照合を行い、条件を満たす新規バグ・性能問題を起票してスレッドに返信。
- ②は元スレッドで指定の分類役からバグ・性能問題と判定された報告を実画面で再現する。
- 修正PR・コミットは再検証。着手・引受けが明示され、修正候補がなければ停止。
- 新規修正は小さく直せて、修正前後の証拠が揃う場合だけドラフトPR。
- /make-bot-ui はボタンでGrok Botを起動する画面を生成。
- Cursor AutomationsのWebhook経由。送信キーはローカルサーバーに保持。
- Tailscale内の端末で操作可。分担・反復・モデル・費用はホスト依存。
- /automate-me は履歴からpstack基盤の独自モードを作成・改訂しPR化。
- /reflect は承認後に既存スキルを改訂。/correct は再発防止を仕組みに。

:::

元の機能地図の分類に沿って、書籍向けに表現を整えています。図の各領域の要点は、以下の本文と表からも読めます。

地図の**上段**は依頼から完了までの流れです。人が目的と合格条件を渡すと、エージェントは `/poteto-mode` の定義に沿って原則一覧を確認し、選んだ手順を作業リストに記録します。必要な工程で関連するスキル定義を参照し、最後に実行結果を合格条件と照らします。大規模・横断的・無人で進める仕事や、該当する既定手順がない仕事では、`/figure-it-out` の定義に沿って手順を設計し、実行・検証を進めて判断の記録を残します。 [依頼の流れと手順の選択](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/02-poteto-mode.md) · [`/figure-it-out` の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/figure-it-out/SKILL.md)

**中央**の三列は、仕事の順序・工程で使う手段・判断基準です。**下段**は使う環境、担当の分け方、プロジェクトへの組み込み方です。中央の分類名は、固定版の機能を本書で仕事別に引けるように整理したものです。

| 地図の領域 | 何が分かるか | 本書の入口 |
| --- | --- | --- |
| 依頼から完了まで | 目的と合格条件を、作業リスト、実行、証拠へどうつなげるか | [依頼の入口](https://zenn.dev/h_m/books/pstack-blueprint/viewer/poteto-mode) |
| 22のプレイブック | 調査・診断、開発・改善、スキル開発、PR・出荷、長時間・引き継ぎの仕事をどの順序で進めるか | [個別項目の索引](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map#項目から引く)、[分担と引き渡し](https://zenn.dev/h_m/books/pstack-blueprint/viewer/delegation-and-handoff) |
| 35の機能スキル | 依頼を整え、調査し、設計・試作・レビューし、実装と文章を整え、実動作を検証し、運用を改善するための手段 | [個別項目の索引](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map#項目から引く)、[検証](https://zenn.dev/h_m/books/pstack-blueprint/viewer/verification) |
| 24の原則 | 方針をどう選び、どんな根拠で判断するか | [開発と改善](https://zenn.dev/h_m/books/pstack-blueprint/viewer/development)、[検証](https://zenn.dev/h_m/books/pstack-blueprint/viewer/verification)、[分担と引き渡し](https://zenn.dev/h_m/books/pstack-blueprint/viewer/delegation-and-handoff)、[拡張](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack) |
| 導入・呼び出し | Cursorは `/poteto-mode`、Claude Codeは `/pstack:poteto-mode` が入口。役割ごとのモデル設定に対応する | [Claude Codeで試す](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack#claude-codeで試す) |
| 分担・検証・長時間作業 | 主担当が成果を引き取り、調査や実装を委任する。実動作の確認と判断の記録が、担当をまたぐ作業を支える | [分担と引き渡し](https://zenn.dev/h_m/books/pstack-blueprint/viewer/delegation-and-handoff)、[検証](https://zenn.dev/h_m/books/pstack-blueprint/viewer/verification) |
| 外部連携・自動化・拡張 | 操作用の `cursor-team-kit` は別配布。Claude Codeでは利用可能な操作手段を用意する。自動化の条件もホストごとに異なる | [拡張](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack) |

個別の名前から探すときは[個別項目の索引](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map#項目から引く)を開いてください。

### プレイブックは、仕事全体の順序を決める

不具合修正なら、再現、原因調査、修正、同じ操作での再確認という順序があります。調査だけを依頼されたときの成果は、根拠を添えた回答です。試作なら、案を実際に比べて次の設計判断を下すことに価値があります。プレイブックは、こうした**仕事の種類ごとに異なる順序と到達点**を定義します。 [プレイブック一覧](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md#just-use-poteto-mode)

### スキルは、ある工程の進め方を定義する

たとえば `/tdd` は、安価に動かせるローカルテストがある不具合修正で、先に失敗するテストを書き、修正後に成功することを確かめる手順を示します。`/arena` は同じ課題から複数案を作り、比べて選ぶときの手段です。`/poteto-mode` 自体もスキルで、依頼を受け、プレイブックを選ぶ入口を担います。工程から参照されるスキルも、自分で直接指定できるスキルもあります。 [スキル一覧](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md#skills)

### 原則は、途中の判断を支える

「再試行しても同じ最終状態にする」という原則は、不具合修正、機能追加、復旧手順のどこでも判断に使えます。`/poteto-mode` には24原則の一覧があり、判断に使う原則は、対応する個別の定義を読んで適用します。適用した原則は、名前と、その原則が変えた判断を報告します。原則も個別のスキルファイルとして配布され、本書の地図では役割を見分けられるよう、24原則を35の機能スキルと別に数えます。 [原則の一覧と適用ルール](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md#principles)

## 一通の依頼から、何が起きるか

想定例として、図書の返却を扱います。次の文面には、利用者が確かめたい結果と、どこまで作業を任せるかを入れています。

> 返却画面で同じ貸出を返却し、完了後に再送すると、在庫が合計で2冊分増えます。返却が完了したあとに同じ貸出の要求を再送しても、在庫を再加算しないようにしてください。確認では、各応答を待って次の要求を送ります。
>
> 修正前後で同じ貸出Aを二度返し、在庫が修正前は10→11→12冊、修正後は10→11→11冊と変化することを確かめてください。修正後は続けて未返却の貸出Bを返し、Aをもう一度送っても、在庫が12冊のままでA・Bの更新が各1回であることを確かめてください。初期状態から貸出Bを一度返す通常返却も、10→11冊になることを確認してください。
>
> 各ケースの貸出IDと要求の受付回数が分かるログ、在庫の更新回数、各操作の直後に在庫を確認した画面を添えてください。作業はローカル検証までです。

この依頼を `/poteto-mode` に渡したとき、どこに三つの要素が現れるかを見てみます。以下は仕組みを説明するための想定です。実際のログは実践編で扱います。

1. **プレイブックで作業順をそろえる。** 主担当は原則一覧を確認し、不具合修正の手順を選んだ場合は作業リストに写します。返却画面で症状を自分で再現し、実行時の証拠から原因を絞ります。標準の手順はPR作成まで含みます。この例では「ローカル検証まで」を停止の指示として渡し、実行記録でその地点に止まったことを確認します。
2. **必要な工程でスキルを使う。** 同じ症状を捕まえられる小さなローカルテストを作れるなら、`/tdd` の手順で修正前に失敗させ、修正後に同じテストを再実行します。このテストに加え、主担当が修正後も元の返却画面で同じ操作を行い、再現に使った症状が消えたことを確かめます。画面で確かめられない場合は未確認です。
3. **原則を具体的な判断に結びつける。** `Make Operations Idempotent` は、再試行しても同じ最終状態になるよう設計する原則です。返却済みの貸出を再処理したときに再加算しない設計を選んだ場合は、その判断と原則名を報告します。貸出Aを返して再送し、Bを返してから再びAを送ります。在庫が10→11→11→12→12冊と変化し、最後のAも受付ログに残り、更新がA・Bとも1回なら、この順番で送る確認は合格です。初期状態からの通常返却も別に確認します。 [Make Operations Idempotent](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-make-operations-idempotent/SKILL.md)

標準手順では主担当が調査や実装を別の担当に委ね、進行と結果の検証を受け持ちます。本書の実践では追加の確認として、実装に関わっていない担当にも同じ画面で検証を依頼します。テストの出力と画面・更新ログの記録を照合すれば、人はどの操作と観測を根拠に成果を引き取るか判断できます。環境が変われば、選べる担当モデルや操作手段も変わります。 [不具合修正の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/bug-fix.md) · [検証の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md)

自分の仕事に当てはめるときは、調べる、直す、新しい機能を加える、案を選ぶ、といった目的から、欲しい結果を言葉にします。そのうえで、**何を頼むか、どこまで任せるか、何を見たら合格か**を一文ずつ書きます。

- 調査なら、根拠になるファイルと行。
- 不具合修正なら、同じ操作を修正前後で実行した結果。
- 機能追加なら、新しい操作と影響範囲の既存操作が通った実行結果。
- 試作なら、同じ条件で各案を動かした画面や計測値、共通の比較基準、観測結果を踏まえて案を選んだ理由。

ほかの仕事は[個別項目の索引](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map#項目から引く)に載っています。 [プレイブックの選び方](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/02-poteto-mode.md#what-happens-to-your-prompt) · [Prototypeの比較手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/prototype.md)

## pstackで何が変わるか

通常のエージェントにも、再現・原因調査・修正・確認を順に指示できます。pstackを使うと、仕事に共通する順序と分担、証拠の取り方を、定義済みの手順から始められます。人は、この仕事に固有の目的、許す変更、合格条件、止める地点に集中できます。手順が選ばれたかは作業リストや実行記録で、合格したかは実際の成果物で確認します。

プレイブックや停止条件はエージェントに渡す指示です。たとえばPRの作成を確実に防ぐには、ホストの権限で外部への書き込みを制限します。 [Claude Codeの指示と実行制御](https://code.claude.com/docs/en/best-practices#deterministic-and-non-deterministic-instructions)

同僚に一言で伝えるなら、**「pstackは、AIに開発を任せる手順・分担・判断・検証を再利用し、変更を必要な範囲に絞り、実行の証拠で成果を引き取れるようにする」**です。[帳票スキルの実演](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-96)では、同じ依頼に対してスキルの有無で結果がどう変わるかを測っています。

## 本体と実行環境の境界

地図の「外部連携（コード整理1・操作2）」は別配布の `cursor-team-kit` にあります。コード整理の1件が `/deslop` で、図の小さな「35＋1」の「1」に当たります。操作用の2件は `control-cli` と `control-ui` です。CursorがClaude Code向けに公開する `cursor-plugins` の配布一覧に `cursor-team-kit` は含まれません。この導入経路で同じ画面を検証する場合、Claude Codeで使える操作ツールを別に用意します。 [本体が参照する別配布の機能](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md#not-shipped-here) · [Claude Code向けの配布一覧](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/.claude-plugin/marketplace.json)

実行環境によって使える機能は変わります。Claude Codeでの入口は `/pstack:poteto-mode` です。作業リストには、そのセッションで `TodoWrite` が使えればそれを使い、使えなければ応答に一覧を載せて工程ごとに更新します。Cursor Automationsの起動など、Cursor専用の工程は省略されます。使える機能やモデルは[Claude Codeで試す](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack#claude-codeで試す)、プロジェクト固有の検証や自動化は[拡張の章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack)で扱います。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

次章では[依頼を作業に変える `/poteto-mode`](https://zenn.dev/h_m/books/pstack-blueprint/viewer/poteto-mode)を取り上げ、何を依頼文に書くと、成果と完了条件が伝わるかを見ます。

## 項目から引く

第2部の個別解説は次の一覧から開けます。各章に、使う場面、固定版の定義、実演で観察する点を載せています。

:::details プレイブック 22件
- [Investigation](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-9-investigation)
- [Runtime forensics](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-10-runtime-forensics)
- [Trace forensics](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-11-trace-forensics)
- [Feature](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-12-feature)
- [Bug fix](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-13-bug-fix)
- [Perf issue](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-14-perf-issue)
- [Hillclimb](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-15-hillclimb)
- [Refactoring](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-16-refactoring)
- [Prototype](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-17-prototype)
- [Visual parity](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-18-visual-parity)
- [Authoring a skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-19-authoring-a-skill)
- [Eval](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-20-eval)
- [Opening a PR](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-21-opening-a-pr)
- [Babysit](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-22-babysit)
- [Shipping](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-23-shipping)
- [Autopilot-full](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-24-autopilot-full)
- [Autopilot-stack](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-25-autopilot-stack)
- [Autonomous run](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-26-autonomous-run)
- [Pause safely](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-27-pause-safely)
- [Multi-phase plan](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-28-multi-phase-plan)
- [Session pickup](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-29-session-pickup)
- [Worktree cleanup](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-30-worktree-cleanup)
:::

:::details 機能スキル 35件
- [/poteto-mode](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-31-poteto-mode)
- [/setup-pstack](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-32-setup-pstack)
- [/poteto-help](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-33-poteto-help)
- [/in-your-own-words](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-34-in-your-own-words)
- [/sharpen](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-35-sharpen)
- [/reframe](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-36-reframe)
- [/figure-it-out](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-37-figure-it-out)
- [/how](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-38-how)
- [/why](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-39-why)
- [/teach](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-40-teach)
- [/recall](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-41-recall)
- [/ketchup](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-42-ketchup)
- [/ketchup-video](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-43-ketchup-video)
- [/architect](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-44-architect)
- [/arena](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-45-arena)
- [/swarm](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-46-swarm)
- [/interrogate](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-47-interrogate)
- [/blast-radius](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-48-blast-radius)
- [/tdd](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-49-tdd)
- [/typescript-best-practices](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-50-typescript-best-practices)
- [/no-comments](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-51-no-comments)
- [/unslop](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-52-unslop)
- [/bro](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-53-bro)
- [/technical-writing](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-54-technical-writing)
- [/benchmark-checklist](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-55-benchmark-checklist)
- [/statechart](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-56-statechart)
- [/create-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-57-create-verification-skill)
- [/maintain-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-58-maintain-verification-skill)
- [/create-formal-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-59-create-formal-verification-skill)
- [/maintain-formal-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-60-maintain-formal-verification-skill)
- [/automate-me](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-61-automate-me)
- [/reflect](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-62-reflect)
- [/correct](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-63-correct)
- [/make-bot-ui](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-64-make-bot-ui)
- [/show-me-your-work](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-65-show-me-your-work)
:::

:::details 原則 24件
- [laziness-protocol](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-66-laziness-protocol)
- [foundational-thinking](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-67-foundational-thinking)
- [redesign-from-first-principles](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-68-redesign-from-first-principles)
- [attack-the-premise](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-69-attack-the-premise)
- [subtract-before-you-add](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-70-subtract-before-you-add)
- [minimize-reader-load](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-71-minimize-reader-load)
- [outcome-oriented-execution](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-72-outcome-oriented-execution)
- [experience-first](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-73-experience-first)
- [exhaust-the-design-space](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-74-exhaust-the-design-space)
- [build-the-lever](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-75-build-the-lever)
- [model-the-domain](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-76-model-the-domain)
- [boundary-discipline](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-77-boundary-discipline)
- [type-system-discipline](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-78-type-system-discipline)
- [make-operations-idempotent](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-79-make-operations-idempotent)
- [migrate-callers-then-delete-legacy-apis](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-80-migrate-callers-then-delete-legacy-apis)
- [separate-before-serializing-shared-state](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-81-separate-before-serializing-shared-state)
- [prove-it-works](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-82-prove-it-works)
- [fix-root-causes](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-83-fix-root-causes)
- [sequence-verifiable-units](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-84-sequence-verifiable-units)
- [test-behavior-not-implementation](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-85-test-behavior-not-implementation)
- [explain-the-number](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-86-explain-the-number)
- [guard-the-context-window](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-87-guard-the-context-window)
- [never-block-on-the-human](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-88-never-block-on-the-human)
- [encode-lessons-in-structure](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-89-encode-lessons-in-structure)
:::
