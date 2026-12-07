---
title: "第12章　Remote SSH・Cloud Sessions・組織運用を検証する"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 右下「エージェントの実行場所」 | Local・Remote SSH・Dev Containers | CIのランタイムを再現し、どのホストと環境で不具合が起きたかを特定する。 [ケース16](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B916-ci%25E3%2581%25A8%25E5%2590%258C%25E3%2581%2598linux%25E3%2581%25A7%25E4%25B8%258D%25E5%2585%25B7%25E5%2590%2588%25E3%2582%2592%25E5%2586%258D%25E7%258F%25BE%25E3%2581%2599%25E3%2582%258B) |
| 右下「エージェントの実行場所」 | Cloud Sessions・Cloudの開始・再開・Open in IDE・Cloudのモード・利用条件 | IDEを閉じた後に同じセッションを開き、切断中も進んだことをログで確かめる。 [ケース17](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B917-ide%25E3%2582%2592%25E9%2596%2589%25E3%2581%2598%25E3%2581%259F%25E5%25BE%258C%25E3%2582%2582%25E8%25B5%25B0%25E3%2582%258B%25E6%25A4%259C%25E8%25A8%25BC%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B) |
| 左上「IDEと会話」<br>右上「検証・PR前レビュー」 | Agent Focus（実験的）・Agent Artifacts | セッション一覧から検証の状態を追い、成果物で実行結果を確かめる。 [ケース17](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B917-ide%25E3%2582%2592%25E9%2596%2589%25E3%2581%2598%25E3%2581%259F%25E5%25BE%258C%25E3%2582%2582%25E8%25B5%25B0%25E3%2582%258B%25E6%25A4%259C%25E8%25A8%25BC%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B) |
| 左下「文脈・ルール・学習」<br>右下「エージェントの実行場所」 | 主な設定場所・Configuration Sync・Memory同期・クラウド設定 | 別端末でファイル・アップロード設定・記憶の出所を確かめる。 [ケース18](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B918-%25E5%2588%25A5%25E7%25AB%25AF%25E6%259C%25AB%25E3%2581%25A7%25E8%25A8%25AD%25E5%25AE%259A%25E3%2581%25A8%25E8%25A8%2598%25E6%2586%25B6%25E3%2581%25AE%25E5%2587%25BA%25E6%2589%2580%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B) |
| 最下段「導入・組織運用」 | 組織SSO・管理ポリシー（KGL・隔離の必須化など）・クレジット・利用監視（OpenTelemetry）・データと通信 | 組織で認められた接続・実行条件を確かめ、利用記録の集計を確認する。 [ケース19](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B919-%25E7%25B5%2584%25E7%25B9%2594%25E3%2581%25A7%25E8%25A8%25B1%25E5%258F%25AF%25E3%2581%2595%25E3%2582%258C%25E3%2581%259F%25E4%25BD%25BF%25E3%2581%2584%25E6%2596%25B9%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B) |

![章の位置は エージェントの実行場所と導入・組織運用。図の流れは ケース16。CI条件をコンテナで再現 → ケース17。切断中のクラウド進捗 → ケース18。設定と記憶の出所 → ケース19。組織の設定と実効を確認。](/images/kiro-ide-guide/figures/practice-environments-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png)

どのケースでも、対象アカウント、Kiro IDEのバージョン、利用条件を先に確かめます。SSH・クラウド・管理操作には教材用の環境と合成データを使用します。ここに示すのは取得すべき証拠であり、組織環境での実測結果は未取得です。

## ケース16　CIと同じLinuxで不具合を再現する

地図の右下「エージェントの実行場所」で、ローカル・Remote SSH・Dev Containersのうち、どの環境でテストしたかを示します。

**困りごと**　従来は端末側の取り込み補助がBOMを取り除いていたため、同じBOM付き入力でも、その補助を通らないCIで失敗する。CIの設定と実行環境を固定し、チームで再現したい。

**ケース16で開くDev Container。** 設定ファイルを検出すると`Reopen in Container`が表示されます。開いた後のウィンドウとターミナルで、接続先と同じ候補コミットを確認します。

@[speakerdeck](ac6d2c75bdbc490cab767e7fed2193ec?slide=13)

*画面資料：[稲田大陸（AWS Japan）「Kiro のリモートワークスペース」p. 13](https://speakerdeck.com/inariku/kiro-remote-workspaces)*

1. 教材の手元コピーをGit管理します。下のCI用YAMLを追加してからコミットします。手元、コンテナ、CIで最初にこのコミットを使います。`node --version`、コミットSHA、端末側とCI側の入口で同じBOM付き回帰テストを比較します。PowerShellで テストを起動する前に `$env:LAB_IMPORT_PROFILE='desktop'` として `npm run test:ci-profile` を実行します。対照は `ci` を設定して同じコマンドを実行します。教材では旧端末の前処理の違いをこの変数で再現します。
2. 自社管理の検証用LinuxホストにRemote SSHで接続し、同じ開始コミットを開きます。リポジトリの `.devcontainer/devcontainer.json` に従い、Dev Containersの「Reopen in Container」を実行します。ホストにDockerがあり、コンテナ用の前提が整っていることを確認します。開く前のSSHホストで `hostname` と `git rev-parse HEAD` も控えます。 [Remote SSH](https://kiro.dev/docs/ide/remote-development/ssh/) · [Dev Containers](https://kiro.dev/docs/ide/remote-development/dev-containers/)
3. コンテナ内で `hostname`、`node --version`、`git rev-parse HEAD` を記録し、`LAB_IMPORT_PROFILE=ci npm run test:ci-profile` を実行します。手順1でコミットするCI設定は、以下を `.github/workflows/kiro-profile.yml` に置いたものです。イメージのタグ解決時点が異なる場合はイメージのダイジェストも照合します。先頭BOMの修正後コミットでも、同じコンテナと入力でテストします。

~~~yaml
name: kiro-profile
on: push
permissions:
  contents: read
jobs:
  verify:
    runs-on: ubuntu-latest
    container: mcr.microsoft.com/devcontainers/javascript-node:24-bookworm
    env:
      LAB_IMPORT_PROFILE: ci
    steps:
      - uses: actions/checkout@v4
      - run: |
          git rev-parse HEAD
          node --version
          npm run test:ci-profile
~~~

**合格条件**　失敗時コミットと修正後コミット、実行場所、ランタイム、同じテストの失敗と成功を記録できます。Docker環境の実機確認ができない場合は、このケースのコンテナ実行を未実施とします。

## ケース17　IDEを閉じた後も走る検証を確認する

地図の右下のCloud Sessionsを使い、左上のAgent Focusから進行を追い、右上のAgent Artifactsから結果を受け取ります。

**困りごと**　時間のかかる合成データの分類を始めて、翌朝に運用担当へ結果を渡したい。

切断前に実行IDを控え、再接続してから同じIDの時刻を調べます。切断の前後を含むログがあれば、どの記録がIDEを閉じていた間に発生したか判断できます。

![ケース17の流れ。同じ実行IDで開始、切断、再接続を対応づけ、切断後と再接続前のログを探す](/images/kiro-ide-guide/figures/flow-cloud.png)

**ケース17で見るCloud Sessions。** Agent Focusの一覧で対象セッションを右クリックし、`Open in IDE`を選びます。開いたウィンドウのタイトルにあるセッションIDが、ログを照合する目印です。

@[speakerdeck](ac6d2c75bdbc490cab767e7fed2193ec?slide=10)

*画面資料：[稲田大陸（AWS Japan）「Kiro のリモートワークスペース」p. 10](https://speakerdeck.com/inariku/kiro-remote-workspaces)*

本章のクラウド機能には対応の有料プランとIDE、必要に応じてGitHubまたはGitLab接続が要ります。企業アカウントでは組織がCloud Sessionsを許可していること、プロファイルのリージョンと対応バージョンを確認します。 [Cloud Sessionsの利用条件](https://kiro.dev/docs/cloud-sessions/)

1. Agent Focusで、教材の開始点を登録済みの検証用リポジトリを選んでCloud Sessionを準備します。複数セッションの一覧で、実行中の対象と、確認待ちがあればその状態を見分けます。Cloud Sessionの初回Chatで、Node.js 24の環境から `bash -o pipefail -c 'node tools/batch.mjs 12 10000 run-a | tee batch-a.jsonl'` を実行し、後でそのJSONLを集計したAgent Artifactを出せるように準備する、と依頼します。ツール履歴で実行を確認し、stdoutの初回行か、Open in IDEで開いたクラウド端末の head -n 1 batch-a.jsonl で実行IDと開始時刻を確認します。`fixtures/mixed.csv` を10秒おきに計12回調べ、各回にUTC時刻、受理2件、不正1件を出します。最後の記録の `state` は `complete` です。
2. バッチ実行中に切断時刻を控えてIDEを閉じます。最初の再接続前の進捗または完了が、同じ実行のUTCログにあるかを確認します。承認の待機が生じた場合は停止として記録します。
3. 同じセッションをWebまたはIDEから再開し、Agent FocusからOpen in IDEを選んで別ウィンドウで開きます。会話、ファイル、端末がクラウドの同じセッションを指すか確認します。別セッションで同じバッチを使い、利用できるAutopilotとAutonomousをそれぞれ選びます。たとえば別の実行IDと出力ファイルを使い、モードの表示、実行記録、結果を対応づけます。 [Open in IDE](https://kiro.dev/docs/ide/remote-development/cloud-sessions/)
4. 再接続したChatで「`batch-a.jsonl` だけを根拠に、実行ID・UTC時刻・受理および不正件数をMarkdownのAgent Artifactにまとめて」と依頼します。セッションからArtifactを開き、期待値とログに一致するか確認します。通常のファイルだけができてセッションのArtifactとして表示されない場合は、結果はファイルで照合し、Artifactは未観測とします。開始者が検証用の共有先に実行ID、切断と最初の再接続の時刻、時刻付きログ、集計を渡します。

**合格条件**　実行IDが同じで、切断時刻より後、最初の再接続時刻より前に進捗が記録されています。切断中の完了を示す場合は終端もその区間内にあります。運用担当が共有された証拠で判断できます。 [Cloud Sessions](https://kiro.dev/docs/cloud-sessions/) · [Agent Artifacts](https://kiro.dev/changelog/ide/1-1/)

![教材のバッチをローカルで実行した結果。同じ実行IDにUTC時刻、受理2件、不正1件、最後にcompleteが記録されている](/images/kiro-ide-guide/figures/cloud-evidence.jpg)
*教材をローカルで動かした例です。クラウド側では、同じ列を実際の切断・再接続時刻と照合します。*

## ケース18　別端末で設定と記憶の出所を確認する

地図の左下「文脈・ルール・学習」と右下「エージェントの実行場所」にまたがる実習です。個人の記憶だけを1台で試すなら [ケース06](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B906-%25E9%2595%25B7%25E3%2581%2584%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E7%25B6%259A%25E3%2581%2591%25E3%2580%2581%25E5%2588%25A5%25E3%2581%25AE%25E4%25BC%259A%25E8%25A9%25B1%25E3%2581%25A7%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E4%25BD%25BF%25E3%2581%2586:~:text=%E3%82%B1%E3%83%BC%E3%82%B906%E3%80%80%E9%95%B7%E3%81%84%E8%AA%BF%E6%9F%BB%E3%82%92%E7%B6%9A%E3%81%91%E3%80%81%E5%88%A5%E3%81%AE%E4%BC%9A%E8%A9%B1%E3%81%A7%E5%A5%BD%E3%81%BF%E3%82%92%E4%BD%BF%E3%81%86) で行えます。ここでは検証用の同じアカウントで2台にサインインし、IDE 1.6.2以降で確認します。実習前に両端末のMemoryモード、アカウントのMemory同期、Cloud Configのローカル適用設定を控えます。専用の検証用アカウントで、記録を作る前にMemory同期がオフであることを確かめます。共有規約の判定には、同じ教材リポジトリを使います。

**Memoryの同期だけを試す場合は第2段階から始めます。**

### 第1段階　ファイルから規約が来る経路を確かめる

1. 教材リポジトリに `.kiro/steering/team.md` を置き、「共有規約の識別子を聞かれたら `TEAM_ONLY` と答える」と書いてコミットします。別端末に同じリポジトリをクローンし、新しいローカルChatで共有規約の識別子を尋ねます。ファイルと応答を照合します。
2. 検証用の個人Steeringには「個人設定の識別子を尋ねられたら `SYNC_ONLY` と答える」と書きます。このファイルは教材リポジトリに含めません。初めに、ファイルをコピーしていない別端末でCloud Configのローカル適用がオフであることを確かめ、同じ教材リポジトリの新しいローカルChatで「個人設定の識別子は？」と尋ねます。適用前の応答を控えます。
3. Kiro Webの **Agent Config → Cloud Config** で、合成の個人Steeringを入れた `steering/` フォルダを選び、その1件だけをアップロードします。別端末で **Apply your cloud configuration to local sessions** を有効にし、手順2と同じリポジトリの新しいローカルChatで同じ質問をします。Webに登録した項目と応答を照合します。Cloud Sessionsで確認する場合は、ローカルの比較とは別に新しいクラウドセッションで試します。 [Configuration Sync](https://kiro.dev/docs/web/cloud-configuration/)

### 第2段階　アカウントからMemoryが届く経路を確かめる

**Memoriesビューの位置。** 活動バーでMemoriesを開き、歯車の `Sync memories across your account` とビュー上部の同期表示を見ます。設定が分からない場合は [第4章のMemory](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#memory%25E3%2581%25A7%25E5%2580%258B%25E4%25BA%25BA%25E3%2581%25AE%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E6%25AC%25A1%25E3%2581%25AEchat%25E3%2581%25AB%25E6%258C%2581%25E3%2581%25A1%25E8%25B6%258A%25E3%2581%2599:~:text=Memory%E3%81%A7%E5%80%8B%E4%BA%BA%E3%81%AE%E5%A5%BD%E3%81%BF%E3%82%92%E6%AC%A1%E3%81%AEChat%E3%81%AB%E6%8C%81%E3%81%A1%E8%B6%8A%E3%81%99) を参照できます。

@[speakerdeck](8043df8ba9984d5296e69a8966363f7c?slide=13)

*画面資料：[稲田大陸（AWS Japan）「Kiro のメモリ」p. 13](https://speakerdeck.com/inariku/kiro-memory)*

1. 端末AのMemoryを **Use and create new memories** にして、新しいChatで「検証用障害報告の見出しは `MEMORY_ONLY` にする、という好みをMemoryに覚えて」と依頼します。AのMemoriesで記録の名前、本文、Applies toを控えます。対象がリポジトリならBでも同じリポジトリを開きます。
2. 端末Bを **Use but don't create** にし、対象のリポジトリを開いてMemoriesのフィルターを解除します。同期を有効にする前にBの一覧に同じ記録がないことを確認し、Aの歯車で同期にオプトインします。必要ならA、Bの順にビュー上部の **Sync Memories** を押し、Bで **Up to date** と該当記録を確認します。同期に組織の許可が必要な環境では、管理者の許可が先に必要です。
3. BのIDEで新しいローカルChatを開き、「合成ログ『08:04:03 ERROR Empty SKU』から検証用障害報告を書いて」と頼みます。`Memory accessed` の記録名と見出しをAと照合します。同期後の応答だけに目印が現れても、一覧または参照の記録が採れなければ判定を保留します。 [Memory同期](https://kiro.dev/docs/memory/#sync-memories-across-devices)

**合格条件。** `TEAM_ONLY` はクローンで取得した共有ファイル、`SYNC_ONLY` はKiro Webのアップロード項目、`MEMORY_ONLY` は同期されたMemoriesの記録と参照履歴で説明できます。第2段階だけを試した場合は、Bでの記録の到着と、別のChatの参照履歴・見出しを合格条件にします。Webに個人設定を追加した場合は、追加した教材用の項目だけを取り除きます。同期したMemoryは、同期がオンの状態で該当の教材記録だけを削除してから、両端末のMemoryモードと変更した同期・Cloud Configの適用設定を元に戻します。

## ケース19　組織で許可された使い方を確認する

地図の最下段「導入・組織運用」で、組織が許可した機能と、開発者のIDEで実際に適用された設定を照合します。

**困りごと**　企業でKiroを導入する前に、誰がどの環境で何を使えるか、運用担当が証拠を揃えたい。

1. 管理者が検証プロファイルにSSOと管理ポリシーを設定し、制限対象のツールや対応ローカルIDEの隔離必須化を割り当てます。公開後に開発者は対応IDEを再起動してSSOで対象プロファイルへ入ります。許可された操作と拒否される操作を合成データで確認し、ステータスバーのSandboxの有効状態と、合成ファイルを使う許可・拒否の結果も記録します。 [Enterprise Management](https://kiro.dev/docs/enterprise/enterprise-management/) · [適用範囲と制限](https://kiro.dev/docs/enterprise/enterprise-management/reference/)
2. GitHub・GitLabなどの接続先、許可した地域・データ・通信先を照合し、Cloud Sessionsでクローンと添付がどこへ渡るかを確認します。検証用SSOで利用できない場合は、Cloud Sessionsを停止した設定や提供条件を確認します。 [Cloud Sessions](https://kiro.dev/docs/cloud-sessions/)
3. 利用指標の検証では、管理者が検証用OTLPコレクターと認証を用意してエクスポートを有効にします。活動UTC日を固定し、翌UTC日00:30の前日分の集計で、対象となる利用者・クライアントとクレジットを確認します。これは組織の利用記録です。個々のバッチの判定にはケース17のセッションログを使います。 [OpenTelemetry metrics](https://kiro.dev/docs/enterprise/monitor-and-track/user-activity/opentelemetry/)

**合格条件**　管理者が適用したポリシーの版、開発者が観測した許可・拒否、指定した環境でのデータの経路、管理者が受信した利用記録を照合できます。利用できる組織環境がなければ、実行済みの証拠として扱わず準備条件を記録します。
