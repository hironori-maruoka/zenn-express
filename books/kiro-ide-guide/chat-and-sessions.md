---
title: "第2章　Chat・Plan・Sessionsで調査を続ける"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 左上「IDEと会話」 | [Editor View・Chat／Sessions・Plan・Kiroパネル／設定](#%25E4%25BE%259D%25E9%25A0%25BC%25E3%2581%25AE%25E5%2585%25A5%25E3%2582%258A%25E5%258F%25A3%25E3%2582%2592%25E9%2581%25B8%25E3%2581%25B6) | 調査を始める画面を選び、編集を伴わない計画をPlanで立てる。 |
| 左上「IDEと会話」 | [コンテキスト](#%25E6%25A0%25B9%25E6%258B%25A0%25E3%2582%2592%25E3%2582%25A8%25E3%2583%25BC%25E3%2582%25B8%25E3%2582%25A7%25E3%2583%25B3%25E3%2583%2588%25E3%2581%25AB%25E6%25B8%25A1%25E3%2581%2599) | 対象ファイル・Git差分・端末ログを指定して、回答の根拠を渡す。 |
| 左上「IDEと会話」 | [Chat／Sessions・Agent Focus（実験的）・モデル・推論量](#%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E6%25AC%25A1%25E3%2581%25AE%25E3%2582%25BB%25E3%2583%2583%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%25B3%25E3%2581%25B8%25E6%258C%2581%25E3%2581%25A1%25E8%25B6%258A%25E3%2581%2599) | 同じ調査を再開し、進行中や確認待ちのセッションを見つける。モデルは時間・消費量・回答の根拠で比べる。 |

![章の位置は IDEと会話。図の流れは 調べる対象を選ぶ。ファイル・実行ログ → Chatに依頼する。調査か読み取り専用のPlan → 回答を確かめる。実ファイルと差分 → 同じ会話を再開。Sessionsで残件を確認。](/images/kiro-ide-guide/figures/chat-and-sessions-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png) · [第8章のケース01](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs)

## 依頼の入り口を選ぶ

**Editor Viewの各部。** 左端のKiroアイコンで機能パネルを開き、右のChatから依頼します。中央のエディターは、回答の根拠となったファイルを確認する場所です。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa?slide=8)

*画面資料：[稲田大陸（AWS Japan）「Kiro IDE 入門」p. 8](https://speakerdeck.com/inariku/kiro-ide-intro)*

Kiro IDEのChatは、ワークスペースを参照して調査・編集・テストを行う入口です。たとえば「商品CSVの入力エラーはどこで組み立てているか」を調べるときは、対象を示し、回答にファイルと該当行を挙げてもらいます。一方、変更の影響範囲を考えてから進めたいときは、読み取り専用のPlanを使い、確認後にDefaultで実装します。要件と受け入れ条件を文書化する仕事は第3章に進んでください。 [IDE Chat](https://kiro.dev/docs/ide/chat/) · [Built-in agents](https://kiro.dev/docs/cli/chat/help-agent/)

| 状況 | 選ぶ入口 | 確認するもの |
| --- | --- | --- |
| エラーを出した場所を知りたい | Chatで調査を依頼 | 該当ファイル・根拠行・未確認事項 |
| 変更前に影響範囲を整理したい | Plan | 方針と候補、編集前後の差分 |
| 要件・設計・タスクを合意したい | Spec | 各文書の対応と受け入れ条件 |

**最初の1回。** 調査したいファイルを開き、Chatの入力欄で `#` からファイルを添えます。入力欄のエージェント選択で **Plan** を選び、「この関数の呼び出し元と、その根拠をファイル名付きで挙げて」と頼みます。回答のパスを開いて確認し、続きがある場合はChat上部のSessions一覧から同じ会話を選びます。最後に「調べた箇所」「次に確認する箇所」を1行ずつ残しておくと、再開直後の照合に使えます。 [IDE Chat](https://kiro.dev/docs/ide/chat/)

## 根拠をエージェントに渡す

Editor Viewでは、ブレークポイントやターミナルから実際の入力・出力を確認します。その結果を、該当ファイル・ターミナル出力・Git差分としてChatへ渡すと、調査対象が明確になります。索引で名前が見つかったら、実際にその定義や呼び出し元が実行されたかを別の証拠で確認します。 [IDE Editor](https://kiro.dev/docs/ide/editor/interface/) · [How Kiro works](https://kiro.dev/docs/how-kiro-works/)

たとえば、対象ルートを選んでこう聞きます。

> 空のSKUをPOSTすると400になります。添付したルートとターミナル出力から、400を返した箇所と呼び出し元を示してください。根拠がない部分は確認事項として残してください。

「400が見えた」という観測と「どのコードが返したか」という判断を分けると、読み違いに気づきやすくなります。変更が出た後はGit差分を参照し、同じ入力で再テストします。

## 調査を次のセッションへ持ち越す

**Agent Focusの画面。** 左の一覧でセッションを選び、中央で会話を続けます。右上の切替ボタンでEditor Viewに戻れます。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa?slide=30)

*画面資料：[稲田大陸（AWS Japan）「Kiro IDE 入門」p. 30](https://speakerdeck.com/inariku/kiro-ide-intro)*

**Sessions**は保存された会話から作業を再開する入口です。同じ調査を続けるなら、開き直した後に、前回の根拠ファイルと残件を確認します。長い会話で古い履歴をまとめる **Compaction** と、別の新規会話で個人的な好みなどを活用する **Memory** は、第4章でそれぞれ扱います。 [IDE Chat](https://kiro.dev/docs/ide/chat/) · [Memory](https://kiro.dev/docs/memory/)

モデルや推論量を比較するときは、入力、対象ファイル、判定を揃えます。時間と消費量と、根拠の正しさをそれぞれ記録すると、次の案件で選び直せます。Agent Focusを利用できる場合は、複数のセッションを見渡し、実行中・確認待ちを区別できます。 [Models](https://kiro.dev/docs/models/) · [Agent Focus](https://kiro.dev/docs/ide/experimental/focus-mode/)

第8章のケース01で、同じ調査を翌日に再開します。
