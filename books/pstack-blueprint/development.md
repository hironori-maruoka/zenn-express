---
title: "開発と改善 ── 不具合修正・機能追加・並行試作"
---

**[機能地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)で扱う場所**　「開発・改善」「設計・並列試作・レビュー」「実装と文章を整える」「進め方」「設計」

図書の返却を再送すると在庫が二重に増えるとします。既存の不具合として頼むなら、元の操作で再現し、原因を確かめ、同じ操作で解消を示す仕事です。返却画面に機能を足す場合や、仕様どおり動いている返却受付を新しいルールへ切り替える場合は、その仕様の合格条件から設計します。以下ではpstackが使う7つの開発プレイブックを、何を変え、何を証拠として引き取るかで見比べます。事例は理論編の想定です。 [公式の実装ガイド][build]

![図書返却のBug fixで、手順・スキル・原則が働く。修正前に失敗を再現する（TDD）。同じ返却を再送すると在庫が2回増える。Bug fixの手順で、原因を直す。再送を同じ結果にする原則を適用。貸出中から返却済みに進んだ時だけ在庫を増やす。同じ返却をもう一度試す（教材の画面）。修正前は在庫12冊・L-101が2行。修正後は在庫11冊・L-101が1行。](/images/pstack-blueprint/illustrations/development.png)

章の内容をもとにした説明図。

## 欲しい変化でプレイブックを選ぶ

`/poteto-mode` に観測した症状や、実現したい挙動と合格条件を伝えると、依頼に合うプレイブックが選ばれます。章内のコマンド例はCursorでスラッシュメニューから選ぶときの表記です。Claude Codeで直接呼ぶ場合は、`/pstack:poteto-mode` のようにスキル名の前に `pstack:` を付けます。 [開発プレイブックの依頼例][build] · [Claude Codeアダプター][claude-code]

| プレイブック | 依頼するときに伝えること | 作業と引き取る証拠 |
| --- | --- | --- |
| [Feature][feature] | 追加・変更したい挙動、期待する操作結果、制約。 | 対象を調べ、`/architect` で設計してから実装を委任する。実際の操作で新しい仕様どおりに動き、依頼で維持を指定した挙動が保たれていることを確かめる。 |
| [Bug fix][bug-fix] | 現に起きた症状、期待する挙動、再現の材料。 | 問題が出る操作面で再現し、実行時の証拠で原因を絞る。裏付けのある最小の修正を委任し、元の操作で通ったことを示す。 |
| [Perf issue][perf-issue] | 遅い操作、代表的なデータや負荷、改善したい指標。 | 問題が出る操作面で基準値を採る。仮説を絞って対策し、同じ条件で採った前後の記録と数値を比較する。 |
| [Hillclimb][hillclimb] | 反復して改善したい一つの指標、目標、最低試行回数、維持すべき挙動。 | 改善方向を定め、目標と最低試行回数を終了条件に組み込む。検証済みの計測手順を固定して変更を一つずつ測り、基準値・最終値と試行ごとの採否を返す。 |
| [Refactoring][refactoring] | 変更する範囲が限られた構造の整理と、保つべき現在の挙動。 | 先に特性テストや出力比較で現行の契約を固定し、小さな単位で変更する。実物で同等性を示し、たどる層や把握する状態がどこで減ったかを返す。読み解く負担が減らなければ差分を取り消す。 |
| [Prototype][prototype] | 選びたい操作、画面、アルゴリズムなど、試作で決めたいこと。 | 本番コードと隔離して使い捨ての案を作る。複数案なら切り替えて試せるようにする。操作の画像や所要時間などを比べ、推奨案と試作の場所を返す。 |
| [Visual parity][visual-parity] | 見た目を維持したい対象、比べる状態、既存の画面や比較用の基準。 | 移行前に基準画像と比較方法を確定する。基準と比較手順を固定し、移行後に同じ条件で画像差分がゼロになることを確認する。 |

たとえば「現在の貸出一覧で3万件を表示すると遅い。操作から表示までの時間を縮めたい」ならPerf issueです。同じ条件の計測を先に取り、使われない処理の削除、重複の排除、頻度の削減など、負荷を減らせる手段から試します。数値を継続して追い、仮説ごとに採否を決めたいならHillclimbです。指標の改善として採用するには、変化が計測のばらつきを超え、回帰確認も通る必要があります。挙動を保ち、指標を悪化させずにコードを単純にできた変更も残します。残った案が試行コストに見合わなくなって止める場合は、到達した値と試行記録を、当初の目標とあわせて返します。 [Perf issue][perf-issue] · [Hillclimb][hillclimb]

両方の手順で `/benchmark-checklist` を使います。Perf issueでは基準値とその後の計測値を点検し、Hillclimbでは繰り返し使う計測手順を固定する前に点検します。対象の処理が実際に走り、エラーも数えられているかなど、数値を判断に使える条件を確かめます。 [Perf issue][perf-issue] · [Hillclimb][hillclimb] · [Benchmark checklist][benchmark-checklist]

移行で保つ対象も先に決めます。Refactoringでは現行の振る舞いが契約です。大規模または複数領域にまたがる構造の再編には、仕事に合わせて手順を組む `/figure-it-out` を使います。Visual parityでは比較対象の状態を揃えたうえで画像差分が判定基準です。Prototypeは、候補を見たり動かしたりして設計を選ぶ工程です。選んだ案を製品に組み込む仕事はFeatureに引き渡します。標準手順では、ほかの6プレイブックは検証のあとにPRを開く工程へ進みます。 [Refactoring][refactoring] · [Figure it out][figure-it-out] · [Visual parity][visual-parity] · [Prototype][prototype] · [PR作成の手順][opening-a-pr]

## 設計とレビューのスキルを選ぶ

返却方法を設計し直すなら、どこが返却済みの状態を管理し、誰が在庫を更新できるかを先に決めると、実装担当へ渡す範囲が定まります。変更の設計、複数案の比較、実装後の検証には、それぞれ確認する対象があります。 [公式の設計ガイド][design]

| スキル | 使う場面と返るもの |
| --- | --- |
| [`/architect`][architect] | 変更が層や関数の境界をまたぐときに、影響先を調べ、型・関数の契約・モジュール境界が異なる2案を描く。状態の所有者が明確で、呼び出し側の負担が小さい案を選ぶ。大きな設計や異論のある設計では、候補を作る段階から `/arena` を使う。 |
| [`/arena`][arena] | 同じ設計や実装の依頼を2つ以上の担当に渡し、作業先を分けて並行で候補を作る。主担当は全候補を基準ごとに採点し、読み取り専用の審査役がいればその採点と照合する。取り込む価値のある長所があれば採用案に組み込み、最終案を検証する。 |
| [`/swarm`][swarm] | パッケージごとの検査や、先に選び方を決めた競争などを並行で進める。各担当の範囲と確認方法を定め、結果を一つの報告にまとめる。未確認の担当範囲も報告に残す。 |
| [`/interrogate`][interrogate] | 設計や実装が目的に反する条件を複数の担当が探す。主担当が再実行し、意図に反する結果が再現した指摘を残す。適用する修正の判断は返却後に行う。 |
| [`/blast-radius`][blast-radius] | 差分の外にある利用箇所や影響を調べる。影響を決める重要な前提を選び、実コードを使う小さな確認や実行中の画面でどこまで裏付けたか返す。 |

Cursorでは、`/arena` の審査役は主担当のモデルが分かる場合に別ベンダーに限ります。主担当のモデルが不明なら、設定一覧の先頭にある具体的なモデル名を使い、ベンダーを照合できなかったと報告します。条件に合う審査役を置けなければ、その旨を報告します。Claude Codeでは、GeminiなどClaude以外のモデル名を指定する場面でモデルの指定を省き、セッションのモデルを使ったことを報告します。報告では、実際に別ベンダーが審査したかを確かめます。 [Arenaの審査役の選び方][arena] · [Claude Codeのモデル対応][claude-models]

同じ課題を複数の担当に並行して試してもらい、設計や実装を選ぶなら `/arena` を使います。候補が同じ設計に収束した場合も、その案を選んで検証します。担当ごとに独立した範囲を調べて結果を集約する場合や、競争の結果を事前に決めた規則で選ぶ場合は `/swarm` が合います。Featureでも、実装の形に複数の妥当な案があるときは、`/arena` 経由で実装を委任します。 [Arena][arena] · [Swarm][swarm] · [Feature][feature]

## 不具合修正で、手順・スキル・原則がどう重なるか

返却を再送すると在庫が二重に増える場合は、次のように依頼できます。既存の挙動を直し、元の操作で確認するので、Bug fixに振り分けられる依頼です。 [Bug fixの手順][bug-fix]

```text
/poteto-mode 次の不具合を再現し、修正して検証してください。
同じ貸出IDの返却を送信し、処理が終わってから同じ返却を再送すると、在庫がもう1冊増えます。
修正前後とも、同じ本の在庫10冊、同じ本にひもづく貸出中のA・B、在庫更新の記録0件から開始してください。
貸出Aの返却、Aの再送、別の貸出Bの返却、Aの再送を、各操作の応答を待ってこの順に実行してください。
各操作後の在庫がそれぞれ11、11、12、12冊で、在庫を増やした記録がAとBで1件ずつであることを確かめてください。
各操作の直後に貸出状態も画面で確認してください。Aは1回目から返却済み、Bは1・2回目では貸出中で、3回目から返却済みなら、貸出状態も合格です。
原因を再現時の証拠で示し、変更後も同じ操作で確かめてください。
```

1. **手順。** Bug fixでは、主担当が症状の出る画面で再現します。調査を委任しながら、返却状態が変わらない再送でも在庫更新の処理を呼んでいるという仮説を、実行時の証拠で確かめます。機序を確認してから修正の範囲を決め、実装を任せます。変更が関数の境界をまたぐなら、先に `/architect` で設計します。 [Bug fix][bug-fix]
2. **スキル。** 安価に試せる局所テストがあれば `/tdd` で実装変更前に失敗する再現を作ります。失敗理由が二重加算だと確かめ、修正後にそのテストと元の操作を再実行します。再現テストへの入口が遠い場合は、操作を再実行できる手順など、この不具合に直接届く方法を使います。 [TDD][tdd] · [Bug fix][bug-fix]
3. **原則。** 2件目の要求 `R2` はAの再送です。実行トレースで `R2` を追うと、返却処理が読み取った状態は「返却済み」、状態遷移は0件、在庫更新は1件だったとします。対応するソースでは、在庫更新を呼ぶ箇所に、状態遷移があったかを確認する条件がありません。そこでMake Operations IdempotentとLaziness Protocolを適用し、返却状態を管理する一か所で「貸出中から返却済みへ進んだときだけ在庫を増やす」と決めます。同じ処理を通る再送は、画面以外から届いても同じ判定を受けます。永続データを別々に書く仕組みなら、途中停止後の再送で片方だけ進む状態も考えます。更新を同じトランザクションにまとめるなど、整合性を保つ方法を選びます。 [Make Operations Idempotent][make-operations-idempotent] · [Laziness Protocol][laziness-protocol]

引き取る証拠の例は、4操作それぞれの直後に、在庫とA・Bの貸出状態が分かる画面記録を残します。貸出ごとの在庫更新記録も照合し、必要に応じて状態取得APIで画面表示の根拠を確かめます。実行後の報告には、同じ再現操作で修正前に失敗し、修正後に通った出力を原文のまま添えます。以下は合否の読み方を示す想定出力です。 [Bug fixの検証と報告][bug-fix]

| 比べる証拠 | 修正前の想定出力 | 修正後の想定出力 |
| --- | --- | --- |
| A、A、B、Aの各操作直後の在庫 | 11 → 12 → 13 → 14冊 | 11 → 11 → 12 → 12冊 |
| Aの貸出状態 | 1回目で返却済み。2〜4回目も返却済み。 | 1回目で返却済み。2〜4回目も返却済み。 |
| Bの貸出状態 | 1・2回目は貸出中。3・4回目は返却済み。 | 1・2回目は貸出中。3・4回目は返却済み。 |
| 要求の受信記録 | Aが3件、Bが1件 | Aが3件、Bが1件 |
| 在庫を増やした記録 | Aが3件、Bが1件 | A・B各1件 |

この依頼例で確かめるのは順次実行です。同時送信や途中停止からの回復も必要なら、その条件と合格証拠を依頼に加えます。第3部では[通知の不具合修正](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-93)と[確認を分担する実演](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-98)で追えます。

図書返却の教材で、同じ貸出ID `L-101` を2回返却したときのブラウザー記録です。

![修正前の実画面。同じ返却で在庫が12冊になり、L-101が2行記録された](/images/pstack-blueprint/library-return-browser-before.png)

![修正後の実画面。同じ返却を再送しても在庫は11冊で、L-101の記録は1行](/images/pstack-blueprint/library-return-browser-after.png)

## 実装と文章を整えるスキルを選ぶ

`/tdd` はコードの挙動を取り出して確かめるスキルです。続けて型・コメント・ドキュメントを見直すときは、直す対象に合わせて入口を変えます。 [公式の実装ガイド][build]

| スキル | 確認すること |
| --- | --- |
| [`/tdd`][tdd] | 依頼されたとき、または不具合を安価に再現できるときに使う。変更前に意図した理由で失敗し、変更後に通る確認を作る。 |
| [`/typescript-best-practices`][typescript-best-practices] | `.ts`・`.tsx` の読み書きではスキル名を指定して読み込む。実行時スキーマから型を導く、判別可能な型で分岐するなど、既存の型やスキーマを活用する。 |
| [`/no-comments`][no-comments] | Comment Sickoに対象差分を読ませ、受け入れた指摘を反映する。根拠のある外部制約の説明は残す。内部制約を型やテストで守る方法を提案し、承認後に実装する。組み込みの承認が得られない場合は、対象のコメントを削除し、コードで強制されていない制約を報告する。 |
| [`/unslop`][unslop] | 不自然な定型句や文体の癖を抑え、文章を整える。 |
| [`/bro`][bro] | エージェント自身が最後に返したメッセージを、専門用語を避けた平易な言葉で言い直す。 |
| [`/technical-writing`][technical-writing] | 文書の目的をチュートリアル、操作手順、リファレンス、解説から選び、読者が迷わず読める順序と文にする。 |

## 原則を使って、設計上の選択に理由をつける

原則は、手順を進める途中で判断が分かれたときに使えます。たとえば返却処理の重複を直すとき、「すべての入口に同じチェックを追加する」「返却済みかを判断する場所を一か所にまとめる」で迷うなら、Laziness ProtocolやModel the Domainを使って、判断の置き場所と差分の大きさを見直せます。使ってほしい原則は依頼文や作業中の追記で指定できます。「Laziness Protocolを適用し、返却済みを判定する場所と、そこに置く理由を示して」と頼むのが一例です。 [原則を依頼で指定する例][principles-guide]

### 進め方の10原則

| 原則 | 判断に使う場面 |
| --- | --- |
| [Laziness Protocol][laziness-protocol] | 重複した判断は一か所に寄せ、課題を解く最小の差分を選ぶ。 |
| [Foundational Thinking][foundational-thinking] | 実装前に中心となるデータの型と構造を決め、並行作業で何を共有するかを考える。 |
| [Redesign From First Principles][redesign-from-first-principles] | 新要件を最初から知っていた場合の構造を描き、型、呼び出し、説明まで整合させて段階的に反映する。 |
| [Attack the Premise][attack-the-premise] | 同じ前提に基づく修正が同じ確認に2回以上失敗したら、次の修正を加える前にその前提自体を測る。 |
| [Subtract Before You Add][subtract-before-you-add] | 使われないコードや重複チェックを先に取り除き、単純になった土台に変更を入れる。 |
| [Minimize Reader Load][minimize-reader-load] | 目的の処理まで読者がたどる層、覚えておく状態、呼び出しの回り道を減らす。 |
| [Outcome-Oriented Execution][outcome-oriented-execution] | 段階を明示した移行で、暫定的な不整合を許す範囲と戻し方を決め、到達点で静的検査と実動作を検証する。 |
| [Experience First][experience-first] | UIや機能範囲を選ぶとき、利用者にとっての操作や分かりやすさを軸にする。 |
| [Exhaust the Design Space][exhaust-the-design-space] | 前例がない設計では異なる2〜3案を試作し、並べて比べてから決める。 |
| [Build the Lever][build-the-lever] | 単純に済まない仕事では、最初の一件を手で実行し、繰り返し使えるスクリプトなどを作る。まず同じ一件で再実行し、その道具が正しく働くことを確かめる。 |

### 設計の6原則

| 原則 | 判断に使う場面 |
| --- | --- |
| [Model the Domain][model-the-domain] | 「貸出中」「返却済み」など、業務上の状態や変化を型や状態遷移として表す。 |
| [Boundary Discipline][boundary-discipline] | APIや入力の境界で生データを検証して型に変え、内側の処理はその型を使う。 |
| [Type System Discipline][type-system-discipline] | 無効な状態を型で表現できないようにし、正本のスキーマから型を導く。 |
| [Make Operations Idempotent][make-operations-idempotent] | 再送や途中停止のあとも、今ある状態から必要な差分だけを適用し、同じ完了状態に収束させる。 |
| [Migrate Callers Then Delete Legacy APIs][migrate-callers-then-delete-legacy-apis] | 内部APIの整理で、外部の互換性を維持する必要がなく、利用側を同じ移行で更新できる場合に使う。利用側をすべて新APIへ移し、同じ変更で旧APIを削除する。 |
| [Separate Before Serializing Shared State][separate-before-serializing-shared-state] | 並行する担当間で書き込み先を先に分ける。同じ状態の一貫性を保つために必要な場合は、書き込み順や担当を設計で制約する。 |

実行後、使った原則名と、原則によってどの判断が変わったかを報告で確認できます。次章の[検証](https://zenn.dev/h_m/books/pstack-blueprint/viewer/verification)では、テスト・実画面・計測・形式検証のうち、引き取る成果を直接確かめられる方法を選びます。

[build]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/05-build-and-clean.md
[claude-code]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#tools
[claude-models]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#models
[design]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/04-design.md
[principles-guide]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/08-principles.md#steering-in-practice
[opening-a-pr]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/opening-a-pr.md
[figure-it-out]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/figure-it-out/SKILL.md
[benchmark-checklist]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/benchmark-checklist/SKILL.md
[feature]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/feature.md
[bug-fix]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/bug-fix.md
[perf-issue]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/perf-issue.md
[hillclimb]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/hillclimb.md
[refactoring]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/refactoring.md
[prototype]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/prototype.md
[visual-parity]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/visual-parity.md
[architect]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/architect/SKILL.md
[arena]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md
[swarm]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/swarm/SKILL.md
[interrogate]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/interrogate/SKILL.md
[blast-radius]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/blast-radius/SKILL.md
[tdd]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/tdd/SKILL.md
[typescript-best-practices]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/typescript-best-practices/SKILL.md
[no-comments]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/no-comments/SKILL.md
[unslop]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/unslop/SKILL.md
[bro]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/bro/SKILL.md
[technical-writing]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/technical-writing/SKILL.md
[laziness-protocol]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-laziness-protocol/SKILL.md
[foundational-thinking]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-foundational-thinking/SKILL.md
[redesign-from-first-principles]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-redesign-from-first-principles/SKILL.md
[attack-the-premise]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-attack-the-premise/SKILL.md
[subtract-before-you-add]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-subtract-before-you-add/SKILL.md
[minimize-reader-load]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-minimize-reader-load/SKILL.md
[outcome-oriented-execution]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-outcome-oriented-execution/SKILL.md
[experience-first]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-experience-first/SKILL.md
[exhaust-the-design-space]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-exhaust-the-design-space/SKILL.md
[build-the-lever]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-build-the-lever/SKILL.md
[model-the-domain]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-model-the-domain/SKILL.md
[boundary-discipline]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-boundary-discipline/SKILL.md
[type-system-discipline]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-type-system-discipline/SKILL.md
[make-operations-idempotent]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-make-operations-idempotent/SKILL.md
[migrate-callers-then-delete-legacy-apis]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md
[separate-before-serializing-shared-state]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md
