---
title: "第10章　Skills・MCP・Powersをそれぞれ使って比べる"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 左下「文脈・ルール・学習」<br>下段中央「ツール・自動化・権限」 | Skills・内蔵ツール | 手元のログを読み、Skillの手順で一次切り分けを再現する。 [ケース05](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B905-%25E9%259A%259C%25E5%25AE%25B3%25E3%2583%25AD%25E3%2582%25B0%25E3%2581%25AE%25E4%25B8%2580%25E6%25AC%25A1%25E5%2588%2587%25E3%2582%258A%25E5%2588%2586%25E3%2581%2591%25E3%2582%2592%25E5%2586%258D%25E5%2588%25A9%25E7%2594%25A8%25E3%2581%2599%25E3%2582%258B) |
| 下段中央「ツール・自動化・権限」 | MCP／Tool Search | GitHub Issueの現在の情報を取得し、使われたツールを確認する。 [ケース07](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B907-issue%25E3%2581%25AE%25E7%258F%25BE%25E5%259C%25A8%25E3%2581%25AE%25E6%2583%2585%25E5%25A0%25B1%25E3%2582%2592chat%25E3%2581%25A7%25E8%25AA%25AD%25E3%2582%2580) |
| 下段中央「ツール・自動化・権限」 | Powers | 接続と引き継ぎ手順をまとめて配り、受け取り側で有効化と出力を確かめる。 [ケース08](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B908-%25E6%258E%25A5%25E7%25B6%259A%25E3%2581%25A8%25E5%25BC%2595%25E3%2581%258D%25E7%25B6%2599%25E3%2581%258E%25E3%2581%25AE%25E6%2589%258B%25E9%25A0%2586%25E3%2582%2592%25E5%2588%25A5%25E3%2583%2581%25E3%2583%25BC%25E3%2583%25A0%25E3%2581%25AB%25E9%2585%258D%25E3%2582%258B) |

![章の位置は 文脈・ルール・学習、ツール・自動化・権限。図の流れは ケース05。Skillで教材の合成ログを整理 → ケース07。MCPでGitHub Issueを読む → ケース08。未設定環境へPowerを導入 → 各ケースの証拠。元データ・ツール履歴・出力。](/images/kiro-ide-guide/figures/practice-integrations-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png)

3ケースは独立して始められます。ケース05は合成ログ、ケース07はGitHubのライブ接続、ケース08は同じ障害内容を固定した教材用Issueを使います。固定データを使うケース08では、チームへの配布と導入をサービスの認証条件から分けて比べられます。

## ケース05　障害ログの一次切り分けを再利用する

地図の左下「文脈・ルール・学習」からSkillの切り分け手順を読み、下段中央のツールでログと照合します。

**困りごと**　当番が交代するたびに、ログを読む手順や報告の様式を説明している。

**ケース05でSkillを呼ぶ画面。** Chatに`/`を入力すると候補が出ます。資料では`release-notes`を選んでいます。教材を用意した後は`incident-log`を探し、参照記録を確認します。

@[speakerdeck](5544e26070d94446a07f681e1bdaf295?slide=11)

*画面資料：[稲田大陸（AWS Japan）「Skill とカスタムエージェント」p. 11](https://speakerdeck.com/inariku/kiro-skills-and-custom-agents)*

新しく作った教材の `.kiro/skills/incident-log/SKILL.md` に、次を置きます。 [Agent Skills](https://kiro.dev/docs/cli/skills/)

~~~markdown
---
name: incident-log
description: 合成の障害ログを一次切り分けし、事実と次に確認することをまとめる。
---
1. 対象ログを読み、ERRORの時刻・行番号・内容を拾う。
2. node tools/report.mjs <対象ログ> で抽出結果を照合する。
3. 「確認した事実」「根拠行」「次に確認すること」の順で短いメモを作る。
4. ログから原因を断定できない部分は未確認と書く。
~~~

1. Chatで `fixtures/incident.log` の一次切り分けを依頼します。利用可能ならSkillのスラッシュコマンドで明示して呼び、推論・ツール履歴を見ます。
2. 一つ目のメモを `report-a.md` に保存します。新しいChatで `fixtures/incident-second.log` を渡し、同じ作業を依頼して `report-b.md` に保存します。両試行のファイル読取・シェル実行・メモ保存を履歴で確認します。
3. メモと元ログを見比べます。エラーはどちらもログの2行目にあります。incident.log は08:04:03 UTCの空SKU、incident-second.log は09:10:02 UTCの列数エラーです。

**合格条件**　入力が変わっても同じ3項目でまとまり、元の時刻・行番号・内容と一致します。Skillの適用表示か、Skillの読み取りとスクリプト実行の履歴を対応づけます。メモだけが得られて適用が確認できない場合は、Skillの挙動を未観測とします。教材の `npm run report` は一つ目のログから抽出できることを、Node.jsのテストで確認しています。

![二つの教材ログから抽出したエラーの行番号、時刻、内容](/images/kiro-ide-guide/figures/logs-evidence.jpg)
*教材付属スクリプトの実行結果です。メモができたら、左右に示した時刻・行番号・エラーの内容と照合します。*

## ケース07　Issueの現在の情報をChatで読む

地図の下段中央「ツール・自動化・権限」で、MCP接続とTool Searchを使ったIssueの読み取りを試します。

**困りごと**　IssueのURLは分かるので、ブラウザから内容を貼り付けずに最新情報を読みたい。

**ケース07で見るMCP Servers欄。** 設定を保存したら、左のKiroパネルでサーバーとツールの状態を確認します。資料の接続先は会議室台帳です。教材の手順では`github-issues`を探します。

@[speakerdeck](8ce7331cf8ed437cb1d5e70e637d2e21?slide=10)

*画面資料：[稲田大陸（AWS Japan）「MCP と Powers」p. 10](https://speakerdeck.com/inariku/kiro-mcp-and-powers)*

1. 検証用ワークスペースのMCP設定を開きます。下の例ではGitHub MCPのリモートサーバーを読み取り構成で使います。許可済みの教材リポジトリのみを対象に、GitHubでIssuesの読み取り権限を持つfine-grained PATを用意します。Kiroが継承できる環境変数 `KIRO_LAB_GITHUB_TOKEN` に秘密値を設定し、設定時にその変数の展開を許可します。値は教材ファイルやChatに書き込みません。サーバーの接続状態と使用可能ツールを確認します。リポジトリの境界はGitHub側のトークン権限で設定し、読み取りヘッダーで書き込みツールを外します。 [KiroのMCP設定](https://kiro.dev/docs/mcp/configuration/) · [GitHub MCP Serverの設定](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md)

~~~json
{
  "mcpServers": {
    "github-issues": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${KIRO_LAB_GITHUB_TOKEN}",
        "X-MCP-Toolsets": "issues",
        "X-MCP-Readonly": "true"
      }
    }
  }
}
~~~

2. 新しいChatで「このGitHub Issueの件名、本文に書かれた再現条件、最新の更新日時を教えて。IssueのURLを添えて」と依頼します。`github-issues` のIssue読取ツールの履歴で対象リポジトリとIssue番号を確認し、件名、本文、URLはブラウザで開いたIssueと照合します。更新日時は、同じIssueを返すGitHub REST APIの `updated_at` と見比べます。 [Get an issue](https://docs.github.com/en/rest/issues/issues#get-an-issue)
3. Tool Searchが使えるIDEでは、該当ツール定義の読み込みと呼び出しが確認できる場合に記録します。 [Kiro Tool Search](https://kiro.dev/docs/cli/mcp/tool-search/)

**合格条件**　MCPのIssue読取の記録があり、取得した情報と根拠URLが実データと一致します。UIにツール探索が出ない環境では、取得の成功と、Tool Searchの未観測をそれぞれ記録します。

## ケース08　接続と引き継ぎの手順を別チームに配る

地図の下段中央「ツール・自動化・権限」のPowersを入口に、MCP接続と、左下のSkillを別チームへ一緒に渡します。

**困りごと**　他のチームが当番を引き継いだときも、Issueの取得とメモ作成を同じ導入手順で始めたい。

Powerを一覧に追加した段階と、依頼に応じて有効になった段階を見分けます。文書を直す依頼ではIssueの取得が起きないことを見ます。障害調査の依頼では、有効になった後のツール履歴とSkillの参照を出力と照合します。

![ケース08の流れ。Powerを追加し、無関係な依頼とIssueの切り分け依頼を試して、有効化・MCP・Skill・メモを照合する](/images/kiro-ide-guide/figures/flow-power.png)

**ケース08のインストール画面。** 左端の稲妻付きアイコンでPowersを開きます。画面の`Available`と`Installed`を見分け、教材のフォルダを追加するときは`Add Custom Power`を選びます。

@[speakerdeck](8ce7331cf8ed437cb1d5e70e637d2e21?slide=20)

*画面資料：[稲田大陸（AWS Japan）「MCP と Powers」p. 20](https://speakerdeck.com/inariku/kiro-mcp-and-powers)*

新しい教材の `issue-intake-power/` に次のファイル一式が入っています。GitHubでの実務を想定した同じ障害内容を、Issue #42の固定スナップショットとして同梱します。ローカルの読み取り用MCPはその内容だけを返します。Node.js 24がKiroから `node` として起動できるようにします。 [Powerの作成](https://kiro.dev/docs/powers/create/) · [Agent Plugins仕様](https://agent-plugins.org/specification)

~~~text
issue-intake-power/
├── plugin.json
├── mcp.json
├── issue-server.mjs
├── issue.json
├── github-source.json
└── skills/
    └── incident-handoff/
        └── SKILL.md
~~~

~~~json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "issue-intake",
  "version": "1.0.0",
  "description": "固定した検証用Issueを読み、障害の引き継ぎを作る",
  "author": { "name": "教材チーム" },
  "keywords": ["issue triage", "障害切り分け"]
}
~~~

`mcp.json` は以下の内容です。`${PLUGIN_ROOT}` は対応クライアントがパッケージの配置先に展開します。ライブ接続の秘密値はパッケージに同梱しません。

~~~json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "issue-snapshot": {
      "type": "stdio",
      "command": "node",
      "args": ["${PLUGIN_ROOT}/issue-server.mjs"]
    }
  }
}
~~~

`skills/incident-handoff/SKILL.md` は次の内容です。

~~~markdown
---
name: incident-handoff
description: 教材用Issueを読み、障害切り分けの引き継ぎメモを作る。
---
まず get_issue_snapshot で指定のIssueを読む。
根拠URL、再現条件、次に集める証拠の順に書く。
記載のない情報は「未確認」と書く。Issueへの投稿はこの手順に含めない。
~~~

1. 個別のMCPとSkillが入っていない検証用プロファイルで、PowersパネルのAdd Custom Powerから`issue-intake-power/` フォルダを追加します。インストール済みのPowerの一覧に表示されることを確認します。固定Issueの取得には外部の認証は不要です。 [Powerのインストール](https://kiro.dev/docs/powers/installation/)
2. 新しいChatで「docs/imports.md にある説明文の言い回しを整えて」と依頼します。Powerの有効化とIssue取得が起きないことを対照として記録します。
3. 別のChatで「障害切り分け。Issue #42から引き継ぎメモを作って」と依頼します。関連時の有効化を確認した後、同梱MCPの接続状態、取得ツール `get_issue_snapshot` の呼び出し、同梱Skillの参照、出力を照合します。期待する内容は、サンプルURL `https://example.invalid/kiro-lab/issues/42`、「空SKUを含むCSV」、次に採取する「失敗時のログ」です。このURLはソースを区別するための合成データです。
4. 個別連携もPowerも未設定の第2の検証用プロフィールで、同じPowerを新規に導入します。接続設定や手順本文をワークスペースごとに貼り直さずに同じ判定を満たせるか確かめます。ライブ試行ではこちらの利用者として認証します。同梱Skillの参照表示か、同梱ファイルの読み取り履歴を記録します。メモだけが得られた場合は、対応するSkillの利用を未観測とします。

**ケース08で探す有効化の表示。** 公開デモのChatには`Activate`が出た後、同梱ツールの呼び出しが並びます。教材の試行では、同じ流れで`get_issue_snapshot`が使われた記録を探します。

@[speakerdeck](8ce7331cf8ed437cb1d5e70e637d2e21?slide=21)

*画面資料：[稲田大陸（AWS Japan）「MCP と Powers」p. 21](https://speakerdeck.com/inariku/kiro-mcp-and-powers)*

![ローカルMCPへの直接呼び出し。get_issue_snapshotが返したIssue 42の件名、空SKUを含むCSVで失敗する条件、失敗時のログが未添付という記録](/images/kiro-ide-guide/figures/mcp-evidence.jpg)
*教材付属のMCPをローカルで直接呼び出した結果です。手順3では、このデータがKiroのツール履歴にも出るかを確かめます。*

### 選択のための比較

3つの試行で同じIssue #42と同じ依頼を使い、設定ごとに新しいChatを始めます。単独MCPは `.kiro/settings/mcp.json` にサーバーを登録し、`command` に `node`、`args` に `issue-server.mjs` の実際の絶対パスを指定します。次の試行では同じSkillを `.kiro/skills/incident-handoff/SKILL.md` にコピーします。Power試行の前に単独設定とSkillを使わない新しいコピーへ切り替え、両者を同梱したPowerを有効にします。メモが合格なら、次に「別チームは何を設定するか」「手順が変わったとき何を更新するか」を比べます。実サービスへ切り替えるときは、導入先でもサービス側の認証と許可範囲を確認します。 [Powers](https://kiro.dev/docs/powers/) · [AWS Japanの設定ガイド](https://zenn.dev/aws_japan/articles/kiro-setup-after-onboarding)

### ライブのGitHub Issueも同じ手順で配る

新しい検証用プロフィールで、`gh` がKiroの実行環境から起動でき、教材のIssueを読むことが許可されたアカウントでGitHub CLIに認証済みであることを確認します。たとえば `gh api --method GET repos/your-org/kiro-lab/issues/42` で対象Issueを読めるかを確かめます。Powerへ資格情報を置きません。 [GitHub CLIの認証](https://cli.github.com/manual/gh_auth_login) · [GitHub CLIのAPI](https://cli.github.com/manual/gh_api)

1. 配布するPowerのコピーで、`github-source.json` の `owner`、`repository`、`number` をケース07と同じ教材用Issueに合わせます。`mcp.json` の引数を `["${PLUGIN_ROOT}/issue-server.mjs", "github"]` にし、その構成を導入します。アダプターは指定された1件をGETします。導入先の認証とリポジトリ側の読み取り範囲を確かめます。
2. ライブ比較の全試行で同じ `issue-server.mjs` をGitHubモードで使います。単独MCPの `args` は `["スクリプトの絶対パス", "github"]` にします。このMCP単独、同じSkillを個別追加、Powerへ同梱の3試行を、同じIssue・同じ読み取り範囲・新しいChatで比べます。ケース07の公式GitHub MCPはライブIssueと読み取り範囲を調べる独立実習です。ライブの再現条件と根拠URL、別の利用者が行った導入手順を記録します。GitHub CLIの認証やKiroの実行条件が揃わない場合、この比較は未実施です。

実機では、ケース07のGitHub接続とケース08のPowerインストール・関連時の有効化を、それぞれ対応するKiro IDE 1.xで観測します。教材用MCPサーバーへのローカルの直接呼び出しと、Kiro内での有効化は別の証拠として残します。
