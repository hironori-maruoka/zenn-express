---
title: "第11章　Workflows・委譲・Kiro reviewerでPR前の検証を試す"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 上段中央「仕様・作業の分担」 | Workflows・工程別のセッション | 回帰テストを二系統で回し、工程タブから同じ候補コミットの結果を揃える。 [ケース14](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B914-%25E6%25AF%258E%25E5%259B%259E%25E5%2590%258C%25E3%2581%2598%25E5%259B%259E%25E5%25B8%25B0%25E3%2583%2586%25E3%2582%25B9%25E3%2583%2588%25E3%2582%2592workflows%25E3%2581%25AB%25E4%25BB%25BB%25E3%2581%259B%25E3%2582%258B) |
| 上段中央「仕様・作業の分担」<br>右上「検証・PR前レビュー」 | Custom Agents・Sub-agents・Validation sub-agent（段階展開） | 影響範囲の調査を読取担当に委譲し、返された根拠を実ファイルと照合する。 [ケース13](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B913-%25E5%25BD%25B1%25E9%259F%25BF%25E7%25AF%2584%25E5%259B%25B2%25E3%2581%25AE%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E5%2588%25A5%25E6%258B%2585%25E5%25BD%2593%25E3%2581%25AB%25E9%25A0%25BC%25E3%2582%2580) |
| 右上「検証・PR前レビュー」 | Kiro reviewer（有料Preview）・All pull requests・Fix until clean・指摘への対応・引き渡す証拠 | レビューの起動条件を比較し、人が採用した差分・テスト・CI結果を揃える。 [ケース15](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B915-pr%25E5%2589%258D%25E3%2583%25AC%25E3%2583%2593%25E3%2583%25A5%25E3%2583%25BC%25E3%2581%25A7%25E6%258C%2587%25E6%2591%2598%25E3%2581%25A8%25E5%25B7%25AE%25E5%2588%2586%25E3%2582%2592%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B) |

![章の位置は 仕様・作業の分担、検証・PR前レビュー。図の流れは ケース13。単発調査を別担当へ → ケース14。同じ候補を二系統で検証 → ケース15。Reviewerの起動を比較 → 引き渡す証拠。採用SHA・テスト・CI。](/images/kiro-ide-guide/figures/practice-workflows-and-pr-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png)

ここでは一度だけ頼む調査、毎回回す検証、PR前のレビューを、別々の開始点から試します。外部のPRを使うケースでは、教材専用のGitリポジトリを使ってください。

## ケース13　影響範囲の調査を別担当に頼む

地図の上段中央「仕様・作業の分担」で、Custom Agentに調査を委譲して、根拠が親の会話に届くことを確かめます。

**困りごと**　親のチャットで実装方針を考えている。呼び出し元の調査だけを担当者に分けたい。

**ケース13で見る委譲の記録。** 公開デモでは、親Chatに別担当の名前と、その呼び出しを確認するカードが出ています。ケース13は同じ位置で`catalog-reader`への委譲を確認します。

@[speakerdeck](5544e26070d94446a07f681e1bdaf295?slide=24)

*画面資料：[稲田大陸（AWS Japan）「Skill とカスタムエージェント」p. 24](https://speakerdeck.com/inariku/kiro-skills-and-custom-agents)*

1. 新しい教材に、調査担当のCustom Agentを追加します。名前を `catalog-reader` とし、役割を「対象関数の定義・呼び出し元・根拠行を返す。ファイル編集は行わない」とします。ツールは読取系に絞り、調査ルールを参照したい場合は `resources` に `file://docs/imports.md` のように指定します。 [Custom Agentの設定](https://kiro.dev/docs/custom-agents/configuration-reference/)
2. 親Chatで「`catalog-reader` に `analyzeCsv` を使う箇所を一度だけ調査させ、サーバーとテストの呼び出し元を、ファイル・該当行付きで返して」と依頼します。委譲が起きた会話と親の回答を見比べます。
3. 提供アカウントでは、別の教材でDefault Agentにルート、サーバー、テストにまたがる小変更を依頼し、Validation sub-agentの呼び出しも指定します。元の依頼とエージェントが照合した結果を確認します。段階展開のため、実行記録が出ない環境では未観測とします。 [Built-in agents](https://kiro.dev/docs/cli/chat/help-agent/#validation-sub-agent)

**合格条件**　子の調査の根拠が親に届き、実ファイルの定義と呼び出し元に一致します。読取担当の有効ツール一覧に書き込み・シェルがないことを確かめます。権限を対照するため、合成マーカーへの編集を依頼し、適用されず、Git差分も生じていないことを記録します。Validation sub-agentを観測した場合は、照合した項目を記録し、独立した受け入れテストも実行します。

## ケース14　毎回同じ回帰テストをWorkflowsに任せる

地図の上段中央のWorkflowsで二つの検証を分け、右上「検証・PR前レビュー」で結果と候補コミットを照合します。

[Workflowsの仕組みと起動方法](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/delegation-and-environments#workflows%25E3%2581%25A7%25E7%25B9%25B0%25E3%2582%258A%25E8%25BF%2594%25E3%2581%2599%25E6%25A4%259C%25E8%25A8%25BC%25E3%2582%2592%25E5%25AE%259A%25E7%25BE%25A9%25E3%2581%2599%25E3%2582%258B:~:text=Workflows%E3%81%A7%E7%B9%B0%E3%82%8A%E8%BF%94%E3%81%99%E6%A4%9C%E8%A8%BC%E3%82%92%E5%AE%9A%E7%BE%A9%E3%81%99%E3%82%8B)

**困りごと**　修正候補のたびに、BOMあり・なしの検証と、失敗時の再実行を手作業で回している。

親Chatの進行と、個別の工程が実際に読んだ候補を照合します。再実行した場合は、二つの工程がどちらも修正後のSHAを使ったかを追います。

![ケース14の流れ。同じ候補SHAで通常入力とBOM付き入力を並列検証する。両方成功なら終了。失敗したら、試行が残っている場合は修正後のSHAで両方を再実行し、上限なら失敗の記録を残して終了する](/images/kiro-ide-guide/figures/flow-workflow.png)

**ケース14で見るステップの一覧。** 公開デモの実行グラフでは、二つのレビュー工程が並んでいます。ケース14では、この位置で通常入力とBOM付き入力の検証がそれぞれ走ったことを確認します。

@[speakerdeck](2e6fd6f472994d7b93b429732aea798e?slide=11)

*画面資料：[稲田大陸（AWS Japan）「長い仕事を任せる」p. 11](https://speakerdeck.com/inariku/kiro-long-running-work)*

新しい教材をGit管理し、コミットします。最初に `npm test` と `npm run test:bom` の結果を採ります。Workflowsが表示されるアカウントでWorkspace Configurationから有効にし、新しいChatを開きます。 [Workflows](https://kiro.dev/docs/workflows/)

> CSV回帰検証のWorkflow案を作ってください。候補コミットのSHAを先に記録してください。BOMありは npm run test:bom、通常入力は npm test を、同じソースの別々のログ先で並列に検証します。検証側はソースを書き換えず、両方の結果が揃った後だけ修正担当が更新します。SHAが変われば二系統とも新しいSHAで実行してください。上限は2回です。両方成功したSHAか、上限で残った失敗の証拠を返してください。

1. チャットで提示された工程の順序と担当を確認します。保存して繰り返し使う場合は `.kiro/workflows/` のレシピを使い、開始前に公式手順の `validate_workflow` による検証を依頼します。 [Author workflows](https://kiro.dev/docs/workflows/authoring/)
2. 検証済みレシピと必要なエージェント定義を実行前にコミットします。初回も再試行も、各担当の検証用チェックアウトを候補SHAへ揃えます。テスト担当のソースを読み取り専用にします。たとえば別の読取専用チェックアウトを使い、テストのDBや一時出力がある場合は担当ごとに分けます。役割とツールの設定に加え、ソース領域の合成マーカーへの書き込みが拒否され、差分が残らないことも確認します。
3. 設定とレシピの検証が済んだら、新しいChatで保存したレシピを指定して実行を依頼するか、スラッシュメニューで /workflow-run を選んで起動します。進行状況は親Chatで、許可カードが表示された場合は、承認する内容を確認してAllowを選びます。各コマンドの結果は工程タブで確認します。修正担当がコミットしたうえで、両テスト担当は実行直前の `git rev-parse HEAD` と `git status --porcelain` を記録します。ログの書き出し先は検証用の作業ツリー外に置きます。二系統の終了コードと再試行回数を控えます。

**合格条件**　両担当で実行直前のSHAが同じ、作業ツリーがクリーン、二系統が成功という三条件が揃えば完了です。上限まで揃わなければ失敗の証拠を持ち帰ります。Workflowsの利用条件を満たさない場合も、同じ判定を手動で取れます。その場合はWorkflowsの挙動を未実施として扱います。 [Run and manage workflows](https://kiro.dev/docs/workflows/manage/)

## ケース15　PR前レビューで指摘と差分を確かめる

地図の右上「検証・PR前レビュー」で、Kiro reviewerの指摘、採用した差分、CIの最終SHAを揃えます。

**困りごと**　レビュー担当に、仕様、差分、検証結果を一緒に渡したい。

利用対象のKiro reviewer（有料Preview）を設定で有効にし、ウィンドウを再読み込みします。検証用差分の開始点は、第9章に記載した422への修正を適用し、`npm test` と `npm run test:api` が通るコミットです。そこから空白だけのSKUも422にする要件を明記し、比較用の差分で既存の空白チェックだけを外すと、その未検査の入力が回帰候補になります。各モードの観察後、採用前に空白だけのSKUの回帰テストを追加し、同じ要件を確認します。同じ開始コミットを起点に、比較用の同じ差分を各検証ブランチに作り、モードを切り替えます。手動で `#Git Diff` を渡す試行では、差分を未コミットのまま残すか、比較先となるコミットと差分を明示します。 [Kiro reviewer Preview](https://kiro.dev/changelog/ide/introducing-kiro-reviewer-preview/)

| 試行 | 操作と観測 |
| --- | --- |
| Only when asked | `#Git Diff` を添え、Chatでレビューを依頼する。出た指摘を読み、Fix・Accept as is・Respondの採否と理由を記録する。 |
| All pull requests | Kiroに教材用ブランチのpushかPR作成を依頼し、その直前のレビューを記録する。 |
| Fix until clean | 教材用のPR作成をKiroに依頼する。阻害指摘が出た回では、修正、再レビュー、阻害解消後のPR作成の順を記録する。 |

阻害指摘の有無を試行ごとに記録します。阻害指摘が出なかった回は、修正と再レビューを未観測にします。採用差分がレビュー中に変わったら、最終コミットで同じテストを再実行します。CIの証拠も、クリーンな作業ツリーで実行した同じSHAに対応づけます。

検証用GitHubリポジトリでCIも確認する場合は、次を `.github/workflows/kiro-lab.yml` に置きます。教材用ブランチにpushした際のCIを確認し、PRが指す最終SHAに対応する実行を選びます。 [actions/checkout](https://github.com/actions/checkout)

~~~yaml
name: kiro-lab
on: push
permissions:
  contents: read
jobs:
  verify:
    runs-on: ubuntu-latest
    container: mcr.microsoft.com/devcontainers/javascript-node:24-bookworm
    steps:
      - uses: actions/checkout@v4
      - run: |
          git rev-parse HEAD
          node --version
          npm test
          npm run test:api
~~~

**合格条件**　PRを受け取る人が、仕様、変更範囲、最終SHAに対するテストとCI、未確認事項をたどれます。自動レビューの利用条件を満たさないときも、この引き渡しは人の差分確認で実践できます。
