---
title: "第5章　Skills・MCP・Powersを仕事に合わせて選ぶ"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 左下「文脈・ルール・学習」 | [Skills](#skill%25E3%2581%25AB%25E6%2589%258B%25E9%25A0%2586%25E3%2582%2592%25E7%25BD%25AE%25E3%2581%258F) | 繰り返し使う作業手順をSkillに置き、必要な依頼から呼び出す。 |
| 下段中央「ツール・自動化・権限」 | [MCP／Tool Search](#mcp%25E3%2581%25A7%25E5%25BF%2585%25E8%25A6%2581%25E3%2581%25AA%25E5%25A4%2596%25E9%2583%25A8%25E3%2583%2587%25E3%2583%25BC%25E3%2582%25BF%25E3%2582%2592%25E8%25AA%25AD%25E3%2582%2580) | 外部サービスへ接続し、必要なツールで今のデータを取得する。 |
| 下段中央「ツール・自動化・権限」 | [Powers](#power%25E3%2582%2592%25E3%2583%2581%25E3%2583%25BC%25E3%2583%25A0%25E3%2581%25B8%25E9%2585%258D%25E3%2582%258B) | 接続や手順を導入単位にまとめ、インストールと作業中の有効化を見分ける。 |

![章の位置は文脈・ルール・学習とツール・自動化・権限。作業の悩みから、手順を再利用するSkill、外部データを読むMCP、手順と接続を同梱して配るPowerを選ぶ。](/images/kiro-ide-guide/figures/skills-mcp-and-powers-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png) · [第10章のケース05・07・08](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations)

## 手順、接続、配布を考える

障害当番が「ログを読んで根拠と次の確認事項を揃える」とき、最初に必要なのは作業手順です。Issueがいまどうなっているかを知るには、外部のデータを取れる接続が必要です。その接続と手順を複数チームへ配り、更新も一緒にしたいなら、Powerで一つの導入単位にできます。 [Agent Skills](https://kiro.dev/docs/cli/skills/) · [MCP](https://kiro.dev/docs/mcp/) · [Powers](https://kiro.dev/docs/powers/)

| 困りごと | 選ぶ機能 | 導入後に見ること |
| --- | --- | --- |
| 入力が変わっても同じ手順で処理したい | Skill | 根拠・判定・出力形式を再利用できるか |
| Issueの最新情報を読みたい | MCP | 必要なツールで取得し、元データと照合できるか |
| 別チームに接続と手順をまとめて配りたい | Power | 未設定の環境に導入し、同じ手順で作業できるか |

**同じ当番の仕事で一つずつ選ぶ。** まず手元のログだけで報告するなら [ケース05](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B905-%25E9%259A%259C%25E5%25AE%25B3%25E3%2583%25AD%25E3%2582%25B0%25E3%2581%25AE%25E4%25B8%2580%25E6%25AC%25A1%25E5%2588%2587%25E3%2582%258A%25E5%2588%2586%25E3%2581%2591%25E3%2582%2592%25E5%2586%258D%25E5%2588%25A9%25E7%2594%25A8%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B905%E3%80%80%E9%9A%9C%E5%AE%B3%E3%83%AD%E3%82%B0%E3%81%AE%E4%B8%80%E6%AC%A1%E5%88%87%E3%82%8A%E5%88%86%E3%81%91%E3%82%92%E5%86%8D%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B) のSkillを呼びます。次にGitHubのIssue情報が要るなら [ケース07](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B907-issue%25E3%2581%25AE%25E7%258F%25BE%25E5%259C%25A8%25E3%2581%25AE%25E6%2583%2585%25E5%25A0%25B1%25E3%2582%2592chat%25E3%2581%25A7%25E8%25AA%25AD%25E3%2582%2580:~:text=%E3%82%B1%E3%83%BC%E3%82%B907%E3%80%80Issue%E3%81%AE%E7%8F%BE%E5%9C%A8%E3%81%AE%E6%83%85%E5%A0%B1%E3%82%92Chat%E3%81%A7%E8%AA%AD%E3%82%80) のMCPを読み取りで使います。別チームの未設定の環境で、接続と手順の両方を揃える必要が出たら [ケース08](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-integrations#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B908-%25E6%258E%25A5%25E7%25B6%259A%25E3%2581%25A8%25E5%25BC%2595%25E3%2581%258D%25E7%25B6%2599%25E3%2581%258E%25E3%2581%25AE%25E6%2589%258B%25E9%25A0%2586%25E3%2582%2592%25E5%2588%25A5%25E3%2583%2581%25E3%2583%25BC%25E3%2583%25A0%25E3%2581%25AB%25E9%2585%258D%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B908%E3%80%80%E6%8E%A5%E7%B6%9A%E3%81%A8%E5%BC%95%E3%81%8D%E7%B6%99%E3%81%8E%E3%81%AE%E6%89%8B%E9%A0%86%E3%82%92%E5%88%A5%E3%83%81%E3%83%BC%E3%83%A0%E3%81%AB%E9%85%8D%E3%82%8B) のPowerを配ります。配布の効果は、同じIssueで「導入に必要な設定」と「更新が必要なファイル」を比べると判断できます。

## Skillに手順を置く

Skillは `SKILL.md` に名前、どの作業で使うか、実行するときの手順を書きます。たとえば、ログを処理するSkillには「時刻と行番号を残す」「原因の根拠がない場合は未確認とする」と明記します。関連する作業で内容を読み、繰り返し使えるようにします。プロジェクトで共有する場合は `.kiro/skills/<name>/SKILL.md` に置けます。 [Agent Skills](https://kiro.dev/docs/cli/skills/)

## MCPで必要な外部データを読む

MCPは、クライアントがサーバーのツールなどに接続するための仕組みです。プロジェクトのMCP設定は `.kiro/settings/mcp.json` に置けます。チームで設定を共有するときも、認証情報は利用者の認証手段から供給します。Tool Searchが使われる環境では、必要なツール定義を読み込む段階と、実際の呼び出しを確認できます。 [MCP設定](https://kiro.dev/docs/mcp/configuration/) · [Tool Search](https://kiro.dev/docs/cli/mcp/tool-search/)

## Powerをチームへ配る

**導入したPowerの詳細。** インストールするとPower名、説明、キーワード、同梱Skillを確認できます。配布する側は、受け手にどの手順が入ったかをここで示せます。

@[speakerdeck](8ce7331cf8ed437cb1d5e70e637d2e21?slide=22)

*画面資料：[稲田大陸（AWS Japan）「MCP と Powers」p. 22](https://speakerdeck.com/inariku/kiro-mcp-and-powers)*

現行のPowerは、Agent Plugins形式の `plugin.json` を持ち、必要に応じて `mcp.json` や `skills/` を同梱できます。関連する作業でPowerが有効になり、接続と手順が使える状態になります。利用するサービスへの認証と許可範囲は導入先でも確認します。 [Powerの作成](https://kiro.dev/docs/powers/create/) · [インストール](https://kiro.dev/docs/powers/installation/)

同じIssueから同じメモを作れるかを比較すると、MCPとSkillを個別に追加する構成でも目的を達成できます。そのうえで、別チームが準備する設定と、手順が変わったときの更新箇所を比べます。Powerを選ぶ理由は、そこで接続と手順を一緒に管理・配布する利点がある場合です。第10章で3つの入口をそれぞれ試します。 [AWS Japanの利用者向け設定ガイド](https://zenn.dev/aws_japan/articles/kiro-setup-after-onboarding)
