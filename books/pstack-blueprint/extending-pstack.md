---
title: "自分の開発への拡張 ── 専用スキル・評価・自動化"
---

**機能地図**　「スキル開発」「運用や作業手順を改善」「仕組みの改善」「外部連携・自動化・拡張」

同じ検証を何度も依頼するようになったら、再現できる手順としてプロジェクトに残せます。同じ失敗が続くなら、原因を調べ、リポジトリの構造やチェックで再発を防げるか考えます。この章では、pstackの共通手順を使いながら、自分の開発に必要なスキルを増やし、改訂を評価し、繰り返す作業を起動するところまで扱います。 [拡張の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/09-make-it-yours.md)

![繰り返す仕事を専用スキルに育てる。繰り返す作業。帳票の条件を言葉にする。条件を検査。正常例と欠落例を使う。評価して育てる。スキル有無の出力を比較。](/images/pstack-blueprint/illustrations/extending-pstack.png)

章の内容をもとにした説明図。

## 繰り返す作業を専用スキルにする

| 手元で起きていること | 選ぶ手順 | 引き取るもの |
| --- | --- | --- |
| リポジトリ固有の作業手順を何度も説明する | Authoring a skill | 対象と起動条件、最短の手順、参照先を示す `SKILL.md` |
| 機能が使えることを毎回同じ操作で確かめたい | `/create-verification-skill`、`/maintain-verification-skill` | 機能マップ、機能ごとの操作手順・合格条件、実行証拠 |
| 定めた入力範囲や操作順のすべてで守るべき性質を確認したい | `/create-formal-verification-skill`、`/maintain-formal-verification-skill` | 対象の性質、確認範囲、実行可能な検証手順 |
| スキルの変更が依頼をうまく処理するか比べたい | Eval | 実行結果、同じ基準での採点、採用の判断 |

[Authoring a skill](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/authoring-a-skill.md) · [検証スキル作成](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-verification-skill/SKILL.md) · [検証スキル保守](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-verification-skill/SKILL.md) · [形式検証スキル作成](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-formal-verification-skill/SKILL.md) · [形式検証スキル保守](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-formal-verification-skill/SKILL.md) · [Eval](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/eval.md)

Authoring a skillとEvalはどちらも `/poteto-mode` に仕事を渡して選ぶプレイブックです。次は、プロジェクト固有の作業を文章に残す想定例です。 [Poteto modeのプレイブック選択](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md#playbooks)

```text
/poteto-mode Authoring a skillで、このリポジトリのCLI変更レビューをスキルにしてください。
差分から利用者に伝えるべき変更を拾い、READMEの使用例と該当テストを照合します。
不一致を見つけたら、差分と文書・テストの参照箇所を返す手順をSKILL.mdに残してください。
```

Authoring a skillはCursor標準の `create-skill` を使います。`SKILL.md` の先頭にある設定欄で `name` と `description` を確認し、参照ファイルや他スキルへの参照が解決するかを調べます。構造や挙動を確かめられる変更ならテストケースを使い、文体など主観的な変更なら人が読んで確かめます。判断を変える文だけを残し、型・README・設定に定義があれば参照先を添えます。最後にOpening a PRを進めます。Cursorではコミット前に別配布の `cursor-team-kit` に含まれる `/deslop` で差分を確かめ、worktreeで変更をコミットして、レビューを受け付ける状態のPRを開きます。作ったスキルの概要、主な設計判断、実行した検証と結果、PRへのリンクを返します。 [Authoring a skill](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/authoring-a-skill.md) · [Opening a PR](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md)

Claude Codeでは公式の作成手順に沿い、プロジェクト用は `.claude/skills/<name>/SKILL.md` に用意し、`/<name>` で呼び出して確認できます。ここでは同じ検証項目を使います。Claude Codeからpstackを呼ぶ入口は `/pstack:poteto-mode` です。 [Claude Codeのスキル作成](https://code.claude.com/docs/en/skills#create-your-first-skill) · [パスの対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#paths)

CLIの挙動を毎回実行して確かめるなら、実操作用の `/create-verification-skill` で手順を残します。たとえば `report sample.json` を実行し、標準出力に `warnings: 2`、終了コードが `0` なら合格とする想定です。入力、コマンド、標準出力・標準エラー、終了コード、提出する実行ログを次の担当が確認できるようにします。初期の機能マップは代表的な3〜5機能から始めます。READMEを索引にして、機能ごとに利用者から見た到達経路、検証ツールでの操作、観察できる合格状態を記録します。作成した手順で一機能の起動から稼働確認、操作、片付けまで進め、片付けた後に証拠を開けることを確かめてから引き渡します。次回は、生成されたプロジェクト用スキル（たとえば `/verify-library-return`）を指定して実操作を依頼できます。コマンド名や引数が変わったら、作成時の説明を読み続けるだけでは不一致が分かりません。

保守では、読み取り専任の担当が機能ごとにコードを確認して操作手順を提案し、主担当が現在の環境で全機能の操作を少なくとも一度ずつ試します。操作を始める前、独立した実行環境を使うたび、操作に失敗した直後に稼働状態を確かめます。稼働確認で画面の異常を検出できない場合は、既知の状態へ戻すか起動し直してから操作します。検証スキルの起動方法に従い、セッションごとに立ち上げるCLIと、複数の操作で共有するサーバーや画面を使い分けます。各操作で不要になったプロセスや一時データを除き、共有する環境は再確認を含む最後の操作が済んでから停止します。片付けるたびに、指定した場所で証拠を開けることを確かめます。稼働確認が手順や操作環境のずれで失敗した場合は、検証側のずれを直し、影響を受けた部分だけを再起動して一度再試行します。そこで稼働を回復できなければ `blocked` とします。製品の挙動が壊れていれば証拠を添えて報告します。

到達できなかった機能は、試した経路と認証などの具体的な前提を確認できたときに `verified-unreachable` と記録します。その機能は未到達として確認範囲に含め、操作が通った機能とは分けて報告します。前提を特定できず確認範囲が欠ける場合は `blocked` と理由を報告します。検証手順、機能マップ、操作環境にずれや不足があれば直し、変更した箇所を再操作します。確認を終え、実証した修正を渡せる場合は `changed` として1件のPRにまとめます。全機能のコードと実操作を確認でき、出すべき変更がなければ `clean` として確認範囲を返します。確認範囲を埋められない場合や実証済みの修正を渡せない場合は `blocked` と理由を報告します。`clean` と `blocked` は報告で終了します。検証スキルの作成と保守の進め方は[第6章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/verification)、検証スキルの作成と更新を行う実演は[第93章　通知の再送を検証する](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-93)です。 [実操作による検証の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md) · [作成した手順の実証](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-verification-skill/SKILL.md) · [検証スキル保守](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-verification-skill/SKILL.md)

形式検証の例なら「一件の貸出を最大二つの要求が返却しても、在庫の更新は一度以下」のように守りたい性質と確認の範囲を指定します。引き取るのは前提、対象のコードとコミット、使った検証器と再実行コマンド、探索の境界、結果、違反があった場合の反例です。保守では、まず現行コードに対して既存の検証を変更せず一度実行し、結果を記録します。合否の判断は同期後の結果で行います。最後に同期したコミットから現行版までの変更を読み、モデルや検証用の実行環境が現行コードを表しているか照合します。ずれを直してから検証を再実行し、結果がどこまで当てはまるかを確かめます。保守で更新するのは検証側です。検証する性質を変えるのは、製品の仕様が意図的に変わった根拠がある場合です。新設時は、性質を故意に破る作業用の変更を検出した記録と、その変更を取り除いた現行版の検証結果を残します。保守で再実行して合格した場合も、同じ方法で違反を検出できることを確認して作業用の変更を除きます。不合格の場合は反例の手順を実コードに照合し、実行できない反例ならモデルや検証手順のずれを直します。実コードでも起こる反例なら、合格にするための性質の緩和や製品コードの修正に進まず、不具合として報告し、反例の操作順、導入したコミット、利用者への影響を添えます。製品コードの修正は別途依頼された場合に扱います。結果は、前回の同期以降のコード変更が検証の記述に影響せず再実行に合格した場合は `in sync`、検証側を現行コードに合わせ直して合格した場合は `updated`、現行コードが性質に違反するなら `bug`、同期・実行ができなければ `blocked` と報告します。検証側を更新して実際の違反が見つかった場合は、更新と `bug` の両方を伝えます。検証スキルには対象コード、前提、探索の境界と対象外、再実行コマンドを残します。現行コードとの一致を確かめた時点で同期コミットを更新し、更新したスキルに沿って次の担当と同じ手順をもう一度実行します。同期や実行ができなければ `blocked` と理由を報告し、従来の同期コミットを据え置きます。 [形式検証の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) · [形式検証の保守](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-formal-verification-skill/SKILL.md)

## スキルを評価して改善する

### 書き換えた効果をブラインドで確かめる

Evalでは変更の前後に同じ作業を頼み、成果を共通の基準で採点します。たとえばCLI検証のスキルを改訂したなら、候補を作る担当に渡す依頼は「このCLIの出力の変更を確認してください」です。判定役にだけ渡す基準には、出力・終了コードを確認したか、同じ入力で再現できるか、証拠の参照先が合っているかを入れます。この例は評価の組み立て方を示す想定です。 [Evalでのブラインド評価](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/eval.md) · [拡張の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/09-make-it-yours.md#test-a-skill-change-blind)

依頼者からは「`/poteto-mode` Evalで、このスキルの改訂前後を、同じ依頼でブラインド評価してください」と伝えられます。候補担当が受け取るのは、この節の冒頭で示したCLIの確認依頼です。 [拡張の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/09-make-it-yours.md#test-a-skill-change-blind)

1. 測りたい挙動を決め、判定役向けの具体的な基準を3〜6項目にします。候補担当が見るディレクトリ、ファイル、依頼から、評価中だと分かる語や他の候補の存在を伏せます。
2. それぞれの独立した作業領域に対象のスキルを配置し、候補担当に同じ自然な依頼を並行して渡します。候補はArenaの候補選定に従って異なるモデルで起動します。依頼は、スキル名や利用ファイルの申告を促さず、求める成果を示します。
3. Cursorでは、Arenaの判定担当の選び方に従い、主担当とは別ベンダーのモデルを一人選びます。Fableはこの選定でClaudeと同じベンダーとして扱います。判定役には評価基準と中立なラベルを付けた出力を渡し、どの版・モデルの出力かを伏せます。一度に両方の出力を同じ尺度で採点します。
4. 主担当はすべての成果物を読み、対象作業の実行履歴から参照されたファイルを確かめ、実装や成果の形と合わせて手順を追います。判定役と結論が違う場合は、基準の曖昧さや偏りを調べます。比較した版、評価基準、各候補の観察と根拠、判定役の採点、主担当の結論と採用の推奨を返します。

主担当のモデルが分からなければ、プールから実行できるモデルを選び、別ベンダーかは未確認と記録します。Claude Codeでは候補担当と判定役のどちらも、非Claudeモデルの指定がセッションのモデルに置き換わります。候補ごとに実際に使ったモデルを記録します。同じモデルで動いた組は同一モデル内の比較として扱い、実行モデルを確認できなければ、その点を未確認と報告します。別ベンダーの担当を確保できない場合は、その条件での独立判定を省略したことを報告します。 [Arenaの判定役](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md#phase-c-cross-judge) · [Claude Codeのモデル対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#models)

改訂そのものの効果を判断したい場合は、追加で、各モデルについて同じ入力と初期状態から改訂前後の両版を試します。各版に異なるモデルを一つずつ使った場合に得られるのは、版とモデルの組み合わせの比較です。 [Claude Codeのスキル評価](https://code.claude.com/docs/en/skills#evaluate-and-iterate-on-a-skill)

[Evalの手順と評価条件](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/eval.md) · [Arena](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md)

### 一度の学び、再発、作業の好みに応じて変える

| 呼び出し | 選ぶ場面 | 変更と引き渡し |
| --- | --- | --- |
| `/reflect` | 直前の作業で、既存のスキルを改善できる指摘が見つかった | その会話の履歴を調べ、採用候補・却下・構造化する候補を提示。人の承認後にユーザーまたはプロジェクト側のスキルを更新 |
| `/correct` | 同じ種類のミスがリポジトリで繰り返される | 過去のコミット・差し戻し・レビューなどから2回以上起きた失敗を集め、再発を防ぐ仕組みを変更 |
| `/automate-me` | 分担や検証、説明に関する自分の方針を、複数の仕事に適用したい | 今の作業領域の履歴と本人への質問を使い、個人用の `-mode` スキルを作成・更新してPRで確認 |

[Reflect](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reflect/SKILL.md) · [Correct](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/correct/SKILL.md) · [Automate me](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/automate-me/SKILL.md)

`/reflect` では、半年後にも通用し、次の判断を変え、今回使ったスキルで扱える知見を残します。実際に使ったスキルの定義を読み、すでに記載のある指示は除きます。発動すべきスキルが選ばれなかった場合は説明欄を直す案を出し、スクリプトやチェックで強制できるものは後続の候補にします。承認を求める前に、元のスキルの場所と改訂先を示します。プロジェクトや個人用のスキルは承認された改訂先で更新します。プラグインのキャッシュにあるスキルは、承認後にワークスペースかユーザーのスキル置き場へフォルダーごと複製し、そのコピーを改訂します。このスキルが依頼者に返すのはローカルの変更までです。Claude Codeでプラグインの定義を呼ぶ場合は `/pstack:<name>`、`.claude/skills/` または `~/.claude/skills/` に置いた改訂版を使う場合は `/<name>` を指定します。同名なら組織の管理下にあるスキル、個人用、プロジェクト用の順で優先されます。プロジェクトの改訂版を個別に試す場合は、他と重ならない名前で用意します。 [Reflectの選別・承認・保存](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reflect/SKILL.md) · [Claude Codeの同名スキル](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name)

**Encode Lessons in Structure** は、繰り返す注意を型・設定・実行時チェック・スクリプトで再現できる形にする原則です。`/correct` では、同じ種類の失敗に対し、設計で誤った経路をなくせるか、型やlintで止められるか、振る舞いのテストが検出できるかの順に調べます。判断が必要な部分には、指示と失敗例を残します。新しく作ったチェックが実際の過去の失敗を検出し、同じコマンドを開発環境とCIで実行して結果を確認します。防いだ失敗の種類ごとにコミットし、規則を何で守るかはエージェント向け指示に記録します。 [Encode Lessons in Structure](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-encode-lessons-in-structure/SKILL.md) · [Correctの修正順と実証](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/correct/SKILL.md)

`/automate-me` は、今の作業領域の履歴を読み、複数の時期で繰り返す好みを調べます。本人への質問で確かめて、Cursor標準の `create-skill` と `/unslop` で `-mode` を下書きします。このモードは、本人の方針に沿ってpstackのスキルやプレイブックを選ぶ入口です。`poteto-mode` と並べて使えます。既存のモードを更新するときは前回更新以後の履歴を取り上げ、本人が変えていない規則を残します。対象者の名前や呼び出しを条件にし、通常は明示的な呼び出しで使います。本人が案を読み、働き方に合うか確かめてから、worktreeでコミットしPRを開きます。作業が一つの場面だけなら、専用スキルの作成を選べます。Claude Codeで同じ個人モードを作る場合は、履歴と本人への確認を終えたあと、公式の作成手順で `.claude/skills/<name>-mode/SKILL.md` を用意し、`/<name>-mode` で開いて確認します。 [個人モードとpstack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md#make-it-yours) · [Automate meの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/automate-me/SKILL.md) · [個人モードのガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/09-make-it-yours.md#generate-your-own-mode-with-automate-me) · [Claude Codeのスキル作成](https://code.claude.com/docs/en/skills#create-your-first-skill)

### 判断の記録を次の改善に使う

長時間・無人・多段階の仕事を後から読み返す場合は、依頼の最初に `/show-me-your-work` を指定します。進行中の判断と検証を追記型のTSVに残します。一行に時刻、工程、判断、理由、証拠の所在、結果を残します。通常は作業場所の `decisions.tsv` に置き、同じ場所で複数の仕事を進める場合は `.audit/<作業名>.tsv` を使います。ログは通常ローカルに置き、PRのレビュー担当が作業を引き取る判断に必要な場合だけコミットします。証拠は長い説明を貼る代わりに、出力のファイル、コミット、PR、スクリーンショットなどを指します。過去の判断を訂正するときは新しい行を足します。新しいチャットや交代担当が既存の記録に書き始めるときは `start` 行を足します。同じチャットが追記を再開するときも末尾を読み、別の実行の `start` が入っていれば、自分の `start` を改めて足します。その行に担当の実行IDと、前に別の実行が書いた行の時刻範囲を残します。 [Show me your workの記録形式](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/show-me-your-work/SKILL.md)

終わりに主担当が現在の実行履歴と、今回の実行が書いた区間を突き合わせ、その区間の判断と参照先が実行結果を支えているか確かめます。別ベンダーのモデルを使える環境では、独立担当が証拠の弱い判断や飛ばした検証を監査します。返却時の `Attention` 欄には使用モデルと注目すべき箇所が並びます。別ベンダーの監査ができなかった場合はその工程の省略を明記し、実際に行った確認と使用したモデルを記録します。 [Show me your workの監査](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/show-me-your-work/SKILL.md#cross-model-review-of-the-trail) · [Claude Codeのモデル対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#models)

## 外部連携と自動化を選ぶ

| 使いたいもの | 所属と前提 | 何ができるか |
| --- | --- | --- |
| `/deslop`、`control-cli`、`control-ui` | 別配布の `cursor-team-kit` | コミット前の差分を整える。CLI・TUIや画面を実際に操作し、確認結果を残す |
| `/create-skill`、`/loop`、`/autopilot`、Plan Mode | Cursor標準 | スキルの作成、同じセッションでの指示やスキルの反復、クラウド担当によるPRのマージ準備、計画。pstackで状態確認だけを頼む場合はBabysitの `check` を使う |
| Cursor Projects、Cloud Agents、Bugbot | Cursorの分担・PR支援 | 常設の調整役による分担、クラウド実行、PRの指摘。Babysitは指摘をコードに照らす |
| Cursor AutomationsとBenny | Cursorの定刻・イベント起動と、Cursor版pstack同梱の未設定の自動化パック | 指定のSlack報告を分類し、不具合・性能問題と判定された報告を実画面で再現する |
| `/make-bot-ui` | pstackのスキル。Grok BotのWebhookルーチンとローカルサーバーが前提 | 小さな画面からボタンでJSONを送って対象のボットを起動する |

[pstack READMEのツールと前提](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md#not-shipped-here) · [CursorのProjectsの説明](https://cursor.com/help/ai-features/projects) · [CursorのAutopilot](https://cursor.com/docs/subagents#put-a-pr-on-autopilot-with-autopilot) · [長時間作業とProjects・Automations](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/07-overnight.md) · [Babysit](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/babysit.md) · [Benny](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/README.md) · [Make bot UI](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/make-bot-ui/SKILL.md)

Cursor標準の `/loop` は同じセッションで指示やスキルを繰り返します。pstackでは、すでに始めた仕事の再確認や、合格条件を満たすまでの作業に使います。定刻や外部からのイベントで仕事そのものを始める場合は、Cursor Automationsで起動する条件を設定します。両方で使うモデルや費用は、実行環境と契約で確かめます。Claude Codeでpstackのスキルを直接呼ぶ表記は `/pstack:<スキル名>` です。Cursor Automationsなど固有機能に依存する工程は、アダプターに従い省略箇所と理由を報告します。クラウド指定をworktreeに対応させる場合などは[第7章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/delegation-and-handoff)、最初に確認する設定は[Claude Codeで試す](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack#claude-codeで試す)にあります。 [長時間作業のガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/07-overnight.md) · [Cursor標準の `/loop`](https://cursor.com/changelog/shared-canvases#loop-skill) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

### Slackの報告から再現までをつなぐBenny

BennyはCursor用のpstackに同梱される自動化パックです。固定版のClaude Code用の配布には自動化パックが含まれません。設定済みの自動化が運用手順をファイルから直接読み、Bennyの各手順はスラッシュコマンド一覧の対象外です。導入は、pstackに同梱の `automations/benny/FOR_AGENTS.md` と対象リポジトリをCursorに示すところから始まります。資材を `.cursor/automations/benny/` に配置し、プロジェクト設定でpstackを有効にします。対象リポジトリから新しいエージェントを起動し、共有スキルをプロジェクト設定で読み込めるか確かめます。利用者側の設定はコピーする資材の外へ置きます。Slackの起動元チャンネルID、再現側が信頼する分類担当のSlackユーザーID、対象リポジトリと既定ブランチ、課題管理に使う連携、実画面を動かすスキルと機能マップを明示します。担当ごとのモデルと、待機・再現・修正に使う予算も決めます。別の担当先へ案内する運用では、対象機能、コードの経路、エラーの特徴から案内先を引く任意の振り分けマップを設定します。担当へのメンションは既定で無効です。執筆時点のCursor標準のSlackトリガーでは、Cursorに接続済みの公開チャンネルを起動元に指定します。必須値が決まらない場合や、依存スキル・連携が足りない場合はそこで止めます。操作能力が足りなければ再現側を無効のままにします。 [Bennyのセットアップ](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/README.md) · [Claude Code用の配布範囲](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/harness/pstack/README.md) · [設定と有効化の条件](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/setup-benny/SKILL.md) · [CursorのSlackトリガー](https://cursor.com/docs/cloud-agent/automations#slack-triggers)

ツールの権限も確かめます。分類担当には元スレッドの読み取り・返信、添付がある場合はファイル取得、課題トラッカーの検索・読み取り・作成・更新が必要です。新規起票を行うには、返信が届かない場合に起票を取り消すか、閉じるか、削除できる機能も必要です。再現担当には元スレッドの読み取り・返信、履歴を含むリポジトリの読み取り、関連チケットの参照、ドラフトPRの作成、設定した実画面操作のスキルが必要です。操作スキルで起動、機能マップの状態への移動と操作、値を変えずに状態を読むこと、画像の採取、録画の開始と停止、プロセスと一時データの片付けまで行えることを確かめます。 [操作スキルの要件](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/setup-benny/SKILL.md#6-verify-the-control-adapter) · [連携に必要な権限](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/setup-benny/SKILL.md#4-check-integration-capabilities)

自動化の新規作成や更新は本人の明示的な指示を受けて行います。Slack起動ではリポジトリ未指定が既定になることがあるため、Bennyでは各自動化のエディターで実行先のリポジトリとブランチを指定します。そのブランチに `.cursor/settings.json`、自動化の資材、参照する秘密なしの設定がコミット済みであることを確認します。新規作成ではCursor標準の `/automate` が草案の承認とエディターへの引き渡しの前にこの確認を行い、1件ずつレビューを進めます。既存の設定は本人が各自動化のエディターで更新します。各自動化の指示には、実行先にある対応手順の相対パスを指定します。試験前にもコミットと参照先を照合し、試験時の実行ログでは対応する手順を開けたか確認します。不足していれば試験と有効化を保留します。資材や設定のコミットは依頼者の指示を受けて行います。 [Bennyの新規作成と既存の更新](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/setup-benny/SKILL.md#7-prepare-the-live-automations) · [Cursor Automationsのリポジトリ設定](https://cursor.com/docs/cloud-agent/automations#repositories)

再現側を有効にする前には、自動化が実際に使う実行環境と権限で、操作スキルの無害な通し試験を行います。対象アプリが起動したことを識別し、機能マップに沿ってその機能へ移動し、使い捨てのテスト状態を操作します。結果の読み取り、画像と短い録画の採取、片付けまで実行し、原典の9項目すべてが通り、元チャンネルへの投稿が発生しないことを確かめます。 [操作スキルの通し試験](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/reproduce-and-fix-issues/references/control-adapter.md#setup-check)

Slackの連携は、本番で有効にする前に試験チャンネルか無害な報告を使って確認します。分類は元スレッドに所定のマーカー付きで一度だけ返信し、再現側は指定された分類担当からの判定を受け取ります。二つの処理が元のスレッドを保持し、元チャンネルに新しい親投稿が出ず、委任先にSlackの書き込みを渡さないことを確かめます。親投稿の削除、識別情報の欠落、事前確認の失敗で元スレッドを検証できなければ、投稿も起票も発生しないことを確かめます。Slackの7項目すべてが通ったら分類側を有効にします。再現側を有効にするには、これに加え、操作スキルの9項目の通し試験も通過している必要があります。新規起動を止める場合はCursor Automationsで対象の自動化をオフにします。 [スレッド試験の7項目](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/setup-benny/SKILL.md#8-test-thread-safety) · [Cursor Automationsの管理](https://cursor.com/docs/cloud-agent/automations#access)

元スレッドへ返信したら同じスレッドを開いて、指定した親投稿の配下に返信があることを確かめます。確認できない場合も、元チャンネルの親投稿や別のチャンネルへの送信に切り替えません。

1. 分類担当は指定されたチャンネルの新規の親投稿から起動し、元のスレッドの添付や履歴を読みます。原因がありそうな層を調べ、不具合、性能問題、機能要望、質問・フィードバック、別の担当先への振り分けのいずれかに分類します。不具合か機能要望かが曖昧なら起票の対象から外し、`other` と判定します。区別に必要な情報が欠けていれば、質問を一つ添える準備をします。原因調査で確認した情報が設定済みの振り分けマップに一致すれば、行き先を判定結果に含めます。マップがないか一致しなければ、担当先は不明とします。

   続けて課題トラッカーで重複を確認します。今回の元スレッドのパーマリンクが既存チケットに登録済みか、元スレッドに今回の報告への判定返信がすでにあれば、再投稿・再起票を省きます。確実な重複は既存チケットへ元スレッドへのリンクと今回の追加情報を載せます。重複の可能性が残る場合や修正済みと確認できた場合は新規起票を見送ります。現在も起きているか修正を確認できていない、明確な新規の不具合・性能問題は、元投稿とパーマリンク、起票先を確認してから起票します。チケットの作成・更新の直前と、判定の返信直前には元の親投稿を再確認します。

   重複の確認と起票の判断を終え、元の親投稿を開いて内容を確認してから、分類結果を元スレッドに一度だけ返信します。返信の末尾に設定済みのマーカーを一つ付けます。既定では不具合が `[benny:bug]`、性能問題が `[benny:performance]`、ほかの分類が `[benny:other]` です。不具合や性能問題に関連チケットがある場合は、マーカーと同じ行に `tracker=` に続けてURLを添えられます。この実行で起票した後に返信を確認できなければ、連携先の取り消し・クローズ・削除の手段を使い、チケットを開いて、その状態になったことを確認します。取り消したことを確かめられなければ、実行結果にその失敗を記録します。
2. 再現担当は同じ投稿か設定時に選んだ対応トリガーから起動します。元スレッドで指定の分類担当による返信を待ち、設定された `bug` または `performance` のマーカーが一つだけあれば先へ進みます。`other`、信頼できない返信、マーカーの競合や欠落、時間切れでは停止します。

   既存修正の検証でも新規の再現でも、実画面を動かす前に、報告の経路に対応する機能マップの節を読み、設定された操作スキルに必要な七つの能力があることを確認します。該当する節や操作スキルがない場合、または必要な能力が足りない場合は `Blocked` として止めます。

   開始前に同じスレッドを読み直します。元スレッド、課題トラッカー、リポジトリの履歴、PR検索から修正候補を探し、報告の症状を直すと見込めるオープン中またはマージ済みのPR、あるいはマージ済みの修正コミットがあれば既存修正の検証に進みます。オープン中のPRはそのベースブランチを基準版にします。マージ済みの修正は、旧挙動を表しビルドできる修正直前のリビジョンを使います。分離した作業領域で基準版・修正版のリビジョン、修正元のPRまたはコミットのURL、共通のビルド条件・環境・データを記録します。その条件で実画面の経路を各版で二度たどり、基準版・修正版の両方で録画と画像を残し、同じ状態項目の値を照合します。

   - **修正確認済み**　基準版では二度とも症状が現れ、修正版では二度とも症状が消え、期待どおりの状態になる。
   - **再現済み・未修正**　基準版で二度とも症状が現れ、修正版でも症状が現れる。
   - **判定不能**　修正確認済みと再現済み・未修正のどちらにも判定できない場合。たとえば、基準版で二度の再現が成立しない、修正版を起動できない、証拠で症状を区別できない、または元の症状が消えても期待状態を二度確認できない場合。どこを確かめられなかったかを記録する。

   結果は運用スレッドか実行結果に残します。元スレッドへ返信する前には親投稿を再確認します。修正確認済みの場合は、前後の結果と成果物へのリンクを一度返信します。再現済み・未修正の場合も、再現をまだ報告していなければ元スレッドに一度だけ報告できます。判定不能の場合、元スレッドへの返答は直接の質問を受けた場合に限ります。いずれも既存の修正を編集せず、結果と証拠の返却で終了します。この分岐で新しい修正やPRの作成は行いません。人が修正を引き受けた場合、具体的な実装計画を示した場合、別のエージェントに実装・修正・PR作成を依頼した場合も、検証できる修正の成果物がなければ止めます。調査や再現だけの依頼は証拠の収集として扱います。

3. 検証できる既存修正も、人が着手したことによる停止条件もなければ、新規の再現に進みます。再現では、操作前に安定した画面上の目印を使い、対象のアプリ、作業領域、アカウント、データと機能の状態を照合します。正常な最終状態と違う症状を実画面で観察し、状態を戻して同じ症状をもう一度確かめます。録画と異常な最終状態の画像に加え、正確な操作順と観測した状態のメモを残し、可能なら読み取り専用で状態値を照合します。読み取り専任の担当が画像や録画から異常を確認できた場合に、再現済みとします。画像や録画で正常時との差を確認できなければ証拠を採り直します。予算内に症状が現れなかった場合や、予算内に症状を示す証拠を得られなかった場合は `Could not reproduce` とします。`Blocked` と `Could not reproduce` の場合は、理由を運用スレッドか実行結果に記録し、元スレッドへの投稿は行いません。再現を確認できたら、詳しい証拠を運用スレッドか実行結果に残し、元スレッドの親投稿を確認したうえで短い要点を一度だけ返信します。運用スレッドがあれば、証拠をたどれるようそのリンクを添えます。
4. 再現を報告したら設定された期間は異議を待ちます。前提や結果の解釈が誤っていたと分かれば再現を一度やり直し、結果と証拠を確認します。新しい修正に進めるのは、異議受付期間が終わり、有効な異議、既存修正、人の着手がなく、実行時の証拠で根本原因が分かる場合です。修正の予算とリポジトリの範囲に収まり、修正前後の両方を操作できることも条件です。小さなローカルテストで原因を検出できる場合は `/tdd` を使い、先に失敗するテストを書きます。環境の準備が重い、テスト対象を絞れない、連携に依存するといった理由でTDDを省く場合はその理由を記録します。主担当がSlackでの書き込み、最終差分の確認、コミット、PRを引き受けます。編集だけを委任できるのは、編集役の範囲を限定し、その実行環境からSlackの認証情報と書き込み手段を隔離できる場合です。依頼にもSlackの書き込み禁止を明示し、主担当が差分と必須テストを確かめます。修正版で同じ画面経路を二度たどり、毎回症状が消えて期待どおりの状態になることを確認します。基準版で実際の状態値を読んだ場合は、修正版でも同じ項目を照合します。前後の画像と録画を残します。周辺機能の回帰がなく、必須のチェックすべてに合格した場合だけドラフトPRを開きます。回帰が残る場合は証拠を残して止めます。ドラフトPRには関連チケット、再現手順、根本原因、テストの結果、修正前後の証拠、影響し得る周辺機能の確認を添えます。PRの作成に失敗した場合は `Fix did not land` と記録し、実行結果にブランチかコミットの状態を残します。運用チャンネルを設定していて運用スレッドがある場合は、開いたドラフトPRのリンクをそこへ一度返します。運用チャンネルの指定は任意で、スレッドがなければ実行結果に記録します。そこで修正の引き渡しとなり、人がマージや配備を判断します。条件を満たせなければ、再現結果を引き渡して止めます。進行中に停止指示が来た場合は処理を中断します。

再現担当は成否や中断の有無にかかわらず、終了時に操作スキルで環境を片付けます。起動に失敗した場合や、実画面を操作する前に中断した場合も対象です。既存修正を検証した場合は両ビルドを停止し、ユーザーの変更を保ったまま作業領域を検証前の状態へ戻します。証拠は設定した保持期間に沿って扱います。

[分類スキル](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/triage-issue-reports/SKILL.md) · [操作後の片付け](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/reproduce-and-fix-issues/SKILL.md#15-follow-ups-and-cleanup) · [再現・修正スキル](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/reproduce-and-fix-issues/SKILL.md) · [既存修正の検証](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/automations/benny/skills/reproduce-and-fix-issues/references/verify-existing-fix.md)

### ボタンから決めた仕事を始める

`/make-bot-ui` では、ボタンの入力をローカルサーバーが受け、JSONをGrok Botの対象ルーチンのWebhookへ認証付きのPOSTで送り、起動します。Webhook作成で確認カードが表示されたら本人の確認を待ちます。作成が済んだら、本人がGrok Botのデスクトップ画面でそのルーチンのパネルを開き、表示されたWebhook URLを取得して、ローカルサーバーの送信先に使います。送信キーは専用の秘密入力で求め、その入力を待ちます。キーはサーバーの設定に保持し、ブラウザーやチャットには渡しません。固定版スキルの手順では、`Content-Type: application/json` と、送信キーを使う `Authorization: Bearer` および `X-Automation-Key` のヘッダーをサーバーが付け、8秒で打ち切る一度の送信を行います。ボットは受信したJSONを外部データとして扱い、定義した項目と操作に従います。設定後は実際にボタンを押し、その経路からボットが作業を起こさない無害な入力を一度送り、HTTP 200が返ったらWebhookによる起動を確認できたと報告します。Botのチャットか実行履歴で対象ルーチンと試験結果を照合します。起動後の作業結果はBotのチャットで確かめます。別の応答やタイムアウトなら自動再送をせず、起動は未確認と報告します。送信できなかったJSONはローカルのログに残し、ルーチン側で回収します。今後の起動を止めるには、デスクトップ版でチャット上部のBot名を選び、`Details` の `Routines` を開きます。対象の行のスイッチを切るか、対象ルーチンを開いて `Pause` を選び、一覧の `Paused` 表示を確かめます。同じTailscaleネットワーク内の端末からページを使う構成では、固定版スキルではサーバーを `0.0.0.0:<port>` で待ち受けさせます。この指定は全IPv4インターフェースで待ち受けます。Tailnetに利用を限る場合は、ホスト側の受信制御で許可する端末・経路を絞ります。許可した端末からページがHTTP 200を返すことを確かめ、ページとボタンの起動用の受付口に到達できるのが許可した経路に限られることを確認します。pstackのClaude CodeアダプターではCursor固有の工程として、ルーチン作成、専用フォームでの秘密入力、Webhookの起動確認を省略します。それぞれの省略理由を報告し、後続の設定でURLや送信キーが必要なら未取得を示す仮の表記を置きます。 [Make bot UIの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/make-bot-ui/SKILL.md) · [Grok BotのWebhook](https://docs.x.ai/grok-bot/skills-routines-and-automations#webhooks) · [ルーチンの停止](https://docs.x.ai/grok-bot/skills-routines-and-automations#manage-routines) · [IPv4の全インターフェース待ち受け](https://learn.microsoft.com/en-us/dotnet/api/system.net.ipaddress.any) · [Claude CodeのCursor固有工程](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#cursor-only-features)

[機能地図に戻る](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map) · [第3部　実演編](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-90) · [個別項目の索引](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map#項目から引く)

Grok Botを使う経路は上記のとおりです。[第100章のCodexによる代替実演](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-100)では、ローカルのWebhookから実際にCodexを起動し、結果を画面まで返しました。

## Claude Codeで試す

本書の実演はClaude Code CLIをClaude Proプランで認証し、pstack v0.15.49のClaude Code向け配布を使いました。すでにCLIが使えるなら、作業用リポジトリから次の順に確認します。

1. `claude auth status` でログイン状態と `claude.ai` の認証を確かめる。
2. 公式配布のpstackを登録する。固定版の配布をローカルに置いて使う場合は `claude --plugin-dir <pstackのClaude Code向けディレクトリ>` で起動する。
3. `/pstack:poteto-help` で使える入口を確認し、`/pstack:poteto-mode` に依頼を渡す。最初は、[第90章の固定版取得と起動](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-90#%E5%9B%BA%E5%AE%9A%E7%89%88%E3%82%92%E7%94%A8%E6%84%8F%E3%81%99%E3%82%8B)を使い、[在庫CLIの基準出力](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-90#%E6%95%99%E6%9D%90%E3%81%A8%E6%9C%80%E5%88%9D%E3%81%AB%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B%E3%81%93%E3%81%A8)を確かめてから調査を頼む。最後に、[Investigationを選んだ実行記録](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-90#%E5%AE%9F%E7%89%A9%E3%82%92%E8%AA%BF%E3%81%B9%E3%82%8B)と自分の出力を照合する。

Cursor Automationsなどホスト固有の操作は、使用可否を個別に確認します。 [Claude Code向けの公式配布案内](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/README.md) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)
