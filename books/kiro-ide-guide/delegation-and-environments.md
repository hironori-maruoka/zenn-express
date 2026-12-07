---
title: "第6章　Workflows・エージェントの分担・実行場所"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 上段中央「仕様・作業の分担」 | [Workflows・工程別のセッション](#workflows%25E3%2581%25A7%25E7%25B9%25B0%25E3%2582%258A%25E8%25BF%2594%25E3%2581%2599%25E6%25A4%259C%25E8%25A8%25BC%25E3%2582%2592%25E5%25AE%259A%25E7%25BE%25A9%25E3%2581%2599%25E3%2582%258B) | 繰り返す検証を起動し、親Chatで全体の進捗、工程タブで並列実行や再実行の結果を確認する。 |
| 上段中央「仕様・作業の分担」 | [Custom Agents・Sub-agents](#%25E4%25B8%2580%25E5%25BA%25A6%25E3%2581%25A0%25E3%2581%2591%25E9%25A0%25BC%25E3%2582%2580%25E4%25BB%2595%25E4%25BA%258B%25E3%2581%25A8%25E3%2580%2581%25E4%25BD%2595%25E5%25BA%25A6%25E3%2582%2582%25E5%259B%259E%25E3%2581%2599%25E5%25B7%25A5%25E7%25A8%258B) | 再利用する担当の役割とツールを定義し、単発の調査を委譲して根拠を受け取る。 |
| 右上「検証・PR前レビュー」 | [Validation sub-agent（段階展開）](#%25E4%25B8%2580%25E5%25BA%25A6%25E3%2581%25A0%25E3%2581%2591%25E9%25A0%25BC%25E3%2582%2580%25E4%25BB%2595%25E4%25BA%258B%25E3%2581%25A8%25E3%2580%2581%25E4%25BD%2595%25E5%25BA%25A6%25E3%2582%2582%25E5%259B%259E%25E3%2581%2599%25E5%25B7%25A5%25E7%25A8%258B) | 元の依頼と変更内容の照合結果を読み、受け入れテストの結果も揃える。 |
| 右下「エージェントの実行場所」 | [Local・Remote SSH・Dev Containers・Cloud Sessions](#%25E3%2581%25A9%25E3%2581%2593%25E3%2581%25A7%25E3%2583%2595%25E3%2582%25A1%25E3%2582%25A4%25E3%2583%25AB%25E3%2581%25A8%25E3%2582%25B3%25E3%2583%259E%25E3%2583%25B3%25E3%2583%2589%25E3%2581%258C%25E5%258B%2595%25E3%2581%258F%25E3%2581%258B) | ファイルとコマンドをどこで動かすかを、環境の再現性や切断後の継続に合わせて選ぶ。 |

![章の位置は 仕様・作業の分担、エージェントの実行場所。図の流れは 作業を分ける。単発調査か反復検証か → 役割と順序を決める。Sub-agentまたはWorkflow → 実行先を選ぶ。Local・SSH・Container・Cloud → 結果を受け取る。根拠と候補コミット。](/images/kiro-ide-guide/figures/delegation-and-environments-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png) · [第11章のケース13・14](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr) · [第12章のケース16〜18](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments)

## 一度だけ頼む仕事と、何度も回す工程

親の会話で仕様を決めつつ「既存の呼び出し先を3つ探して根拠ファイルを示す」だけを別担当に任せるなら、Sub-agentが使えます。役割やツールを再利用したいならCustom Agentに定義します。Custom Agentの `resources` には、作業で必要なSteeringやSkillなどの参照を指定できます。調査担当が返すのは根拠と結論です。その結論を採用するかは親の会話で決めます。 [Custom agents](https://kiro.dev/docs/custom-agents/) · [Configuration reference](https://kiro.dev/docs/custom-agents/configuration-reference/)

対応環境では、Default Agentが変更を元の依頼に照らす **Validation sub-agent** を利用できます。段階展開で、起動条件は変更の規模や検証状況にもよります。対応アカウントでは依頼に呼び出しを含めることもできます。実際に何を確認したかを記録し、受け入れテストの結果も揃えます。 [Built-in agents](https://kiro.dev/docs/cli/chat/help-agent/#validation-sub-agent)

**委譲の最初の1回。** 親Chatで「`analyzeCsv` の呼び出し元だけを別担当に調査してもらい、変更せず、該当行と根拠を返して」と頼みます。親の結論と、担当が参照したファイルを照合します。この調査が1回で終わるなら [ケース13](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B913-%25E5%25BD%25B1%25E9%259F%25BF%25E7%25AF%2584%25E5%259B%25B2%25E3%2581%25AE%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E5%2588%25A5%25E6%258B%2585%25E5%25BD%2593%25E3%2581%25AB%25E9%25A0%25BC%25E3%2582%2580:~:text=%E3%82%B1%E3%83%BC%E3%82%B913%E3%80%80%E5%BD%B1%E9%9F%BF%E7%AF%84%E5%9B%B2%E3%81%AE%E8%AA%BF%E6%9F%BB%E3%82%92%E5%88%A5%E6%8B%85%E5%BD%93%E3%81%AB%E9%A0%BC%E3%82%80) です。複数の工程を毎回同じ順番で実行し、失敗時に戻すなら [ケース14](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B914-%25E6%25AF%258E%25E5%259B%259E%25E5%2590%258C%25E3%2581%2598%25E5%259B%259E%25E5%25B8%25B0%25E3%2583%2586%25E3%2582%25B9%25E3%2583%2588%25E3%2582%2592workflows%25E3%2581%25AB%25E4%25BB%25BB%25E3%2581%259B%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B914%E3%80%80%E6%AF%8E%E5%9B%9E%E5%90%8C%E3%81%98%E5%9B%9E%E5%B8%B0%E3%83%86%E3%82%B9%E3%83%88%E3%82%92Workflows%E3%81%AB%E4%BB%BB%E3%81%9B%E3%82%8B) へ進みます。

## Workflowsで繰り返す検証を定義する

Workflowsは、工程の順序、並列に動かす条件、繰り返す上限を表します。IDEでは対応アカウントでWorkspace Configurationから有効にし、新しいChatで依頼するか `/workflow-run` を使います。親チャットで進み具合を、工程タブで作業の詳細を確認します。 [Workflows](https://kiro.dev/docs/workflows/) · [Run and manage workflows](https://kiro.dev/docs/workflows/manage/)

[Workflowsを試す（ケース14）](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B914-%25E6%25AF%258E%25E5%259B%259E%25E5%2590%258C%25E3%2581%2598%25E5%259B%259E%25E5%25B8%25B0%25E3%2583%2586%25E3%2582%25B9%25E3%2583%2588%25E3%2582%2592workflows%25E3%2581%25AB%25E4%25BB%25BB%25E3%2581%259B%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B914%E3%80%80%E6%AF%8E%E5%9B%9E%E5%90%8C%E3%81%98%E5%9B%9E%E5%B8%B0%E3%83%86%E3%82%B9%E3%83%88%E3%82%92Workflows%E3%81%AB%E4%BB%BB%E3%81%9B%E3%82%8B)

### 工程別セッションで進行と結果を見る

**親Chatと工程タブ。** 親Chatの実行カードで全体の進み具合を見ます。工程を選ぶと、その工程だけの会話と実行記録が別タブで開きます。

@[speakerdeck](2e6fd6f472994d7b93b429732aea798e?slide=12)

*画面資料：[稲田大陸（AWS Japan）「長い仕事を任せる」p. 12](https://speakerdeck.com/inariku/kiro-long-running-work)*

商品CSVを検証するときは、修正担当と、候補を読み取り専用で検証する担当を分けられます。

1. 1つの候補コミットを固定する。
2. BOMあり・なしの回帰テストを別々の出力先で並列に実行する。
3. 両方が終わってから、失敗があれば修正担当へ返す。
4. 修正でコミットが変わったら新しいコミットで両方を再実行する。上限に達したら失敗として証拠を持ち帰る。

このように、工程単位の結果を同じ候補SHAで照合できます。チームで再利用するレシピの保存場所は `.kiro/workflows/` です。第11章のケース13・14で、単発委譲と繰り返す工程の両方を試します。 [Author workflows](https://kiro.dev/docs/workflows/authoring/)

## どこでファイルとコマンドが動くか

| 実行場所 | 選ぶ理由 |
| --- | --- |
| Local | 手元の編集・テスト・差分確認を同じワークスペースで行う |
| Remote SSH | 自社管理のLinuxホストにある環境を使う |
| Dev Containers | チームが定めたランタイムと依存関係を再現する。SSHホスト上でも開ける |
| Cloud Sessions | Kiro管理の隔離環境で作業を進め、クライアントを閉じた後に再接続する |

実行場所が変わると、端末の環境変数、ソースの配置、設定の出所、承認の方法が変わります。切断中の作業を検証したい場合は、同じセッションIDとバッチ実行IDで、切断から再接続の間の進捗ログを照合します。承認待ちの状態は実行継続と区別します。第12章のケース16〜19で環境と組織条件を確認します。 [Remote development](https://kiro.dev/docs/ide/remote-development/) · [Cloud Sessions](https://kiro.dev/docs/cloud-sessions/)
