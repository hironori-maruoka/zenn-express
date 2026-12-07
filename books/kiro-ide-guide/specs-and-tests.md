---
title: "第3章　Specsで要件を合意し、テストに結び付ける"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 上段中央「仕様・作業の分担」 | [Feature Spec・Quick Spec・Bugfix Spec](#%25E3%2581%25A9%25E3%2581%25AE%25E5%25A4%2589%25E6%259B%25B4%25E3%2581%25ABspec%25E3%2582%2592%25E4%25BD%25BF%25E3%2581%2586%25E3%2581%258B) | 変更の規模と要件の確かさから、どのSpecで始めるかを選ぶ。 |
| 上段中央「仕様・作業の分担」 | [Analyze Requirements・Specの文書・Markdown Review・タスク実行](#%25E5%2590%2588%25E6%25A0%25BC%25E6%259D%25A1%25E4%25BB%25B6%25E3%2582%2592%25E8%25A8%25AD%25E8%25A8%2588%25E3%2581%25A8%25E3%2582%25BF%25E3%2582%25B9%25E3%2582%25AF%25E3%2581%25B8%25E6%25B8%25A1%25E3%2581%2599) | 要件の矛盾を見つけ、確認した合格条件を設計と実装タスクに渡す。 |
| 右上「検証・PR前レビュー」 | [検証・Spec Correctness](#%25E3%2582%25B5%25E3%2583%25B3%25E3%2583%2597%25E3%2583%25AB%25E3%2581%25A8%25E6%2580%25A7%25E8%25B3%25AA%25E3%2581%25AE%25E4%25B8%25A1%25E6%2596%25B9%25E3%2581%25A7%25E7%25A2%25BA%25E3%2581%258B%25E3%2582%2581%25E3%2582%258B) | 要件から具体例と満たすべき性質を取り出し、テストで確かめる。 |

![章の位置は 仕様・作業の分担。図の流れは 変更の種類を選ぶ。Feature・Quick・Bugfix → 要件を確認する。矛盾、許容する動作 → 設計とタスクに渡す。3文書を対応づける → 受け入れテスト。期待した値と観測を比較。](/images/kiro-ide-guide/figures/specs-and-tests-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png) · [第8章のケース02・03](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-specs)

## どの変更にSpecを使うか

**Specsを開く。** Editor ViewのKiroパネルでSpecsを開きます。作成したSpecをここから展開し、対象の文書を開きます。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa?slide=26)

*画面資料：[稲田大陸（AWS Japan）「Kiro IDE 入門」p. 26](https://speakerdeck.com/inariku/kiro-ide-intro)*

CSVの不正行が1件あった場合に、全行を拒否するのか、正常行だけを登録するのか。判断が残っている間は、どちらの実装にももっともらしい理由があります。Feature Specを使って判断を文書に残すと、実装担当と検証担当が同じ合格条件を参照できます。 [Kiro Specs](https://kiro.dev/docs/specs/)

| 仕事 | 選ぶ方式 | 記録すること |
| --- | --- | --- |
| 新しい部分取込機能の決め事が多い | Feature Spec | 要件・設計・タスク |
| 仕様が明確なサンプルCSVのダウンロード | Quick Spec | 同じ3文書を一度に生成し、人が確認する |
| BOM付きCSVで起きる既存不具合の修正 | Bugfix Spec | 現状・期待・維持する動作 |

Feature Specでは要件先行または設計先行を選べます。第8章では、まず業務で期待する振る舞いを揃えるため要件先行で扱います。Bugfix Specでは「BOMなしの入力もこれまでどおり扱える」のように、守るべき既存の振る舞いを明記します。 [Feature Specs](https://kiro.dev/docs/specs/feature-specs/) · [Bugfix Specs](https://kiro.dev/docs/specs/bugfix/)

**最初の1回。** 新しいChatで **Spec** を選び、「正常行だけを受理し、不正行ではヘッダーを含む行番号を表示する」と伝えます。開いた `requirements.md` の該当要件を読み、何を観測すれば合格かを1文で言えることを確認します。例えば「A-01とA-03が受理され、SKUが空の3行目が不正と分かる」です。内容が合ってから設計へ進み、`tasks.md` でその条件を確かめるタスクを選びます。 [Kiro Specs](https://kiro.dev/docs/specs/)

## 合格条件を設計とタスクへ渡す

要件先行の場合、要件の不明点は **Analyze Requirements** で検討できます。「不正行があれば全件拒否」と「正常行は登録する」が同時に書かれていれば、先にどちらを採用するかを決めます。Markdown Reviewで該当箇所にコメントし、仕様改訂の差分を確認してから設計へ進みます。 [Analyze Requirements](https://kiro.dev/docs/specs/analyze-requirements/) · [Specs](https://kiro.dev/docs/specs/)

- `requirements.md` に「正常行だけ登録し、不正行の行番号を表示する」と書く。
- `design.md` に、行の検証と登録結果の返却をどこで行うかを書く。
- `tasks.md` に、処理とテストの変更を割り当てる。まず影響の小さいタスクを実行し、差分を確認して次のタスクに進む。

Quick Specは、文書生成の途中で人の承認を待たずに3文書を作ります。既に決まっている小さな変更を扱いやすく、実装の前に生成された文書を一度確認できます。Bugfix Specでは要件に相当する起点が `bugfix.md` です。 [Kiro Specs](https://kiro.dev/docs/specs/)

## サンプルと性質の両方で確かめる

例示テストでは「3行目はSKUが空なので除外される」を確かめます。**Spec Correctness**で使うプロパティベーステストでは、正解が分かる入力を多数生成して「正常行のIDと値の集合、および不正行番号が期待値と一致する」という性質を調べます。件数の合計だけを確かめると、全件を不正に分類する実装も合格し得ます。 [Spec Correctness](https://kiro.dev/docs/specs/correctness/)

本書の教材は、CSV解析で受理した行を返すところまでを扱います。実際にデータベースへ登録する構成では、同じ性質を永続化後の状態へ広げて確認します。第8章のケース02・03で進め方を比較します。
