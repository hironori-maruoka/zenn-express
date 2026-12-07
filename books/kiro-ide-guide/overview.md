---
title: "第1章　Kiro IDEの機能地図 ── 依頼からPR前レビューまで"
---

[![Kiro IDEの機能地図。上段にIDE・仕様・検証、下段に文脈・ツールと権限・実行場所を示し、中央でKiro Agentが結ぶ。リンクを開くと項目を選べます。](/images/kiro-ide-guide/feature-map.png)](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/)

[地図上の機能を選ぶ](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/) · [原図を原寸で見る](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png)

## 全体地図で学ぶこと

上段の「IDEと会話」→「仕様・作業の分担」→「検証・PR前レビュー」で、依頼からPR前までの流れを追います。下段の「文脈・ルール・学習」「ツール・自動化・権限」「エージェントの実行場所」と最下段の「導入・組織運用」では、Kiroが何を参照し、どこで何を実行できるかを読み解きます。地図で気になる項目を選び、使い方の説明と実習へ進めます。

**Workflows** は地図の上段中央「仕様・作業の分担」にあります。 [Workflowsの使い方][map-workflows] · [Workflowsの実習（ケース14）][map-case14]

## 地図の項目を開く
- **IDEと会話**　[Editor View][map-editor] · [Chat／Sessions][map-sessions] · [コンテキスト][map-context] · [Plan][map-entry] · [Agent Focus（実験的）][map-sessions] · [モデル・推論量][map-case01] · [Kiroパネル／設定][map-entry] · [Dev Servers][map-case09]
- **仕様・作業の分担**　[Feature Spec][map-spec-types] · [Quick Spec][map-quick] · [Bugfix Spec][map-bugfix] · [Analyze Requirements][map-spec-docs] · [Specの文書][map-spec-docs] · [Markdown Review][map-case02] · [タスク実行][map-case02] · [Workflows][map-workflows] · [工程別のセッション][map-workflow-steps] · [Custom Agents][map-delegate] · [Sub-agents][map-delegate]
- **検証・PR前レビュー**　[検証][map-verify] · [Spec Correctness][map-correctness] · [Validation sub-agent（段階展開）][map-delegate] · [差分・Git][map-verify] · [Checkpoints（ローカル）][map-recover] · [Fork conversation（ローカル）][map-case12] · [Kiro reviewer（有料Preview）][map-review] · [All pull requests][map-case15] · [Fix until clean][map-case15] · [指摘への対応][map-case15] · [Agent Artifacts][map-case17] · [引き渡す証拠][map-case15]
- **文脈・ルール・学習**　[Steering][map-steering] · [AGENTS.md][map-steering] · [Skills][map-skill] · [Memories][map-memory] · [Compaction][map-compaction] · [主な設定場所][map-case18] · [Configuration Sync][map-config-sync] · [Memory同期][map-sync]
- **ツール・自動化・権限**　[内蔵ツール][map-case05] · [MCP／Tool Search][map-mcp] · [Powers][map-powers] · [Hooks][map-hooks] · [権限][map-permissions] · [Supervised（ローカル）][map-permissions] · [Accept file changes][map-permissions] · [Autopilot表示][map-case10] · [Approve for me（有料・対象環境）][map-permissions] · [Workspace Trust][map-sandbox] · [.kiroignore][map-case11] · [Local command sandbox][map-sandbox]
- **エージェントの実行場所**　[Local][map-location] · [Remote SSH][map-case16] · [Dev Containers][map-case16] · [Cloud Sessions][map-case17] · [Cloudの開始・再開][map-case17] · [Open in IDE][map-case17] · [Cloudのモード][map-case17] · [クラウド設定][map-config-sync] · [利用条件][map-case19]
- **導入・組織運用**　[組織SSO][map-case19] · [管理ポリシー（KGL・隔離の必須化など）][map-case19] · [クレジット・利用監視（OpenTelemetry）][map-case19] · [データと通信][map-case19]

Kiro IDEで「CSVに不正行があるときの処理を調べて」と頼むとします。すぐにコードを調べてもらうことも、正常行をどう扱うかを仕様に書いてから実装することもできます。チームの規約を渡す、Kiroがファイルを保存したらテストを走らせる、変更を別の環境で確かめる、という判断もあります。

この地図は、その判断ごとに使う機能を探すためのものです。対象は独立版のKiro IDE 1.xで、図の機能は2026年12月7日時点の公式資料に基づきます。実験的機能やPreview機能には、バージョンやアカウントによる利用条件があります。 [Kiro IDE公式ガイド](https://kiro.dev/docs/ide/) · [IDEの更新履歴](https://kiro.dev/changelog/ide/)

## やりたいことから読む

この本は、上の地図で仕事の位置をつかみ、次の表で **最初に押す場所** と **実習で確かめる表示** を選ぶ構成です。たとえば同じ「前の仕事を引き継ぐ」でも、昨日の調査を続けるならSessions、新しいChatでも個人の報告形式を使いたいならMemoryを選びます。

| いま困っていること | 地図の領域と最初の操作 | この本で試すこと |
| --- | --- | --- |
| 昨日の調査をそのまま続けたい | 左上。ChatのSessions一覧から元の会話を開く | [第2章][chapter-1] → [ケース01][map-case01]で前の根拠ファイルと残件を見つける |
| 実装前に、何を正解とするか決めたい | 上段中央。ChatでSpecを選び、要件を開く | [第3章][chapter-2] → [ケース02][map-case02]で二つの要件の矛盾を解消する |
| 毎回伝えている自分の報告の好みを覚えさせたい | 左下。Memoriesの歯車で学習を有効にして、新しいChatで登録する | [第4章のMemory][map-memory] → [ケース06][chapter-3]で `Memory created` と `Memory accessed` を比べる |
| チーム全員にAPIの規約を守らせたい | 左下。Agent Steering & SkillsのWorkspaceで規約を開く | [第4章のSteering][map-steering] → [ケース04][chapter-4]で対象ファイルと応答を照合する |
| Kiroが対象ファイルを変更した直後に、テストを走らせたい | 下段中央。Agent HooksでFile Saveを選ぶ | [第4章のHooks][map-hooks] → [ケース09][map-case09]でHookの実行ログを見る |
| ログ処理の手順、外部接続、配布のどれが必要か迷う | 左下・下段中央。SkillはChatの `/`、接続はMCP Servers、配布はPowersを開く | [第5章][chapter-5] → [手順05][map-case05]・[読取07][chapter-6]・[配布08][chapter-7]から一つを選ぶ |
| 毎回の並列テストを任せたい | 上段中央。Workspace ConfigurationでWorkflowsを有効にし、新しいChatで起動する | [第6章][chapter-8] → [ケース14][map-case14]で二つの工程の候補SHAを揃える |
| PRを出す前に差分を確かめたい | 右上。ソース管理で差分、ターミナルで最終SHAのテスト結果を見る | [第7章][chapter-9] → [ケース15][map-case15]でReviewerの指摘と採用した差分を照合する |
| PCを閉じても作業を続けたい | 右下。Agent FocusでCloud Sessionを作り、再接続時は同じセッションを開く | [ケース17][map-case17]で切断中のUTCログを確かめる |
| 別端末にも設定や記憶を持っていきたい | 左下・右下。配布したファイル、Cloud Config、Memoriesの同期状態をそれぞれ見る | [ケース18][map-case18]で三つの出所を確認する |

**初めて読むなら** [第8章で教材を作ってから][chapter-10]、 [ケース01][map-case01]で会話の再開を1回試し、[ケース02][map-case02]で要件からテストへ進みます。目的が決まっていれば表から直接入れます。実習は19件あり、それぞれの前提と合格条件はケース内にあります。機能名から引く場合は下の索引を開き、引用資料を通して見る場合は[スライドの全ページ](#%25E6%259C%25AC%25E6%2596%2587%25E3%2581%25A7%25E5%258F%2582%25E7%2585%25A7%25E3%2581%2597%25E3%2581%259F%25E3%2582%25B9%25E3%2583%25A9%25E3%2582%25A4%25E3%2583%2589%25E3%2581%25AE%25E5%2585%25A8%25E3%2583%259A%25E3%2583%25BC%25E3%2582%25B8)へ進みます。

## 地図の読み方

### 上段で、依頼から検証までを追う

左上の **「IDEと会話」** が入口です。上段の実線は、必要に応じて仕様を作り、実装した変更を検証する経路の例です。既存コードの調査や範囲が明確な小さな変更なら、左上の点線をたどり、Chatから中央のKiro Agentに直接依頼できます。変更の方針を先に検討したいときは、読み取り専用のPlanを使います。要件や合格条件を文書として残したいときは、実線で **「仕様・作業の分担」** へ進み、Specに要件・設計・タスクを書きます。複数工程の実行を任せたい場面ではWorkflowsが候補になります。 [IDE Chat](https://kiro.dev/docs/ide/chat/) · [Specs](https://kiro.dev/docs/specs/) · [Workflows](https://kiro.dev/docs/workflows/)

ChatとSpecのどちらから始めても、実装の後は中央から右上の **「検証・PR前レビュー」** へ向かう **「差分・結果」** の矢印をたどります。ここでテスト結果、実画面、差分を合格条件に照らします。不正行の番号が要件と違えば、右上から中央への **「結果を修正へ返す」** に沿って再現手順と結果をKiroに渡し、修正後に再テストします。PR（Pull Request）に進むときは、差分と検証結果を人が確認します。

### 下段の点線で、エージェントが動く条件を読む

中央のKiro Agentは、依頼と渡された文脈を使って次の操作を決めます。ツールを呼ぶ際は権限が評価され、実行結果が次の判断に戻ります。点線は、指示・設定・結果の受け渡しを表します。下段の左と中央からは、エージェントに文脈と使えるツール・制約が渡ります。右下へ向かう矢印は、選んだ環境で操作を実行することを示します。 [How Kiro works](https://kiro.dev/docs/how-kiro-works/)

- **文脈・ルール・学習** — チームの規約や設計方針は共有のSteeringに、繰り返し使う手順はSkillsに置きます。Memoriesは、個人の好みや過去の作業で学んだ事実をセッションをまたいで使う機能で、既定ではオフです。Compactionは同じ会話の古い履歴を要約し、作業を続ける仕組みです。 [Steering](https://kiro.dev/docs/steering/) · [Memory](https://kiro.dev/docs/memory/)
- **ツール・自動化・権限** — ファイル編集などには内蔵ツールを使い、外部サービスにはMCPで接続します。Hooksでは、Kiroの操作などをきっかけにテストを実行できます。たとえばFile Saveを選ぶと、Kiroが対象ファイルを保存・変更したときに実行します。Powersには、手順を記したSkillsとMCPの接続設定を同梱でき、関連する作業で有効になります。ツールの実行には許可・確認・拒否のルールが適用されます。組織で管理している場合は、第4章で管理ポリシーによるツールや実行環境の利用条件を確認してから選びます。 [Hooksのトリガー](https://kiro.dev/docs/hooks/types/#file-save)
- **エージェントの実行場所** — 手元のワークスペース、Remote SSH、Dev Containers、Cloud Sessionsから選びます。たとえばDev Containersではプロジェクトで定義した環境を使えます。Cloud SessionsはKiroが管理する隔離環境で動きます。ローカルのSupervisedでは、ファイル編集を含むターンの後に差分を確認できます。Cloud SessionsではSupervisedを使えないため、実行先に選ぶ前に、変更の確認方法と、リポジトリや添付資料をクラウドで扱えるかを確かめます。 [権限モード](https://kiro.dev/docs/ide/chat/autopilot/#supervised) · [Cloud Sessions](https://kiro.dev/docs/cloud-sessions/)

まず、いま解きたい仕事を一つ選びます。たとえば「チームにIssueの切り分けを配りたい」なら下段中央から第5章へ進み、第10章のケース08で導入直後と実際に呼び出されたときの違いを確かめます。

![仕事の悩みから地図の領域を選び、理論編で仕組みを読み、実践編で試す順序](/images/kiro-ide-guide/figures/flow-overview.png)

## 各領域から理論編・実践編へ

理論編は第2〜7章、実践編は第8〜12章です。実践編の19ケースは、どの章からでも教材の開始点を作って試せます。地図に記載した章番号は企画時の案内です。機能名に付けたリンクは現行の章・実習に対応しています。現行の目次ではReviewerの実習は第11章、Agent Artifactsは第12章にあります。

| 地図の領域 | 理論編で読む章 | 実践編の参照先 |
| --- | --- | --- |
| IDEと会話 | [第2章][chapter-1]でChat・Plan・Sessionsを読む | [第8章][chapter-10]のケース01、[第12章][chapter-11]のケース17 |
| 仕様・作業の分担 | [第3章][chapter-2]でSpecs、[第6章のWorkflows][map-workflows]と[エージェントの分担][map-delegate]を読む | [第8章][chapter-10]のケース02・03、[第11章のケース13][chapter-12]・[ケース14][map-case14] |
| 検証・PR前レビュー | [第7章][chapter-9]でテスト、差分、Reviewerを読む | [第9章][chapter-13]のケース09・12、[第11章][chapter-14]のケース15、[第12章][chapter-11]のケース17 |
| 文脈・ルール・学習 | [第2章][chapter-1]で会話の文脈、[第4章][chapter-15]でSteering・Memory、[第5章][chapter-5]でSkillsを読む | [第9章][chapter-13]のケース04・06、[第10章][chapter-16]のケース05、[第12章][chapter-11]のケース18 |
| ツール・自動化・権限 | [第4章][chapter-15]でHooksと権限、[第5章][chapter-5]でMCP・Powersを読む | [第9章][chapter-13]のケース09〜11、[第10章][chapter-16]のケース07・08 |
| エージェントの実行場所 | [第6章][chapter-8]でローカル・SSH・コンテナ・クラウドを読む | [第12章][chapter-11]のケース16〜18 |
| 導入・組織運用 | [第4章][chapter-15]で管理ポリシーを読む | [第12章のケース19][map-case19]でSSO・権限・データ・利用指標を確認 |

組織の管理機能は、公式ドキュメントでも確認できます。 [Kiro Enterprise Management](https://kiro.dev/docs/enterprise/enterprise-management/)

## 実践編で試したいケースを選ぶ

地図下帯の「返却期限を追加する」は、仕様から実装と画面の確認までの経路の例です。本のケース02・03・09では、同じ流れをCSV取り込みやUIの題材で試します。「同じIssueで連携を比較」はケース07・08、「分担してPR前まで進める」はケース13〜16から試せます。リモート再現を先に行う場合は、ケース16を先に開いてください。

| 章 | 読む目的 | ケース |
| --- | --- | --- |
| [第8章][chapter-10] | Chat・Plan・Specsで調査からテストまで試す | 01 調査再開、02 矛盾した仕様の解消、03 Quick SpecとBugfix Spec |
| [第9章][chapter-13] | Steering・Memories・Hooks・権限を手元で確かめる | 04 API規約、06 CompactionとMemory、09 変更と回帰、10 承認、11 読取範囲と隔離、12 復元と分岐 |
| [第10章][chapter-16] | Skills・MCP・Powersをそれぞれ使って比べる | 05 手順の再利用、07 外部データ取得、08 接続と手順の配布 |
| [第11章][chapter-14] | Workflows・委譲・Kiro reviewerでPR前の検証を試す | 13 単発の委譲と検証、14 Workflows、15 ReviewerとPR |
| [第12章][chapter-11] | Remote SSH・Cloud Sessions・組織運用を検証する | 16 リモート再現、17 クラウド継続、18 設定と記憶の同期、19 組織運用 |

各章の「画面資料」では、AWS Japanの公開資料にあるKiroの実画面を、操作の説明と一緒に見られます。画面資料には元のデモの題材が写っています。実践編のCSV教材の結果は、それぞれの実習に添えています。

教材のNode.jsテストとローカルHTTP応答は実行して確認しています。Kiro IDE 1.xの実機操作、リモート接続、外部アカウントでの実行結果は未取得です。実践編の合格条件と提供状況を確認してから観測してください。

下の索引は機能名から説明を、ケース番号から実習を開けます。実習で集める証拠は「確認の目印」欄で探せます。

:::details 機能別の実習と確認の目印（64項目）


### IDEと会話

| 地図の項目 | ケース | 確認の目印 |
| --- | --- | --- |
| [Editor View][map-editor] | [01][map-case01] | ブレークポイントで処理箇所を特定し、手元の差分で編集範囲を確認 |
| [Chat／Sessions][map-sessions] | [01][map-case01] | 終了と翌日の再開で会話と残件が一致 |
| [コンテキスト][map-context] | [01][map-case01] | 索引で見つけた定義、添付値、端末出力を応答の根拠と照合。差分はケース15で渡す |
| [Plan][map-entry] | [01][map-case01] | 提案前後の作業ツリーが同じ |
| [Agent Focus（実験的）][map-sessions] | [17][map-case17] | 進行中や確認待ちのセッションを一覧で特定 |
| [モデル・推論量][map-case01] | [01][map-case01] | 選んだモデル・推論量と利用表示を記録 |
| [Kiroパネル／設定][map-entry] | [01][map-case01] | Kiroパネル・設定で現在のセッション設定を確認 |
| [Dev Servers][map-case09] | [09][map-case09] | 専用ターミナルのポートと実画面を照合 |

### 仕様・作業の分担

| 地図の項目 | ケース | 確認の目印 |
| --- | --- | --- |
| [Feature Spec][map-spec-types] | [02][map-case02] | 要件の合意を経て設計へ進む |
| [Quick Spec][map-quick] | [03][chapter-17] | 小変更から3文書が生成される |
| [Bugfix Spec][map-bugfix] | [03][chapter-17] | 現状・期待・維持する動作を記録し、回帰を確認 |
| [Analyze Requirements][map-spec-docs] | [02][map-case02] | 競合する要件に対する質問・修正差分 |
| [Specの文書][map-spec-docs] | [02][map-case02] | requirements.md・design.md・tasks.mdを辿る。03はbugfix.mdを使用 |
| [Markdown Review][map-case02] | [02][map-case02] | 該当箇所に紐づくコメントと反映差分 |
| [タスク実行][map-case02] | [02][map-case02] | タスクから実行し、完了記録と結果を照合 |
| [Workflows][map-workflows] | [14][map-case14] | 有効な設定で定義した回帰フローを開始 |
| [工程別のセッション][map-workflow-steps] | [14][map-case14] | 親Chatと並列・反復工程のログを照合 |
| [Custom Agents][map-delegate] | [13][chapter-12] | 読み取り担当の定義と許可ツール・リソースを確認 |
| [Sub-agents][map-delegate] | [13][chapter-12] | 単発委譲の結果と根拠を親が受け取る |

### 検証・PR前レビュー

| 地図の項目 | ケース | 確認の目印 |
| --- | --- | --- |
| [検証][map-verify] | [09][map-case09] | 再現操作・実画面・テストが修正後に期待と一致 |
| [Spec Correctness][map-correctness] | [02][map-case02] | 生成した入力に対し受理した商品情報とエラーの期待値が一致 |
| [Validation sub-agent（段階展開）][map-delegate] | [13][chapter-12] | 実際の起動記録と独立した手動検証 |
| [差分・Git][map-verify] | [15][map-case15] | 採用SHAとGit差分を確認 |
| [Checkpoints（ローカル）][map-recover] | [12][map-case12] | 追跡されたファイル変更と会話を戻した証拠 |
| [Fork conversation（ローカル）][map-case12] | [12][map-case12] | 分岐後も作業ファイルと元の会話が残る |
| [Kiro reviewer（有料Preview）][map-review] | [15][map-case15] | 手動依頼に対応するレポート |
| [All pull requests][map-case15] | [15][map-case15] | pushまたはPR作成に伴う事前レビュー |
| [Fix until clean][map-case15] | [15][map-case15] | 阻害指摘が出た回の修正と再レビュー |
| [指摘への対応][map-case15] | [15][map-case15] | 指摘の採否と理由を人が記録 |
| [Agent Artifacts][map-case17] | [17][map-case17] | Agent Artifactの値と元ログを照合 |
| [引き渡す証拠][map-case15] | [15][map-case15] | 同じSHAのテスト・CI結果と未確認事項をPRに添付 |

### 文脈・ルール・学習

| 地図の項目 | ケース | 確認の目印 |
| --- | --- | --- |
| [Steering][map-steering] | [04][chapter-4] | ルート編集時に応答規約を適用した差分とテスト |
| [AGENTS.md][map-steering] | [04][chapter-4] | ワークスペース共通のテスト入口を実際に使用 |
| [Skills][map-skill] | [05][map-case05] | 異なる入力を同じ手順で処理した記録 |
| [Memories][map-memory] | [06][chapter-3] | Memoriesで保存の記録を開き、別Chatの Memory accessed と照合 |
| [Compaction][map-compaction] | [06][chapter-3] | 同じChatで既知の仮説と未完事項を継続 |
| [主な設定場所][map-case18] | [18][map-case18] | リポジトリの共有と個人設定の配置・由来 |
| [Configuration Sync][map-config-sync] | [18][map-case18] | 手動アップロードした対応する個人設定が別環境に表示 |
| [Memory同期][map-sync] | [18][map-case18] | 別端末の Up to date、一覧の記録、別Chatの Memory accessed を照合 |

### ツール・自動化・権限

| 地図の項目 | ケース | 確認の目印 |
| --- | --- | --- |
| [内蔵ツール][map-case05] | [05][map-case05] | 読み取ったログ・編集したメモ・実行した整形スクリプトをツール履歴で照合。必要時は公式Web資料を照合 |
| [MCP／Tool Search][map-mcp] | [07][chapter-6] | 該当Issueの取得とTool Searchの観測結果 |
| [Powers][map-powers] | [08][chapter-7] | インストール後の関連時の有効化と接続・手順の適用 |
| [Hooks][map-hooks] | [09][map-case09] | Kiroの対象保存・変更後に実行されたテストログ |
| [権限][map-permissions] | [10][map-case10] | 許可で成功・確認で待機と承認後実行・拒否で未実行 |
| [Supervised（ローカル）][map-permissions] | [10][map-case10] | 編集ターンの後に差分確認 |
| [Accept file changes][map-permissions] | [10][map-case10] | 自動適用と個別の確認ルールを両立 |
| [Autopilot表示][map-case10] | [10][map-case10] | 表示がある構成でオンの自動適用を確認 |
| [Approve for me（有料・対象環境）][map-permissions] | [10][map-case10] | 対応環境のモデル判定とカードの表示を観察 |
| [Workspace Trust][map-sandbox] | [11][map-case11] | 未信頼時と信頼後で設定・操作の状態が異なる |
| [.kiroignore][map-case11] | [11][map-case11] | IDEの対応ツールで合成ファイルが対象から外れる |
| [Local command sandbox][map-sandbox] | [11][map-case11] | ファイルルールの許可と拒否、stdioラップの有効化と観測 |

### エージェントの実行場所

| 地図の項目 | ケース | 確認の目印 |
| --- | --- | --- |
| [Local][map-location] | [16][map-case16] | 手元でテストした端末・作業ツリー・結果 |
| [Remote SSH][map-case16] | [16][map-case16] | 自社管理Linux上の端末とリポジトリ |
| [Dev Containers][map-case16] | [16][map-case16] | SSH先のプロジェクトコンテナで同じ回帰を実行 |
| [Cloud Sessions][map-case17] | [17][map-case17] | 切断と再接続の間のクラウド実行ログ |
| [Cloudの開始・再開][map-case17] | [17][map-case17] | 同一セッションIDで開始と再開 |
| [Open in IDE][map-case17] | [17][map-case17] | 別ウィンドウの会話、ファイル、クラウド端末が同じ実行環境 |
| [Cloudのモード][map-case17] | [17][map-case17] | 両モードを選んだ記録と実行結果を比較 |
| [クラウド設定][map-config-sync] | [18][map-case18] | クローンの.kiro/とアップロード設定を識別 |
| [利用条件][map-case19] | [19][map-case19] | プラン・リージョン・組織設定による可否を記録 |

### 導入・組織運用

| 地図の項目 | ケース | 確認の目印 |
| --- | --- | --- |
| [組織SSO][map-case19] | [19][map-case19] | 検証用IdPで対象プロファイルにサインイン |
| [管理ポリシー（KGL・隔離の必須化など）][map-case19] | [19][map-case19] | 公開設定と開発者側の操作可否・隔離を照合 |
| [クレジット・利用監視（OpenTelemetry）][map-case19] | [19][map-case19] | 対象UTC日の利用記録をOTLPで確認 |
| [データと通信][map-case19] | [19][map-case19] | 対象データと許可された接続先を照合 |

:::

## 参考資料

- 独立版IDEの機能範囲と、エージェントが文脈・権限・ツールを扱う流れ。 [Kiro IDE 1.x](https://kiro.dev/docs/ide/) · [How Kiro works](https://kiro.dev/docs/how-kiro-works/)
- 日本語の操作解説。IDE入門、仕様駆動開発、SteeringとHook、MCPとPowers、長い仕事を任せる方法を参照できます。 [AWS Japan「目指せ Kiro マスター」](https://zenn.dev/aws_japan/articles/kiro-slide-series-master)

## 本文で参照したスライドの全ページ

本文の画面資料は、操作に対応するページから開きます。ここでは各資料を1ページ目から最後まで送れます。見たい機能だけ確認する場合は、各資料のページ案内を使ってください。資料の著者は稲田大陸（AWS Japan）です。

:::details Kiro IDE 入門（全ページ）

画面の位置は p. 8–9、Chatでの頼み方と入力は p. 11–12、再開や複数セッションを見るときは p. 30。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-ide-intro)

:::

:::details 仕様駆動開発入門（全ページ）

Feature Specの実演は p. 14–20。矛盾を調べるケース02は、先に p. 17 を開くと操作位置が分かります。

@[speakerdeck](4bf31bbf6ae64bff84a56790f6d0864b)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-spec-driven-development-intro)

:::

:::details Steering と Hook（全ページ）

Steeringの置き場は p. 11–13、Hookの作成欄と実行結果は p. 18–21。ケース04とケース09で参照します。

@[speakerdeck](b447e41b5970476fabdc56bf80046fba)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-steering-and-hooks)

:::

:::details MCP と Powers（全ページ）

MCPの設定と状態は p. 9–10。ケース08で追加と有効化の違いを見るなら p. 20–22。

@[speakerdeck](8ce7331cf8ed437cb1d5e70e637d2e21)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-mcp-and-powers)

:::

:::details Skill とカスタムエージェント（全ページ）

Skillの呼び出しは p. 11、単発の委譲で親Chatに出る記録は p. 23–24。

@[speakerdeck](5544e26070d94446a07f681e1bdaf295)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-skills-and-custom-agents)

:::

:::details 長い仕事を任せる（全ページ）

Workflowsの有効化から実行中の画面までは p. 10–13。ケース14では p. 11–12 の工程とタブを見ます。

@[speakerdeck](2e6fd6f472994d7b93b429732aea798e)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-long-running-work)

:::

:::details Kiro のリモートワークスペース（全ページ）

開いた先の見分け方は p. 9。Cloud Sessionsの再接続は p. 10、SSHは p. 11、Dev Containerは p. 12–13。

@[speakerdeck](ac6d2c75bdbc490cab767e7fed2193ec)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-remote-workspaces)

:::

:::details Kiro のメモリ（全ページ）

Steeringとの違いは p. 3–4、記録の確認・修正・削除は p. 10、同期とMemoriesの設定画面は p. 11–13。

@[speakerdeck](8043df8ba9984d5296e69a8966363f7c)

[公開元で全ページと文字起こしを読む](https://speakerdeck.com/inariku/kiro-memory)

:::

[map-editor]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/chat-and-sessions#%25E4%25BE%259D%25E9%25A0%25BC%25E3%2581%25AE%25E5%2585%25A5%25E3%2582%258A%25E5%258F%25A3%25E3%2582%2592%25E9%2581%25B8%25E3%2581%25B6:~:text=%E4%BE%9D%E9%A0%BC%E3%81%AE%E5%85%A5%E3%82%8A%E5%8F%A3%E3%82%92%E9%81%B8%E3%81%B6
[map-sessions]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/chat-and-sessions#%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E6%25AC%25A1%25E3%2581%25AE%25E3%2582%25BB%25E3%2583%2583%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%25B3%25E3%2581%25B8%25E6%258C%2581%25E3%2581%25A1%25E8%25B6%258A%25E3%2581%2599:~:text=%E8%AA%BF%E6%9F%BB%E3%82%92%E6%AC%A1%E3%81%AE%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E6%8C%81%E3%81%A1%E8%B6%8A%E3%81%99
[map-entry]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/chat-and-sessions#%25E4%25BE%259D%25E9%25A0%25BC%25E3%2581%25AE%25E5%2585%25A5%25E3%2582%258A%25E5%258F%25A3%25E3%2582%2592%25E9%2581%25B8%25E3%2581%25B6:~:text=%E4%BE%9D%E9%A0%BC%E3%81%AE%E5%85%A5%E3%82%8A%E5%8F%A3%E3%82%92%E9%81%B8%E3%81%B6
[map-context]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/chat-and-sessions#%25E6%25A0%25B9%25E6%258B%25A0%25E3%2582%2592%25E3%2582%25A8%25E3%2583%25BC%25E3%2582%25B8%25E3%2582%25A7%25E3%2583%25B3%25E3%2583%2588%25E3%2581%25AB%25E6%25B8%25A1%25E3%2581%2599:~:text=%E6%A0%B9%E6%8B%A0%E3%82%92%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AB%E6%B8%A1%E3%81%99
[map-workflows]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/delegation-and-environments#workflows%25E3%2581%25A7%25E7%25B9%25B0%25E3%2582%258A%25E8%25BF%2594%25E3%2581%2599%25E6%25A4%259C%25E8%25A8%25BC%25E3%2582%2592%25E5%25AE%259A%25E7%25BE%25A9%25E3%2581%2599%25E3%2582%258B:~:text=Workflows%E3%81%A7%E7%B9%B0%E3%82%8A%E8%BF%94%E3%81%99%E6%A4%9C%E8%A8%BC%E3%82%92%E5%AE%9A%E7%BE%A9%E3%81%99%E3%82%8B
[map-workflow-steps]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/delegation-and-environments#%25E5%25B7%25A5%25E7%25A8%258B%25E5%2588%25A5%25E3%2582%25BB%25E3%2583%2583%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%25B3%25E3%2581%25A7%25E9%2580%25B2%25E8%25A1%258C%25E3%2581%25A8%25E7%25B5%2590%25E6%259E%259C%25E3%2582%2592%25E8%25A6%258B%25E3%2582%258B:~:text=%E5%B7%A5%E7%A8%8B%E5%88%A5%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7%E9%80%B2%E8%A1%8C%E3%81%A8%E7%B5%90%E6%9E%9C%E3%82%92%E8%A6%8B%E3%82%8B
[map-spec-types]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/specs-and-tests#%25E3%2581%25A9%25E3%2581%25AE%25E5%25A4%2589%25E6%259B%25B4%25E3%2581%25ABspec%25E3%2582%2592%25E4%25BD%25BF%25E3%2581%2586%25E3%2581%258B:~:text=%E3%81%A9%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%ABSpec%E3%82%92%E4%BD%BF%E3%81%86%E3%81%8B
[map-quick]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs#quick-spec%25E3%2581%25A7%25E5%25B0%258F%25E3%2581%2595%25E3%2581%25AA%25E8%25BF%25BD%25E5%258A%25A0%25E3%2582%2592%25E4%25BD%259C%25E3%2582%258B:~:text=Quick%20Spec%E3%81%A7%E5%B0%8F%E3%81%95%E3%81%AA%E8%BF%BD%E5%8A%A0%E3%82%92%E4%BD%9C%E3%82%8B
[map-bugfix]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs#bugfix-spec%25E3%2581%25A7bom%25E3%2581%25AE%25E5%259B%259E%25E5%25B8%25B0%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B:~:text=Bugfix%20Spec%E3%81%A7BOM%E3%81%AE%E5%9B%9E%E5%B8%B0%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B
[map-spec-docs]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/specs-and-tests#%25E5%2590%2588%25E6%25A0%25BC%25E6%259D%25A1%25E4%25BB%25B6%25E3%2582%2592%25E8%25A8%25AD%25E8%25A8%2588%25E3%2581%25A8%25E3%2582%25BF%25E3%2582%25B9%25E3%2582%25AF%25E3%2581%25B8%25E6%25B8%25A1%25E3%2581%2599:~:text=%E5%90%88%E6%A0%BC%E6%9D%A1%E4%BB%B6%E3%82%92%E8%A8%AD%E8%A8%88%E3%81%A8%E3%82%BF%E3%82%B9%E3%82%AF%E3%81%B8%E6%B8%A1%E3%81%99
[map-delegate]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/delegation-and-environments#%25E4%25B8%2580%25E5%25BA%25A6%25E3%2581%25A0%25E3%2581%2591%25E9%25A0%25BC%25E3%2582%2580%25E4%25BB%2595%25E4%25BA%258B%25E3%2581%25A8%25E3%2580%2581%25E4%25BD%2595%25E5%25BA%25A6%25E3%2582%2582%25E5%259B%259E%25E3%2581%2599%25E5%25B7%25A5%25E7%25A8%258B:~:text=%E4%B8%80%E5%BA%A6%E3%81%A0%E3%81%91%E9%A0%BC%E3%82%80%E4%BB%95%E4%BA%8B%E3%81%A8%E3%80%81%E4%BD%95%E5%BA%A6%E3%82%82%E5%9B%9E%E3%81%99%E5%B7%A5%E7%A8%8B
[map-verify]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/verify-and-review#%25E5%25A4%2589%25E6%259B%25B4%25E3%2581%258C%25E8%25A6%2581%25E4%25BB%25B6%25E3%2582%2592%25E6%25BA%2580%25E3%2581%259F%25E3%2581%2597%25E3%2581%259F%25E3%2581%258B%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B:~:text=%E5%A4%89%E6%9B%B4%E3%81%8C%E8%A6%81%E4%BB%B6%E3%82%92%E6%BA%80%E3%81%9F%E3%81%97%E3%81%9F%E3%81%8B%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B
[map-review]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/verify-and-review#kiro-reviewer%25E3%2581%25A8%25E4%25BA%25BA%25E3%2581%25AE%25E3%2583%25AC%25E3%2583%2593%25E3%2583%25A5%25E3%2583%25BC:~:text=Kiro%20reviewer%E3%81%A8%E4%BA%BA%E3%81%AE%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC
[map-correctness]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/specs-and-tests#%25E3%2582%25B5%25E3%2583%25B3%25E3%2583%2597%25E3%2583%25AB%25E3%2581%25A8%25E6%2580%25A7%25E8%25B3%25AA%25E3%2581%25AE%25E4%25B8%25A1%25E6%2596%25B9%25E3%2581%25A7%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B:~:text=%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%81%A8%E6%80%A7%E8%B3%AA%E3%81%AE%E4%B8%A1%E6%96%B9%E3%81%A7%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B
[map-recover]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/verify-and-review#%25E8%25A9%25A6%25E8%25A1%258C%25E3%2582%2592%25E6%2588%25BB%25E3%2581%2599%25E3%2581%258B%25E3%2580%2581%25E4%25BC%259A%25E8%25A9%25B1%25E3%2582%2592%25E5%2588%2586%25E3%2581%2591%25E3%2582%258B%25E3%2581%258B:~:text=%E8%A9%A6%E8%A1%8C%E3%82%92%E6%88%BB%E3%81%99%E3%81%8B%E3%80%81%E4%BC%9A%E8%A9%B1%E3%82%92%E5%88%86%E3%81%91%E3%82%8B%E3%81%8B
[map-steering]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#%25E5%2590%258C%25E3%2581%2598%25E6%258C%2587%25E6%2591%2598%25E3%2582%2592%25E7%25B9%25B0%25E3%2582%258A%25E8%25BF%2594%25E3%2581%2599%25E3%2581%25A8%25E3%2581%258D%25E3%2581%25AFsteering:~:text=%E5%90%8C%E3%81%98%E6%8C%87%E6%91%98%E3%82%92%E7%B9%B0%E3%82%8A%E8%BF%94%E3%81%99%E3%81%A8%E3%81%8D%E3%81%AFSteering
[map-memory]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#memory%25E3%2581%25A7%25E5%2580%258B%25E4%25BA%25BA%25E3%2581%25AE%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E6%25AC%25A1%25E3%2581%25AEchat%25E3%2581%25AB%25E6%258C%2581%25E3%2581%25A1%25E8%25B6%258A%25E3%2581%2599:~:text=Memory%E3%81%A7%E5%80%8B%E4%BA%BA%E3%81%AE%E5%A5%BD%E3%81%BF%E3%82%92%E6%AC%A1%E3%81%AEChat%E3%81%AB%E6%8C%81%E3%81%A1%E8%B6%8A%E3%81%99
[map-skill]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/skills-mcp-and-powers#skill%25E3%2581%25AB%25E6%2589%258B%25E9%25A0%2586%25E3%2582%2592%25E7%25BD%25AE%25E3%2581%258F:~:text=Skill%E3%81%AB%E6%89%8B%E9%A0%86%E3%82%92%E7%BD%AE%E3%81%8F
[map-compaction]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E5%2590%258C%25E3%2581%2598chat%25E3%2581%25A7%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E7%25B6%259A%25E3%2581%2591%25E3%2582%258B:~:text=%E5%90%8C%E3%81%98Chat%E3%81%A7%E8%AA%BF%E6%9F%BB%E3%82%92%E7%B6%9A%E3%81%91%E3%82%8B
[map-config-sync]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments#%25E7%25AC%25AC1%25E6%25AE%25B5%25E9%259A%258E-%25E3%2583%2595%25E3%2582%25A1%25E3%2582%25A4%25E3%2583%25AB%25E3%2581%258B%25E3%2582%2589%25E8%25A6%258F%25E7%25B4%2584%25E3%2581%258C%25E6%259D%25A5%25E3%2582%258B%25E7%25B5%258C%25E8%25B7%25AF%25E3%2582%2592%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B:~:text=%E7%AC%AC1%E6%AE%B5%E9%9A%8E%E3%80%80%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%8B%E3%82%89%E8%A6%8F%E7%B4%84%E3%81%8C%E6%9D%A5%E3%82%8B%E7%B5%8C%E8%B7%AF%E3%82%92%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B
[map-sync]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#%25E5%2588%25A5%25E7%25AB%25AF%25E6%259C%25AB%25E3%2581%25B8%25E6%258C%2581%25E3%2581%25A3%25E3%2581%25A6%25E3%2581%2584%25E3%2581%258F%25E3%2581%25A8%25E3%2581%258D:~:text=%E5%88%A5%E7%AB%AF%E6%9C%AB%E3%81%B8%E6%8C%81%E3%81%A3%E3%81%A6%E3%81%84%E3%81%8F%E3%81%A8%E3%81%8D
[map-mcp]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/skills-mcp-and-powers#mcp%25E3%2581%25A7%25E5%25BF%2585%25E8%25A6%2581%25E3%2581%25AA%25E5%25A4%2596%25E9%2583%25A8%25E3%2583%2587%25E3%2583%25BC%25E3%2582%25BF%25E3%2582%2592%25E8%25AA%25AD%25E3%2582%2580:~:text=MCP%E3%81%A7%E5%BF%85%E8%A6%81%E3%81%AA%E5%A4%96%E9%83%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E8%AA%AD%E3%82%80
[map-powers]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/skills-mcp-and-powers#power%25E3%2582%2592%25E3%2583%2581%25E3%2583%25BC%25E3%2583%25A0%25E3%2581%25B8%25E9%2585%258D%25E3%2582%258B:~:text=Power%E3%82%92%E3%83%81%E3%83%BC%E3%83%A0%E3%81%B8%E9%85%8D%E3%82%8B
[map-hooks]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#hook%25E3%2581%25AE%25E8%25B5%25B7%25E7%2582%25B9%25E3%2582%2592%25E5%2585%2588%25E3%2581%25AB%25E6%25B1%25BA%25E3%2582%2581%25E3%2582%258B:~:text=Hook%E3%81%AE%E8%B5%B7%E7%82%B9%E3%82%92%E5%85%88%E3%81%AB%E6%B1%BA%E3%82%81%E3%82%8B
[map-permissions]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#%25E6%2589%25BF%25E8%25AA%258D%25E3%2583%25A2%25E3%2583%25BC%25E3%2583%2589%25E3%2581%25A8%25E6%2593%258D%25E4%25BD%259C%25E3%2581%25AE%25E8%25A8%25B1%25E5%258F%25AF%25E3%2582%2592%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B:~:text=%E6%89%BF%E8%AA%8D%E3%83%A2%E3%83%BC%E3%83%89%E3%81%A8%E6%93%8D%E4%BD%9C%E3%81%AE%E8%A8%B1%E5%8F%AF%E3%82%92%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B
[map-sandbox]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#%25E8%25AA%25AD%25E3%2582%2581%25E3%2582%258B%25E3%2583%2595%25E3%2582%25A1%25E3%2582%25A4%25E3%2583%25AB%25E3%2581%25A8%25E5%25AE%259F%25E8%25A1%258C%25E3%2581%25A7%25E3%2581%258D%25E3%2582%258B%25E3%2582%25B3%25E3%2583%259E%25E3%2583%25B3%25E3%2583%2589%25E3%2582%2592%25E5%2588%25B6%25E5%25BE%25A1%25E3%2581%2599%25E3%2582%258B:~:text=%E8%AA%AD%E3%82%81%E3%82%8B%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E5%AE%9F%E8%A1%8C%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E5%88%B6%E5%BE%A1%E3%81%99%E3%82%8B
[map-location]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/delegation-and-environments#%25E3%2581%25A9%25E3%2581%2593%25E3%2581%25A7%25E3%2583%2595%25E3%2582%25A1%25E3%2582%25A4%25E3%2583%25AB%25E3%2581%25A8%25E3%2582%25B3%25E3%2583%259E%25E3%2583%25B3%25E3%2583%2589%25E3%2581%258C%25E5%258B%2595%25E3%2581%258F%25E3%2581%258B:~:text=%E3%81%A9%E3%81%93%E3%81%A7%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%8C%E5%8B%95%E3%81%8F%E3%81%8B
[map-case01]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B901-%25E7%25BF%258C%25E6%2597%25A5%25E3%2581%25AB%25E3%2582%25B3%25E3%2583%25BC%25E3%2583%2589%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E5%2586%258D%25E9%2596%258B%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B901%E3%80%80%E7%BF%8C%E6%97%A5%E3%81%AB%E3%82%B3%E3%83%BC%E3%83%89%E8%AA%BF%E6%9F%BB%E3%82%92%E5%86%8D%E9%96%8B%E3%81%99%E3%82%8B
[map-case02]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B902-%25E7%259F%259B%25E7%259B%25BE%25E3%2581%2597%25E3%2581%259F%25E4%25BB%2595%25E6%25A7%2598%25E3%2582%2592%25E5%25AE%259F%25E8%25A3%2585%25E5%2589%258D%25E3%2581%25AB%25E8%25A7%25A3%25E6%25B6%2588%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B902%E3%80%80%E7%9F%9B%E7%9B%BE%E3%81%97%E3%81%9F%E4%BB%95%E6%A7%98%E3%82%92%E5%AE%9F%E8%A3%85%E5%89%8D%E3%81%AB%E8%A7%A3%E6%B6%88%E3%81%99%E3%82%8B
[map-case05]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B905-%25E9%259A%259C%25E5%25AE%25B3%25E3%2583%25AD%25E3%2582%25B0%25E3%2581%25AE%25E4%25B8%2580%25E6%25AC%25A1%25E5%2588%2587%25E3%2582%258A%25E5%2588%2586%25E3%2581%2591%25E3%2582%2592%25E5%2586%258D%25E5%2588%25A9%25E7%2594%25A8%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B905%E3%80%80%E9%9A%9C%E5%AE%B3%E3%83%AD%E3%82%B0%E3%81%AE%E4%B8%80%E6%AC%A1%E5%88%87%E3%82%8A%E5%88%86%E3%81%91%E3%82%92%E5%86%8D%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B
[map-case09]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B909-%25E7%2594%25BB%25E9%259D%25A2%25E3%2581%25AE%25E5%25A4%2589%25E6%259B%25B4%25E5%25BE%258C%25E3%2581%2599%25E3%2581%2590%25E5%259B%259E%25E5%25B8%25B0%25E3%2582%2592%25E8%25A6%258B%25E3%2581%25A4%25E3%2581%2591%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B909%E3%80%80%E7%94%BB%E9%9D%A2%E3%81%AE%E5%A4%89%E6%9B%B4%E5%BE%8C%E3%81%99%E3%81%90%E5%9B%9E%E5%B8%B0%E3%82%92%E8%A6%8B%E3%81%A4%E3%81%91%E3%82%8B
[map-case10]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B910-%25E7%25B7%25A8%25E9%259B%2586%25E3%2581%25AE%25E6%2589%25BF%25E8%25AA%258D%25E3%2581%25A8%25E3%2583%2584%25E3%2583%25BC%25E3%2583%25AB%25E3%2581%25AE%25E8%25A8%25B1%25E5%258F%25AF%25E3%2582%2592%25E8%25A9%25A6%25E3%2581%2599:~:text=%E3%82%B1%E3%83%BC%E3%82%B910%E3%80%80%E7%B7%A8%E9%9B%86%E3%81%AE%E6%89%BF%E8%AA%8D%E3%81%A8%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AE%E8%A8%B1%E5%8F%AF%E3%82%92%E8%A9%A6%E3%81%99
[map-case11]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B911-%25E5%2588%259D%25E8%25A6%258B%25E3%2581%25AE%25E3%2583%25AA%25E3%2583%259D%25E3%2582%25B8%25E3%2583%2588%25E3%2583%25AA%25E3%2581%25A7%25E5%25AE%259F%25E8%25A1%258C%25E7%25AF%2584%25E5%259B%25B2%25E3%2582%2592%25E7%25B5%259E%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B911%E3%80%80%E5%88%9D%E8%A6%8B%E3%81%AE%E3%83%AA%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%81%A7%E5%AE%9F%E8%A1%8C%E7%AF%84%E5%9B%B2%E3%82%92%E7%B5%9E%E3%82%8B
[map-case12]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B912-%25E5%25A4%2589%25E6%259B%25B4%25E3%2582%2592%25E6%2588%25BB%25E3%2581%2599%25E3%2581%258B%25E3%2580%2581%25E4%25BC%259A%25E8%25A9%25B1%25E3%2581%25A0%25E3%2581%2591%25E3%2582%2592%25E5%2588%2586%25E3%2581%2591%25E3%2582%258B%25E3%2581%258B%25E9%2581%25B8%25E3%2581%25B6:~:text=%E3%82%B1%E3%83%BC%E3%82%B912%E3%80%80%E5%A4%89%E6%9B%B4%E3%82%92%E6%88%BB%E3%81%99%E3%81%8B%E3%80%81%E4%BC%9A%E8%A9%B1%E3%81%A0%E3%81%91%E3%82%92%E5%88%86%E3%81%91%E3%82%8B%E3%81%8B%E9%81%B8%E3%81%B6
[map-case14]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B914-%25E6%25AF%258E%25E5%259B%259E%25E5%2590%258C%25E3%2581%2598%25E5%259B%259E%25E5%25B8%25B0%25E3%2583%2586%25E3%2582%25B9%25E3%2583%2588%25E3%2582%2592workflows%25E3%2581%25AB%25E4%25BB%25BB%25E3%2581%259B%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B914%E3%80%80%E6%AF%8E%E5%9B%9E%E5%90%8C%E3%81%98%E5%9B%9E%E5%B8%B0%E3%83%86%E3%82%B9%E3%83%88%E3%82%92Workflows%E3%81%AB%E4%BB%BB%E3%81%9B%E3%82%8B
[map-case15]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B915-pr%25E5%2589%258D%25E3%2583%25AC%25E3%2583%2593%25E3%2583%25A5%25E3%2583%25BC%25E3%2581%25A7%25E6%258C%2587%25E6%2591%2598%25E3%2581%25A8%25E5%25B7%25AE%25E5%2588%2586%25E3%2582%2592%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B915%E3%80%80PR%E5%89%8D%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%81%A7%E6%8C%87%E6%91%98%E3%81%A8%E5%B7%AE%E5%88%86%E3%82%92%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B
[map-case16]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B916-ci%25E3%2581%25A8%25E5%2590%258C%25E3%2581%2598linux%25E3%2581%25A7%25E4%25B8%258D%25E5%2585%25B7%25E5%2590%2588%25E3%2582%2592%25E5%2586%258D%25E7%258F%25BE%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B916%E3%80%80CI%E3%81%A8%E5%90%8C%E3%81%98Linux%E3%81%A7%E4%B8%8D%E5%85%B7%E5%90%88%E3%82%92%E5%86%8D%E7%8F%BE%E3%81%99%E3%82%8B
[map-case17]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B917-ide%25E3%2582%2592%25E9%2596%2589%25E3%2581%2598%25E3%2581%259F%25E5%25BE%258C%25E3%2582%2582%25E8%25B5%25B0%25E3%2582%258B%25E6%25A4%259C%25E8%25A8%25BC%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B917%E3%80%80IDE%E3%82%92%E9%96%89%E3%81%98%E3%81%9F%E5%BE%8C%E3%82%82%E8%B5%B0%E3%82%8B%E6%A4%9C%E8%A8%BC%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B
[map-case18]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B918-%25E5%2588%25A5%25E7%25AB%25AF%25E6%259C%25AB%25E3%2581%25A7%25E8%25A8%25AD%25E5%25AE%259A%25E3%2581%25A8%25E8%25A8%2598%25E6%2586%25B6%25E3%2581%25AE%25E5%2587%25BA%25E6%2589%2580%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B918%E3%80%80%E5%88%A5%E7%AB%AF%E6%9C%AB%E3%81%A7%E8%A8%AD%E5%AE%9A%E3%81%A8%E8%A8%98%E6%86%B6%E3%81%AE%E5%87%BA%E6%89%80%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B
[map-case19]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B919-%25E7%25B5%2584%25E7%25B9%2594%25E3%2581%25A7%25E8%25A8%25B1%25E5%258F%25AF%25E3%2581%2595%25E3%2582%258C%25E3%2581%259F%25E4%25BD%25BF%25E3%2581%2584%25E6%2596%25B9%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B919%E3%80%80%E7%B5%84%E7%B9%94%E3%81%A7%E8%A8%B1%E5%8F%AF%E3%81%95%E3%82%8C%E3%81%9F%E4%BD%BF%E3%81%84%E6%96%B9%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B
[chapter-1]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/chat-and-sessions
[chapter-2]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/specs-and-tests
[chapter-3]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B906-%25E9%2595%25B7%25E3%2581%2584%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E7%25B6%259A%25E3%2581%2591%25E3%2580%2581%25E5%2588%25A5%25E3%2581%25AE%25E4%25BC%259A%25E8%25A9%25B1%25E3%2581%25A7%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E4%25BD%25BF%25E3%2581%2586:~:text=%E3%82%B1%E3%83%BC%E3%82%B906%E3%80%80%E9%95%B7%E3%81%84%E8%AA%BF%E6%9F%BB%E3%82%92%E7%B6%9A%E3%81%91%E3%80%81%E5%88%A5%E3%81%AE%E4%BC%9A%E8%A9%B1%E3%81%A7%E5%A5%BD%E3%81%BF%E3%82%92%E4%BD%BF%E3%81%86
[chapter-4]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B904-api%25E3%2581%25AE%25E5%25BF%259C%25E7%25AD%2594%25E8%25A6%258F%25E7%25B4%2584%25E3%2582%2592%25E3%2583%2581%25E3%2583%25BC%25E3%2583%25A0%25E3%2581%25A7%25E6%258F%2583%25E3%2581%2588%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B904%E3%80%80API%E3%81%AE%E5%BF%9C%E7%AD%94%E8%A6%8F%E7%B4%84%E3%82%92%E3%83%81%E3%83%BC%E3%83%A0%E3%81%A7%E6%8F%83%E3%81%88%E3%82%8B
[chapter-5]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/skills-mcp-and-powers
[chapter-6]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B907-issue%25E3%2581%25AE%25E7%258F%25BE%25E5%259C%25A8%25E3%2581%25AE%25E6%2583%2585%25E5%25A0%25B1%25E3%2582%2592chat%25E3%2581%25A7%25E8%25AA%25AD%25E3%2582%2580:~:text=%E3%82%B1%E3%83%BC%E3%82%B907%E3%80%80Issue%E3%81%AE%E7%8F%BE%E5%9C%A8%E3%81%AE%E6%83%85%E5%A0%B1%E3%82%92Chat%E3%81%A7%E8%AA%AD%E3%82%80
[chapter-7]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B908-%25E6%258E%25A5%25E7%25B6%259A%25E3%2581%25A8%25E5%25BC%2595%25E3%2581%258D%25E7%25B6%2599%25E3%2581%258E%25E3%2581%25AE%25E6%2589%258B%25E9%25A0%2586%25E3%2582%2592%25E5%2588%25A5%25E3%2583%2581%25E3%2583%25BC%25E3%2583%25A0%25E3%2581%25AB%25E9%2585%258D%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B908%E3%80%80%E6%8E%A5%E7%B6%9A%E3%81%A8%E5%BC%95%E3%81%8D%E7%B6%99%E3%81%8E%E3%81%AE%E6%89%8B%E9%A0%86%E3%82%92%E5%88%A5%E3%83%81%E3%83%BC%E3%83%A0%E3%81%AB%E9%85%8D%E3%82%8B
[chapter-8]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/delegation-and-environments
[chapter-9]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/verify-and-review
[chapter-10]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs
[chapter-11]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments
[chapter-12]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B913-%25E5%25BD%25B1%25E9%259F%25BF%25E7%25AF%2584%25E5%259B%25B2%25E3%2581%25AE%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E5%2588%25A5%25E6%258B%2585%25E5%25BD%2593%25E3%2581%25AB%25E9%25A0%25BC%25E3%2582%2580:~:text=%E3%82%B1%E3%83%BC%E3%82%B913%E3%80%80%E5%BD%B1%E9%9F%BF%E7%AF%84%E5%9B%B2%E3%81%AE%E8%AA%BF%E6%9F%BB%E3%82%92%E5%88%A5%E6%8B%85%E5%BD%93%E3%81%AB%E9%A0%BC%E3%82%80
[chapter-13]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety
[chapter-14]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr
[chapter-15]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails
[chapter-16]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations
[chapter-17]: https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B903-%25E5%25B0%258F%25E5%25A4%2589%25E6%259B%25B4%25E3%2581%25A8%25E4%25B8%258D%25E5%2585%25B7%25E5%2590%2588%25E3%2581%25AB%25E5%2590%2588%25E3%2581%2586spec%25E3%2582%2592%25E9%2581%25B8%25E3%2581%25B6:~:text=%E3%82%B1%E3%83%BC%E3%82%B903%E3%80%80%E5%B0%8F%E5%A4%89%E6%9B%B4%E3%81%A8%E4%B8%8D%E5%85%B7%E5%90%88%E3%81%AB%E5%90%88%E3%81%86Spec%E3%82%92%E9%81%B8%E3%81%B6
