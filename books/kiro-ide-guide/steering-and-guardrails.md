---
title: "第4章　Steering・Memories・Hooks・権限を使い分ける"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 左下「文脈・ルール・学習」 | [Steering・AGENTS.md・主な設定場所](#%25E5%2590%258C%25E3%2581%2598%25E6%258C%2587%25E6%2591%2598%25E3%2582%2592%25E7%25B9%25B0%25E3%2582%258A%25E8%25BF%2594%25E3%2581%2599%25E3%2581%25A8%25E3%2581%258D%25E3%2581%25AFsteering) | チームの規約を共有し、どのファイルや依頼で読まれるかを決める。 |
| 左下「文脈・ルール・学習」 | [Memories・Compaction・Memory同期](#memory%25E3%2581%25A7%25E5%2580%258B%25E4%25BA%25BA%25E3%2581%25AE%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E6%25AC%25A1%25E3%2581%25AEchat%25E3%2581%25AB%25E6%258C%2581%25E3%2581%25A1%25E8%25B6%258A%25E3%2581%2599) | Memoryを有効にして好みを1件登録し、新しいChatで参照を確かめる。同じChatを続けるCompactionや端末間の同期も見分ける。 |
| 下段中央「ツール・自動化・権限」 | [Hooks](#hook%25E3%2581%25AE%25E8%25B5%25B7%25E7%2582%25B9%25E3%2582%2592%25E5%2585%2588%25E3%2581%25AB%25E6%25B1%25BA%25E3%2582%2581%25E3%2582%258B) | 保存などのイベントを起点に検査を実行し、発火と結果を確認する。 |
| 下段中央「ツール・自動化・権限」 | [権限・Supervised（ローカル）・Accept file changes・Autopilot表示・Approve for me（有料・対象環境）](#%25E6%2589%25BF%25E8%25AA%258D%25E3%2583%25A2%25E3%2583%25BC%25E3%2583%2589%25E3%2581%25A8%25E6%2593%258D%25E4%25BD%259C%25E3%2581%25AE%25E8%25A8%25B1%25E5%258F%25AF%25E3%2582%2592%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B) | 編集の適用方法と、個々のツール操作に対する許可・確認・拒否を選ぶ。 |
| 下段中央「ツール・自動化・権限」 | [Workspace Trust・.kiroignore・Local command sandbox](#%25E8%25AA%25AD%25E3%2582%2581%25E3%2582%258B%25E3%2583%2595%25E3%2582%25A1%25E3%2582%25A4%25E3%2583%25AB%25E3%2581%25A8%25E5%25AE%259F%25E8%25A1%258C%25E3%2581%25A7%25E3%2581%258D%25E3%2582%258B%25E3%2582%25B3%25E3%2583%259E%25E3%2583%25B3%25E3%2583%2589%25E3%2582%2592%25E5%2588%25B6%25E5%25BE%25A1%25E3%2581%2599%25E3%2582%258B) | 信頼できる範囲、読ませるファイル、シェルの実行環境を設定する。 |
| 最下段「導入・組織運用」 | [管理ポリシー（KGL・隔離の必須化など）](#%25E8%25AA%25AD%25E3%2582%2581%25E3%2582%258B%25E3%2583%2595%25E3%2582%25A1%25E3%2582%25A4%25E3%2583%25AB%25E3%2581%25A8%25E5%25AE%259F%25E8%25A1%258C%25E3%2581%25A7%25E3%2581%258D%25E3%2582%258B%25E3%2582%25B3%25E3%2583%259E%25E3%2583%25B3%25E3%2583%2589%25E3%2582%2592%25E5%2588%25B6%25E5%25BE%25A1%25E3%2581%2599%25E3%2582%258B) | 管理者が定めるツールや隔離の条件を、開発端末での動作と照合する。 |

![章の位置は文脈・ルール・学習とツール・自動化・権限。規約を渡して操作を提案し、許可なら差分やログ、確認なら操作カード、拒否なら実行されなかった記録を確かめる。](/images/kiro-ide-guide/figures/steering-and-guardrails-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png) · [第9章のケース04・06・09〜12](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety)

## 同じ指摘を繰り返すときはSteering

**Kiroパネルで設定を探す。** Specs、Agent Hooks、Agent Steering & Skillsを左の同じパネルから開けます。Steeringの`Workspace`が、このリポジトリの規約を確認する場所です。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa?slide=9)

*画面資料：[稲田大陸（AWS Japan）「Kiro IDE 入門」p. 9](https://speakerdeck.com/inariku/kiro-ide-intro)*

APIの入力エラーを共通形式にしたいなら、その規約をリポジトリの `.kiro/steering/` に置けます。`fileMatch` でルートのパスを指定すると、ルートを扱うときに必要な規約を渡せます。ワークスペース共通の作業入口は `AGENTS.md` に書き、チーム共有の設定と個人の `~/.kiro/` を意識して配置します。 [Steering](https://kiro.dev/docs/steering/)

| 渡したいもの | 選ぶ機能 | 例 |
| --- | --- | --- |
| 毎回守る規約や対象ファイル固有の方針 | Steering、AGENTS.md | エラー形式、テストコマンド |
| 場面ごとに呼び出す定型手順 | Skill | 障害ログから根拠と次の確認事項を作る |
| 同じ長い会話の続きに必要な要点 | Compaction | 調査した仮説と残件 |
| 別の会話にも引き継ぎたい仕事上の好み | Memory | 報告に根拠行を添える |

## Memoryで個人の好みを次のChatに持ち越す

たとえば、障害報告のたびに「最初にログの根拠を挙げて」と伝えているとします。その好みをMemoryに1件残すと、新しいChatで似た仕事を頼んだときにKiroが参照できます。覚えた内容は、題名・要約・本文を持つ個別の記録です。レポート形式がチームの標準なら、レビューできるよう共有Steeringへ書きます。 [Memoryのしくみ](https://kiro.dev/docs/memory/) · [Steering](https://kiro.dev/docs/steering/)

![Memoryの流れ。同じ端末のChat Aで記録し、Memoriesで中身を確認し、別のChat BでMemory accessedを確認する。別端末へはアカウント同期が必要。](/images/kiro-ide-guide/figures/memory-flow.png)

### IDEで有効にする

Kiro IDE 1.5.11以降は、左端の活動バーで **Memories** を開き、ビュー上部の歯車から次のモードを選びます。アイコンを見つけにくければ、コマンドパレットで `Kiro: Change Memory Setting` を探します。モードを変更した後は新しいChatを開きます。設定はユーザー単位なので、この実習では検証用の環境を使います。 [Memoryの設定](https://kiro.dev/docs/memory/#control-learning-and-recall)

| モード | できること | 選ぶ場面 |
| --- | --- | --- |
| Use and create new memories | 既存の記録を使い、自動または依頼に応じて学習する | 好みを登録し、次のChatで試す |
| Use but don't create | 既存の記録を参照する | 学習を止めて、いまある記録だけを使う |
| Don't use | Memoryを参照しない。既定値 | 記録が効いていない状態と比較する |

:::details Memoriesビューの設定画面を見る

左側のIDE画面に、利用モードと同期の項目が写っています。

@[speakerdeck](8043df8ba9984d5296e69a8966363f7c?slide=13)

*画面資料：[稲田大陸（AWS Japan）「Kiro のメモリ」p. 13](https://speakerdeck.com/inariku/kiro-memory)*

:::

### 1件登録して、参照されたかを確かめる

1. 信頼済みの教材ワークスペースを開き、`Use and create new memories` を選びます。新しいChatで「このリポジトリの検証用障害報告は、見出しを『証拠カード7』にして、根拠、未確認、次の確認の順に書くという好みを、Memoryに覚えてください」と頼みます。
2. Chatの `Memory created` を開き、記録名を選びます。Memoriesビューからも検索できます。**Content** にその見出しと順番があるか、**適用範囲** を見ます。リポジトリ名が付いた記録はそのリポジトリ、Globalの記録はすべてのワークスペースが対象です。記録があることをここで確認してから次へ進みます。
3. 同じリポジトリで **別の新しいChat** を開き、「合成ログ `08:04:03 ERROR Empty SKU` をもとに、このリポジトリの検証用障害報告を書いて」と頼みます。Chatに `Memory accessed` が出たら開き、手順2の記録名かを確認します。報告の見出しと順序も照合します。

**判定。** `Memory created` と一覧は保存の証拠です。別のChatの `Memory accessed` は、その仕事で参照した証拠です。文面だけが期待と一致した場合は、Memoryが使われたかを保留します。保存できない場合はモード、Chatを開いた時点、Workspace Trustを確認します。保存済みで参照されないときは、対象リポジトリ、Applies to、依頼と記録の関連性を確かめます。 [セッションでMemoryの利用を見る](https://kiro.dev/docs/memory/#see-memory-in-a-session)

### 記録を探す、直す、消す

一覧を題名・要約で検索し、TypeとApplies toで絞れます。たとえば **Preference** は「根拠を先に」、**Fact** は「このリポジトリの統合テストには起動前のデータ投入が要る」です。内容が古くなったら、作成可能なモードと信頼済みワークスペースで、該当の記録名を明示してChatで更新を頼みます。不要になった教材用の記録は、一覧または記録タブの **Delete** から削除できます。 [記録の見方と編集](https://kiro.dev/docs/memory/#review-what-kiro-remembers)

### 別端末へ持っていくとき

1台で試す間はローカルMemoryだけで進められます。別端末と共有する場合は、IDE 1.6.2以降の **Memories → 歯車 → Sync memories across your account** を使います。同期はアカウント単位で、各端末でMemoryを使う設定が必要です。別端末では **Up to date** と記録一覧を確認し、次の新規Chatで参照を試します。同期しても、記録の適用範囲は維持されます。組織管理下で `Managed by your organization` と出た場合は、組織の許可と本人のオプトインを確認します。同期を有効にすると記録の本文等もアカウント側へ保存されます。同期中の削除は他の端末にも届き、同期を止めた状態のローカル削除はクラウド側に届きません。 [端末間同期と削除の範囲](https://kiro.dev/docs/memory/#sync-memories-across-devices)

1台から試すなら [ケース06で記録と参照を比べる](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-steering-and-safety#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B906-%25E9%2595%25B7%25E3%2581%2584%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E7%25B6%259A%25E3%2581%2591%25E3%2580%2581%25E5%2588%25A5%25E3%2581%25AE%25E4%25BC%259A%25E8%25A9%25B1%25E3%2581%25A7%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E4%25BD%25BF%25E3%2581%2586:~:text=%E3%82%B1%E3%83%BC%E3%82%B906%E3%80%80%E9%95%B7%E3%81%84%E8%AA%BF%E6%9F%BB%E3%82%92%E7%B6%9A%E3%81%91%E3%80%81%E5%88%A5%E3%81%AE%E4%BC%9A%E8%A9%B1%E3%81%A7%E5%A5%BD%E3%81%BF%E3%82%92%E4%BD%BF%E3%81%86)。別端末を使うなら [ケース18で同期と設定の出所を見分ける](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B918-%25E5%2588%25A5%25E7%25AB%25AF%25E6%259C%25AB%25E3%2581%25A7%25E8%25A8%25AD%25E5%25AE%259A%25E3%2581%25A8%25E8%25A8%2598%25E6%2586%25B6%25E3%2581%25AE%25E5%2587%25BA%25E6%2589%2580%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B918%E3%80%80%E5%88%A5%E7%AB%AF%E6%9C%AB%E3%81%A7%E8%A8%AD%E5%AE%9A%E3%81%A8%E8%A8%98%E6%86%B6%E3%81%AE%E5%87%BA%E6%89%80%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B)。Memoriesビューの歯車を見たいときは [AWS Japanの画面資料 p. 13](https://speakerdeck.com/player/8043df8ba9984d5296e69a8966363f7c?slide=13) を開けます。

## Hookの起点を先に決める

「対象ファイルをKiroが変更したらテストを走らせる」という要件には **File Save Hook** を使えます。IDE 1.xの当該トリガーはエージェントによる保存や変更が対象です。テストが走る条件を確かめたいときは、同じ対象を人が保存する試行を並べてログを比べます。操作前に制御したい場合は、対応する事前トリガーと許可ルールの効き方を選びます。 [Hook triggers](https://kiro.dev/docs/hooks/types/#file-save) · [Hook actions](https://kiro.dev/docs/hooks/actions/)

## 承認モードと操作の許可を確かめる

- **Supervised** では、ローカルで編集のあったターンの後に差分を確認します。
- **Accept file changes** では編集が自動適用されます。チャットにAutopilotスイッチが出る環境では、そのオンの状態がこの動作に対応します。
- **Approve for me** が利用可能な環境では、ルールで処理が決まっていない操作をモデルが判定し、必要なら人に尋ねます。

モードとは別に、ツール操作には許可・確認・拒否を設定できます。合成ファイルに対し、許可ならそのまま実行、確認なら待機して承認後に実行、拒否なら実行しない、という3つの記録を揃えると違いが分かります。 [Permission modes](https://kiro.dev/docs/chat/autopilot/) · [Permissions](https://kiro.dev/docs/cli/chat/permissions/)

## 読めるファイルと実行できるコマンドを制御する

**Workspace Trust** で、初見のリポジトリの設定や自動実行を有効にする前に中身を確認します。エージェントから対象のファイルを外すなら、Agent Ignore Filesと `.kiroignore` の対応範囲を確認します。シェルや依存プロセスを隔離したい場合は **Local command sandbox** とそのファイルルールを使います。stdio MCPも隔離対象にする場合はラップを別に設定します。 [IDE公式ガイド](https://kiro.dev/docs/ide/) · [Local command sandbox](https://kiro.dev/docs/sandbox/)

企業で導入するときは、管理者が検証プロファイルでSSO、KGLポリシー、隔離の条件、クラウドに渡すデータ・通信先を決めます。開発者は自分の端末で操作を試し、管理者の設定と結果を突き合わせます。OpenTelemetryの利用集計は、組織での利用量を日単位で観測する証拠です。第9章のケース04・06・09〜12と、第12章のケース19で実際の判定方法を扱います。 [Enterprise Management](https://kiro.dev/docs/enterprise/enterprise-management/) · [OpenTelemetry](https://kiro.dev/docs/enterprise/monitor-and-track/user-activity/opentelemetry/)
