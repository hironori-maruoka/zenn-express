---
title: "検証 ── テスト・実操作・計測・形式検証"
---

**[機能地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)で扱う場所**　「実測・実動作・形式検証」「検証」「分担・検証・長時間作業」

「同じ貸出の返却を再送しても在庫が増えない」という要求は、どこを見れば達成したと分かるでしょうか。テストは選んだ入力を繰り返し確かめ、実操作は稼働するアプリが利用者に返す結果を見せます。速さの主張には条件をそろえた計測が要り、並行実行の順序に関する主張には、調べる性質と範囲を指定した形式検証が役立ちます。事例は理論編の想定です。 [公式の検証ガイド][guide]

この章のコマンドはCursorの表記で示します。Claude Codeでpstack同梱のスキルを直接呼ぶときは `/pstack:benchmark-checklist` のように名前空間を付けます。 [Claude Codeアダプター][claude]

![確かめたい性質ごとに証拠を変える。使えるか。実際の画面操作。速くなったか。同じ入力で前後を測る。禁止状態に行けるか。モデルの到達状態を調べる。](/images/pstack-blueprint/illustrations/verification.png)

章の内容をもとにした説明図。

## 合格条件から必要な証拠を決める

| 確かめたい主張 | 実行する確認 | 引き取る証拠 |
| --- | --- | --- |
| 再送時に返却が重複しなくなった。 | 局所テストを作りやすければ、修正前に失敗する回帰テストを作り、修正後に同じ入力を繰り返す。テスト化が難しければ再現操作や実行スクリプトで確かめる。公開された入口から状態と副作用を読む。 | 同じ入力と実行手順、修正前に失敗した実出力とその理由、修正後に通った実出力。 |
| 実画面やCLIの操作が通る。 | 稼働中の画面で返却・再送を行う。CLIなら対象の実コマンドを使い、移行なら保存済みの入力を再生する。保存を変えたら保存された値を確認する。 | 操作手順、対象の版、画面や終了コード・出力、確認した保存値。 |
| 一覧表示が速くなった。 | 同じ意味の処理を本番相当の構成と現実的な負荷で実行し、前後の数値と記録を比較する。 | 各条件、試行回数、中央値と範囲、エラー、前後の採取物。 |
| 許した実行順序のどれでも、同じ貸出に対する在庫更新が2回起きない。 | 並行動作と中断を、対象コードに対応するモデルや検証器で確かめる。 | 性質、前提・探索範囲、コードとの対応、判定、反例があればその経路。 |

合格条件と返してほしい証拠は、最初の依頼に書きます。前章の図書返却なら、たとえば次のように指定します。 [完了条件と実物の確認][finish]

```text
/poteto-mode 図書返却の再送で在庫が二重に増える不具合を直してください。
修正前後とも、同じ本の初期在庫10冊、貸出中のA・B、在庫更新の記録0件から始めてください。
修正前に画面からA、A、B、Aの順で、前の操作が終わるたびに返却を送り、修正後に同じ確認を繰り返してください。
修正後は、操作直後の在庫が11、11、12、12冊、在庫更新の記録がA・B各1件、Aが1回目から、Bが3回目から返却済みなら合格です。
修正前後それぞれの版と操作手順、4操作それぞれの直後に在庫が読める画面記録、各操作後のA・Bの貸出状態と、貸出ごとの在庫更新記録を示してください。
修正前にどこで期待値を外れ、修正後にどう通ったかを、両方の実行出力で示してください。修正前の症状を再現できなければ、その理由を報告してください。
```

Aの最初の返却とBの返却で1冊ずつ増え、Aの再送では増えないことを対にして確かめます。テストする値は要求から決めます。操作面に到達できなかったり、必要な値を取得できなかったりした場合には、未確認の項目と理由を報告します。 [TDD][tdd] · [Test Behavior, Not Implementation][test-behavior-not-implementation]

## 実操作の手順をプロジェクトに残す

同じアプリを複数の担当が確かめるなら、アプリの起動方法、初期データ、操作と引き取る証拠をプロジェクトのスキルにできます。作成と保守では対象の広さが異なります。 [検証スキルの公式ガイド][create-guide]

1. **`/create-verification-skill` で作る。** リポジトリから起動方法、利用者が使う入口、既存の操作用ツールを探します。その入口を既存の仕組みで操作できるなら再利用します。使える仕組みがなければ、ブラウザーの画面、端末で動くCLI、HTTPサービスなど、利用者が実際に使う入口に合わせて操作方法を選びます。Cursorではプロジェクトの `.cursor/skills/verify-<app>/` に置きます。Claude Codeでは、プロジェクト用スキルの配置は `.claude/skills/` に対応します。 [作成スキルの定義][create-verification-skill] · [Claude Codeの対応表][claude]
2. **使う人が一連の操作を再実行できる形にする。** `SKILL.md` に起動、稼働状態の確認、操作、証拠、片付けの手順を書きます。同梱するスクリプトがあればその使い方も載せます。`features/` には機能ごとに、利用者がどうたどり着き、何をし、何が見えれば合格か、前提や注意点を置きます。作成時は記載した機能を一つ選び、起動から片付けまで実行し、片付けたあとに証拠が残ることを確かめます。通して実行できて初めて、使えるスキルとして渡します。 [作成スキルの定義][create-verification-skill]
3. **`/maintain-verification-skill` で保守する。** 機能ごとの読み取り担当が並行してソースと説明を突き合わせ、主担当が記載された全機能を実操作します。起動方式はスキルの手順に従います。画面やサーバーでは一つの稼働環境を順に操作し、短命のCLIでは操作ごとに独立したセッションを使います。最初の操作前、新しいセッションの操作前、操作失敗後に状態を確認します。片付けで不要なプロセスや一時状態を解消し、証拠が指定の場所に残ることを確かめます。 [保守スキルの定義][maintain-verification-skill]

保守で見つかった機能説明や操作用スクリプトのずれは、実操作で確かめた修正を一つのPRにまとめます。アプリ自体の不具合は製品側の修正事項として報告します。結果は `clean`（全機能を確かめて変更なし）、`changed`（確認済みの修正あり）、`blocked`（必要な確認や修正の引き渡しを完了できず）です。たとえば特定の権限が要る操作に到達できない場合、試した経路と足りない前提を記録します。 [保守スキルの定義][maintain-verification-skill]

CursorでShippingを行う場合、マージ前に、実装していないCursor Cloud Agentが、親PRのhead（最下段はtrunk側の対象SHA）と、対象PRのheadを、利用者と同じ操作手順で比較します。判定はそのPRに残します。Claude Codeの対応表では、クラウド指定の担当は独立したworktreeで動かし、対象のブランチやコミットを指定します。クラウド環境そのものを必要とする工程は省略し、理由を報告します。実装を委任し、画面を別に確認する例は[会議室予約の実演](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-91)、PRでの担当や引き渡しは[第7章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/delegation-and-handoff)で扱います。 [Shippingの独立検証][shipping] · [Claude Codeアダプター][claude]

## 計測では、差が意味することまで確かめる

`/benchmark-checklist` は、性能の数字を使って採否を決める前に七つの点を確認します。Perf issueとHillclimbではプレイブックの中に点検が入ります。 [Benchmark checklist][benchmark-checklist] · [性能検証の公式ガイド][verify-performance]

| 確認すること | 見る材料 |
| --- | --- |
| 何が性能を制限したか | プロファイルやCPU・I/Oなどの観測。プロファイルやトレースは、報告する数値を測る試行と分けて採取する。 |
| 両側が本番に近い設定か | ビルド種別、キャッシュ、データ、並行数など。片側に不利な設定があれば揃える。 |
| 物理的な上限に収まるか | 帯域、CPUの数、対象処理が占めていた時間との整合。 |
| 間違った応答やエラーがないか | 失敗数、出力の正しさ、実際の処理件数。 |
| 何回測っても傾向が出るか | 各条件を5回以上、A・Bを交互に実行し、中央値と範囲を示す。 |
| 利用者の待ち時間に効くか | 部分の値と、同じ変更が効く処理全体の値。 |
| 計測の区間内で処理が実際に走ったか | サーバーに届いたか、結果を使ったか、必要な読み書きが完了したか。 |

返答には速くなった、遅くなった、測れる差がない、判断できないのいずれかと、単位付きの測定値、試行回数、値の範囲、性能を制限した要因を載せます。計測が妥当で、差がばらつきに収まる場合は、測れる差がないとします。差を主張するための性能上の制約を特定できない場合や、片側を本番相当に調整できなかった場合、応答の正しさや区間内に処理が行われたことを確認できない場合は、判断できない理由を報告します。 [Benchmark checklistの報告仕様][benchmark-checklist] · [Explain the Number][explain-the-number]

## 形式検証では、調べた性質と範囲を引き取る

たとえば一つの貸出に二つの返却要求が並行に進む場合を考えます。「このモデルが許すどの順序でも、在庫加算は1回以下」という性質を調べます。返却状態の読み取りから在庫更新までの間に別の要求が割り込めるなら、モデルでも別の段階として表します。排他制御などで実装上分けられない操作は、モデルでも一つの段階として扱います。この例の合格は一つの貸出と最大二つの要求を含むモデルの範囲です。三つ以上の並行要求や途中停止からの復旧が対象外なら、その範囲も判定と一緒に示します。 [形式検証スキルの定義][create-formal-verification-skill]

| スキル | 受け取るもの |
| --- | --- |
| [`/create-formal-verification-skill`][create-formal-verification-skill] | 損失が大きくテストしにくい性質をコードから選び、モデル検査、証明、コードに対する検証などから方法を選ぶ。並行動作の順序なら、実装言語を問わずTLA+で小さなモデルを検査できる。次の担当が実行できるプロジェクト用スキル、対象コードと照合したコミット、再実行方法を渡す。 |
| [`/statechart`][statechart] | TLA+のモデルではTLCで調べ、状態遷移や違反に至る最短経路をMermaidで可視化する。Lean 4では補題の依存関係を図にし、対象定理にタクティク（証明手順を記述するコマンド）のステップがある場合は証明の流れも図にする。未証明の箇所、ネイティブコードや独自の公理への依存などを示す。 |
| [`/maintain-formal-verification-skill`][maintain-formal-verification-skill] | 検証との対応が最後に確認された版から、対象コードの変更を調べる。既存の確認を先に実行し、現行コードとのずれがあるモデルや検証手順を更新して再実行する。結果を `in sync`、`updated`、`bug`、`blocked` で報告する。 |

返却のモデルで、二つの要求がどちらも「貸出中」を読んでから、それぞれ在庫を増やす順序を許したとします。在庫が2回増えるその4ステップが反例です。実コードを表すモデルの反例は、製品の不具合として報告する前に、各段階をテストや実操作で再現します。再現できなければ、まずモデルと実コードの対応を見直します。TLA+でモデルを作った場合は、生成する検証スキルから `/statechart` を名前で参照し、結果を読み取れるようにします。反例を見つけたあとの再探索が上限やエラーで止まった場合、報告の `Rules not checked` 欄にある規則は未確認として引き取ります。 [形式検証スキルの定義][create-formal-verification-skill] · [Statechart][statechart]

TLCが元の設定で数えた状態数が500を超えると、図は違反に至る経路に絞られます。その場合に違反が見つからなければ図は出力されず、報告から状態数と判定を読み取ります。 [Statechartの表示範囲][statechart]

作成時は、対象の性質を破る作業用の変更を実コードに入れ、生成した検証手順で検出できるかを試します。作業用の変更を除いたあとには、元の判定に戻ることを確認します。実コードに対してすべての入力で成り立つ性質を調べたいとき、その言語に対応する検証器がなければ、生成した入力で実コードを試します。その場合は試した範囲と未確認の性質を報告します。 [作成時の検証条件][create-formal-verification-skill]

保守では、モデルや手順のずれを現行コードに照らして直します。検証する性質そのものを更新するのは、仕様を意図して変えた根拠がテストや変更履歴に残っている場合です。その場合は、変更前後の性質と根拠を記録します。探索範囲は、従来の範囲がコードの変更で不適切になった場合に見直します。縮める場合は範囲の変化を報告に残します。 [形式検証の保守][maintain-formal-verification-skill]

再実行が通った場合も、性質を破る作業用変更を実コードに入れて検出を確認し、その変更を取り除きます。失敗した場合は反例の各段階を実コードに照らします。実装では起きない手順が含まれれば検証の記述を直します。反例が実装でも起き、維持する仕様に反していれば、利用者への影響とともに製品の不具合として報告します。 [形式検証の保守][maintain-formal-verification-skill]

対象コード、実行コマンド、前提、探索範囲、照合した同期コミットを検証スキルに反映したら、次の担当と同じように、更新後の手順に従って一度実行します。`blocked` の項目では同期コミットを進めません。報告には、確かめた性質、モデルとコードの対応、条件と確認できた範囲、対象外の範囲を残します。 [形式検証の保守][maintain-formal-verification-skill]

検証側のずれを直したことで製品の不具合が判明した場合は、同じ項目に `updated` と `bug` を併記できます。 [形式検証の保守の判定][maintain-formal-verification-skill]

## 検証の5原則を判断に使う

| 原則 | 今の仕事で問うこと |
| --- | --- |
| [Prove It Works][prove-it-works] | 実物から結果を直接確かめたか。機能を動かす、保存された値を確かめる、変更した差分を確認するなど、成果物に合う方法を使ったか。 |
| [Fix Root Causes][fix-root-causes] | 再現や計測で、症状につながる最初の誤った判断を突き止めたか。その判断を直し、同じ原因の箇所も調べたか。 |
| [Sequence Work into Verifiable Units][sequence-verifiable-units] | 基準状態から一つずつ変更し、その確認が通ってから次の変更に進んだか。 |
| [Test Behavior, Not Implementation][test-behavior-not-implementation] | 公開された入口から見える値、状態、副作用を確かめているか。 |
| [Explain the Number][explain-the-number] | 採否が変わる条件と計測のばらつきの目安を実行前に決めたか。何が値を制限し、測り直しても同じ判断になるか。 |

次章の[分担と引き渡し](https://zenn.dev/h_m/books/pstack-blueprint/viewer/delegation-and-handoff)では、この証拠が誰から誰へ渡り、どの状態まで進めたときに仕事を引き取れるかを見ます。

[guide]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md
[finish]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md#state-the-finish-condition-up-front
[create-guide]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md#create-a-project-verification-skill
[verify-performance]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md#vet-a-measured-number-with-benchmark-checklist
[claude]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#tools
[shipping]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/shipping.md
[tdd]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/tdd/SKILL.md
[benchmark-checklist]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/benchmark-checklist/SKILL.md
[statechart]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/statechart/SKILL.md
[create-verification-skill]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-verification-skill/SKILL.md
[maintain-verification-skill]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-verification-skill/SKILL.md
[create-formal-verification-skill]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-formal-verification-skill/SKILL.md
[maintain-formal-verification-skill]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-formal-verification-skill/SKILL.md
[prove-it-works]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-prove-it-works/SKILL.md
[fix-root-causes]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-fix-root-causes/SKILL.md
[sequence-verifiable-units]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-sequence-verifiable-units/SKILL.md
[test-behavior-not-implementation]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-test-behavior-not-implementation/SKILL.md
[explain-the-number]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-explain-the-number/SKILL.md
