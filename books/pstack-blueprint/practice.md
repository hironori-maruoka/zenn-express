---
title: "第2部　pstackで開発する（実践編）"
---

[第1部の全体地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)を手元に置いて、Claude Codeで実演した三つの仕事を追います。図書返却では、修正前後のブラウザー検証と、同じ依頼をpstackなしで実行した比較を読み解きます。展示会案内では2案の実操作から採用版を選び、ログ整形CLIでは並行PRの独立検証・CI・監査を同じコミットで照合します。

## 実践編の目次

| チャプター | 地図で見る箇所 | 確かめる結果 |
| --- | --- | --- |
| [Chapter 10　図書返却の二重処理を再現して直す](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-fix) | 開発・改善、実装、設計、検証、依頼から完了まで | 同じ貸出の返却を二度受け付け、在庫を1冊分だけ増やす。別の貸出の通常返却も通る。 |
| [Chapter 11　別担当が、修正を実画面で確かめる](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-verification) | 実測・実動作・形式検証、検証、分担・検証・長時間作業 | 別セッションでアプリを操作し、画面の在庫と返却記録をサーバーの記録と照合する。 |
| [Chapter 12　同じ仕事をpstackなしで頼む](https://zenn.dev/h_m/books/pstack-blueprint/viewer/without-pstack) | 依頼から完了まで | 同じ依頼を渡した二つの実行で、どんな手順が選ばれ、何が証拠として残ったかを比べる。 |
| [Chapter 13　展示会案内を並行で試作し、採用案を選ぶ](https://zenn.dev/h_m/books/pstack-blueprint/viewer/exhibition-arena) | 開発・改善、設計・並列試作・レビュー、進め方 | 同じ会場データを使った2案を実操作で採点し、採用案を再確認する。 |
| [Chapter 14　CLIの独立した変更を、検証済みPRとして受け取る](https://zenn.dev/h_m/books/pstack-blueprint/viewer/parallel-cli-prs) | PR・出荷、分担・検証・長時間作業、委任 | 二つの変更をそれぞれ独立検証し、現行コミットのCIが通った状態で人が引き取る。 |

実践編の実行環境はClaude Code CLIです。プラグインの固定版と認証の確認は[付録A](https://zenn.dev/h_m/books/pstack-blueprint/viewer/quick-setup)、章と地図の詳細な対応は[付録B](https://zenn.dev/h_m/books/pstack-blueprint/viewer/function-index)で引けます。
