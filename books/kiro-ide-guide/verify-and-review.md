---
title: "第7章　テスト・Git差分・Kiro reviewerで変更を確認する"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 右上「検証・PR前レビュー」 | [検証・差分・Git・引き渡す証拠](#%25E5%25A4%2589%25E6%259B%25B4%25E3%2581%258C%25E8%25A6%2581%25E4%25BB%25B6%25E3%2582%2592%25E6%25BA%2580%25E3%2581%259F%25E3%2581%2597%25E3%2581%259F%25E3%2581%258B%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B) | 合格条件、実行結果、最終コミットの差分を照合してPRへ渡す。 |
| 右上「検証・PR前レビュー」 | [Checkpoints（ローカル）・Fork conversation（ローカル）](#%25E8%25A9%25A6%25E8%25A1%258C%25E3%2582%2592%25E6%2588%25BB%25E3%2581%2599%25E3%2581%258B%25E3%2580%2581%25E4%25BC%259A%25E8%25A9%25B1%25E3%2582%2592%25E5%2588%2586%25E3%2581%2591%25E3%2582%258B%25E3%2581%258B) | 追跡されたファイル変更を会話とともに戻すか、ファイルを保って会話を分けるかを選ぶ。 |
| 右上「検証・PR前レビュー」 | [Kiro reviewer（有料Preview）・All pull requests・Fix until clean・指摘への対応](#kiro-reviewer%25E3%2581%25A8%25E4%25BA%25BA%25E3%2581%25AE%25E3%2583%25AC%25E3%2583%2593%25E3%2583%25A5%25E3%2583%25BC) | レビューが始まる条件を見分け、指摘の採否を実際の差分から判断する。 |

![章の位置は 検証・PR前レビュー。図の流れは 合格条件を確認。仕様と期待値 → 差分と実行結果を見る。画面・テスト・Git → 修正・再テスト。変更後の最終SHA → PRへ渡す。採否・CI・未確認事項。](/images/kiro-ide-guide/figures/verify-and-review-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png) · [第11章のケース15](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr)

## 変更が要件を満たしたか確かめる

実装後は、仕様の受け入れ条件、テスト、実際の画面、Git差分を照合します。たとえば「不正なCSVの行番号が3と出る」ことを、テスト入力、テスト出力、画面で別々に見ます。結果が期待した振る舞いと違えば、再現手順・実際の出力・期待値を渡して修正し、同じテストと操作をもう一度実行します。 [Spec Correctness](https://kiro.dev/docs/specs/correctness/)

**Agent Artifacts** で集計や図が提供された場合は、セッションから成果物を開き、元のログやテスト件数が一致するかを確認します。課題が解消した証拠には、入力、実行した環境、コミット、結果をまとめます。 [Agent Artifacts](https://kiro.dev/changelog/ide/1-1/)

**PR前の最初の1回。** 今回の受け入れ条件を一つ選び、Gitの差分からそれを実現する箇所へ移ります。例えば不正なCSVの3行目を表示する要件なら、行番号を決める式と、その値を照合するテストを確認します。レビュー指摘を採用して修正した場合は、修正後のコミットに対して再テストします。 [ケース15でPRへ渡す証拠を揃える](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-workflows-and-pr#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B915-pr%25E5%2589%258D%25E3%2583%25AC%25E3%2583%2593%25E3%2583%25A5%25E3%2583%25BC%25E3%2581%25A7%25E6%258C%2587%25E6%2591%2598%25E3%2581%25A8%25E5%25B7%25AE%25E5%2588%2586%25E3%2582%2592%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B915%E3%80%80PR%E5%89%8D%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%81%A7%E6%8C%87%E6%91%98%E3%81%A8%E5%B7%AE%E5%88%86%E3%82%92%E7%A2%BA%E3%81%8B%E3%82%81%E3%82%8B)。

## 試行を戻すか、会話を分けるか

**チェックポイントと直前の差分。** 依頼の上にある`Restore`と、直前の変更に対する`Revert`の位置を確認します。戻す範囲は本文の手順に沿って選びます。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa?slide=20)

*画面資料：[稲田大陸（AWS Japan）「Kiro IDE 入門」p. 20](https://speakerdeck.com/inariku/kiro-ide-intro)*

ローカルのCheckpointsは、内蔵編集で追跡した変更と会話を戻すために使えます。**Fork conversation** は、ある発言から会話を分ける操作です。作業ファイルを維持したまま検討を別方向に進めたいときに使います。どちらの操作でも、実行前後の会話とGit差分を見比べれば戻った範囲を判断できます。 [Checkpoints](https://kiro.dev/docs/checkpoints/)

## Kiro reviewerと人のレビュー

Kiro reviewerは提供対象の有料Previewです。利用できる環境で設定を有効にし、ウィンドウを再読み込みしてから、Chatで差分のレビューを依頼できます。関連するモードには次の違いがあります。 [Kiro reviewer Preview](https://kiro.dev/changelog/ide/introducing-kiro-reviewer-preview/)

| モード | 起点 |
| --- | --- |
| Only when asked | 人がChatでレビューを依頼する |
| All pull requests | Kiroがブランチをpushする前、またはPRを開く前にもレビューする |
| Fix until clean | Kiroが阻害指摘を直して再レビューし、阻害が解消されてからPRを開く |

Kiroの指摘ごとにFix、Accept as is、Respondなどを選び、理由を記録します。比較するときは同じ初期差分から各試行を作り、Reviewerの修正で候補が変わったら最終SHAで再テストします。指摘や再レビューが観測できない場合には、その条件を記録しておきます。 [Kiro reviewer Preview](https://kiro.dev/changelog/ide/introducing-kiro-reviewer-preview/)

PRでは、要件へのリンク、何を変えたか、同じSHAのテストやCIの結果、確認が残った範囲を揃えます。第11章のケース15で、自動レビューと人の判断を同じ差分で確かめます。
