---
title: "調査と診断 ── コード・履歴・実行時の症状"
---

**[機能地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)で扱う場所**　「調査・診断」「実装・履歴・進捗を理解する」

図書貸出の一覧で、フィルターを切り替えたあとに画面が重くなるとします。「一覧はいつ再取得するか」「その実装を選んだ理由は何か」「操作後に実際に時間を使っている処理はどれか」。同じ一覧でも、問いによって必要な証拠が変わります。この章では、貸出一覧を想定例として、どの調査を頼み、何が返れば次の判断に進めるかを見ます。 [公式の調査ガイド][understand]

| 手元にあるものと知りたいこと | 選ぶプレイブック | 受け取るもの |
| --- | --- | --- |
| リポジトリや変更履歴があり、今の挙動や設計の経緯を知りたい。 | Investigation | 根拠を添えた説明。案を選ぶ依頼では、比較表と推奨案。 |
| 症状が出ている実行環境にアクセスでき、そこで起きていることを確かめたい。 | Runtime forensics | 実測の記録、機序を確かめた方法、該当するソースと採取物の場所。 |
| プロファイルやトレースが手元にあり、その記録から分かることを知りたい。 | Trace forensics | 記録を絞って得た所見、対応するソース、裏を取れた範囲。 |

![知りたいことから証拠を選ぶ。何が起きるか。コードと実際の入力。なぜ変わったか。変更履歴と記録。どこで遅くなるか。稼働中の計測や保存トレース。](/images/pstack-blueprint/illustrations/investigation.png)

章の内容をもとにした説明図。

## コードの仕組みと変更の経緯を調べる

たとえば `/poteto-mode` を付けて、次のように頼みます。 [Investigationの定義][investigation]

```text
貸出一覧の再取得が、どの操作で始まり、どこで止まるかを調べてください。
現在の処理の流れと、定期取得を採用した理由を分けて答えてください。
処理の流れにはファイルと関数、理由にはコミットやPRの出典を添えてください。
記録から分からないことはその旨を書き、コードは変更しないでください。
```

Investigationでは親のチャットが問いを受け持ち、対象のコードをたどります。採用理由を尋ねられたら `/why` も使います。選択肢を比べる依頼なら、利点と代償を並べて見解を返します。作業リストの分担前確認欄には、読み取り調査のため対象外と1行で記録します。回答の文章を `/unslop` で整え、根拠付きの説明や推奨案を渡したところで完了です。調査を受けて変更も頼む場合は、新しい依頼としてBug fixやFeatureに進みます。 [Investigationの手順][investigation] · [Unslopの定義][unslop]

| 聞きたいこと | 選ぶスキル | 根拠と返答 |
| --- | --- | --- |
| 一覧が開いてから再取得が止まるまで、どの処理が動くか。 | `/how` | 読み取り専用の調査担当を1つ立て、実装から処理の流れ、データ、関数の責務を説明する。 |
| なぜ定期取得を採用し、今の頻度を選んだか。 | `/why` | 導入時とその後のコミットやPRの議論を読み、当時の記述、現在の推論、記録から分からない点を区別する。 |
| 定期取得の仕組みと設計の背景を、引き継いだ人が説明できるようにしてほしい。 | `/teach` | サブシステムなら `/how` と `/why` を並行して使い、処理と判断を小さな図や説明でつなぐ。小さな変更なら、問いに合う一方で足りる場合もある。 |

たとえば実装から取得間隔を読めても、当時なぜその間隔を選んだかは履歴で裏を取ります。PRに「画面の再訪が少ないため」と書かれていれば出典を示し、その判断が今も妥当かは現在の利用データを見て考えます。理由が記録されていなければ、根拠のある推論と判断できない点を残します。 [Howの定義][how] · [Whyの定義][why] · [Teachの定義][teach]

## 症状を観測して原因を絞る

「フィルターを数回切り替えたあと、操作を止めても一覧が繰り返し描画される」という報告を受けたとします。調べられる実行環境があるか、渡された記録を解析する仕事かで、手順が分かれます。 [Runtime forensicsの手順][runtime] · [Trace forensicsの手順][trace]

### Runtime forensicsで、その場の挙動を確かめる

1. 症状が出る操作面を扱うツールを使い、実行中のプロセスから信号を採取します。この例なら、問題の操作を行ったブラウザーのCPUプロファイルなどです。メモリリークにはヒープスナップショット、画面表示の異常にはCDP（Chrome DevTools Protocol）のトレースが候補です。
2. 記録を絞り込みます。たとえば操作を止めた区間のCPUプロファイルで再描画の経路が目立ち、ログに定期取得が繰り返し現れたとします。この段階では、定期取得が描画を引き起こしているという仮説です。
3. 実行中のプロセスに一時的な計測を入れ、原因と考えた仕組みを確かめます。検証用のブラウザーで、フィルターの切り替え前後に有効なタイマーの数と登録元を記録します。タイマーが重複していたら、通常の定期取得を続けたまま、余分に登録されたタイマーだけを一時的に止めます。同じ操作、同じ観測時間で、余分な取得と描画が減るかを確かめます。この差を確認できれば、重複登録が余分な描画を生むという説明を裏付けられます。試した条件と回数を残し、登録元をソースのファイル、関数、行に結び付けます。

返却物は、何を測ったか、どの挙動に絞ったか、仮説をどう確かめたか、どのソースに対応したか、採取物がどこにあるかです。実行環境で仮説を確かめる一時的な操作までが診断の範囲です。介入できなかったり期待した差が出なかったりした場合は、動作を確認できた範囲、残る仮説、次に必要な観測を返します。 [Runtime forensicsの手順][runtime]

### Trace forensicsで、採取済みの記録を読む

同じ症状についてブラウザーの `.cpuprofile` だけを受け取ったなら、その記録を解析します。形式に合う読み取りツールを選び、SQLiteにサンプルや呼び出しフレームを並べて照会できる形にします。時間が集中するフレームから呼び出し経路をたどり、記録内のシンボル情報からソースのファイル、関数、行を特定します。対応を解決できなければ、その限界を報告します。ヒープの記録なら、対象のオブジェクトを保持し続ける参照をたどります。 [Trace forensicsの手順][trace]

比較できる前後の記録があれば、ソースに対応づけた処理が差を説明するか確かめます。たとえば同じ操作とデータで、タイマーの重複登録だけを防いだ版と比べます。CPUプロファイルのサンプルからは対象の呼び出し経路にかかった時間を見積もれます。描画の繰り返しが減ったかは、描画イベントを含む前後のトレースや、描画処理の呼び出しを数えたログで確かめます。記録が一つだけなら、「一覧を描画する経路に時間が集中している。取得の重複が原因かは、この記録から確認できない」というように、観測と、記録が支持する範囲の仮説を返します。返答には記録の形式と場所、分かったこと、ソースへの対応、比較による確認結果を含めます。 [Trace forensicsの手順][trace] · [Chrome DevToolsのプロファイルとトレース][chrome-trace]

どちらの手順でも、大きな記録の解析は別担当に任せ、親のチャットには根拠と所見を絞って戻します。これは調査を続けるのに必要な情報を会話に残す、Guard the Context Windowの原則に沿う進め方です。作業リストの分担前確認欄には、診断のため対象外と1行で記録します。 [Runtime forensicsの手順][runtime] · [Trace forensicsの手順][trace] · [原則の定義][guard]

原因を裏付ける証拠が足りなければ、何を追加で測るか、どの条件の記録が必要かを返します。原因を確かめてから変更を頼むときは、元の操作で不具合の解消を確かめる仕事ならBug fix、基準値からの性能改善を測る仕事ならPerf issueとして、証拠を添えて新しい依頼を送ります。 [Runtime forensicsの手順][runtime] · [Trace forensicsの手順][trace] · [Bug fixの手順][bug-fix] · [Perf issueの手順][perf-issue]

## 作業の経緯と現在地を復元する

昨日までの変更理由を覚えていても、手元のブランチやPRは進んでいることがあります。ここでは「どの範囲の記録から知りたいか」で入口を選びます。

| 欲しい結果 | 入口 | 確認する記録と返す内容 |
| --- | --- | --- |
| 「先週の貸出一覧まわりの仕事が今どうなっているか」を作業前に思い出す。 | `/recall` | 対象の期間・話題・ワークスペースを決め、過去の関連チャットと共有記録を確認する。ブランチやPRの現状を照合し、残る問題と次の一手に、根拠となるチャットID、PRや課題への参照を添える。参照できなかった情報源も示す。既定は直近7日。 |
| 離席中に **このチャット** で何が変わり、自分に何の判断が残ったか知る。 | `/ketchup` | 利用者がこのコマンドの直前に書いたメッセージ以降の変化を拾い、このチャットが扱ったPRやCIの現状を確かめる。変更と利用者の判断事項を返す。 |
| このチャットの変化を短い映像で把握する。 | `/ketchup-video` | 利用者がこのコマンドの直前に書いたメッセージ以降の変化を、採取済みの画面や差分、記録から字幕付きのスライド動画にする。動画は作業リポジトリの外で作り、判断事項はテキストで返す。 |
| 特定のチャットやブランチを途中から引き継いで進める。 | Session pickupプレイブック | 前任の記録と現行の作業状態を照合し、済んだことと再開点を明らかにして、残件を対応するプレイブックに渡す。引き継いだ主張は、元の目標に照らして実物で確かめる。 |

先に `/ketchup` を使っていても、動画の対象は `/ketchup-video` の直前を基準に決めます。通知や担当の報告は利用者のメッセージに数えません。判断事項は、起点より前から残っているものも拾います。参照先があれば添え、利用者への影響、リスク、推奨案を示します。画面の変化を伝えるときは採取済みの画像や動画を使い、手元に証拠がなければその旨を伝えます。 [Recallの定義][recall] · [Ketchupの定義][ketchup] · [Ketchup videoの定義][video] · [Session pickupの手順][pickup]

次章の[開発と改善](https://zenn.dev/h_m/books/pstack-blueprint/viewer/development)では、目的に合う変更手順と、設計・実装に使うスキルを扱います。原因調査を修正につなげる実行例は、[通知の不具合修正](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-93)で追います。

[understand]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/03-understand.md
[investigation]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/investigation.md
[unslop]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/unslop/SKILL.md
[how]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/how/SKILL.md
[why]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/why/SKILL.md
[teach]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/teach/SKILL.md
[runtime]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/runtime-forensics.md
[trace]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/trace-forensics.md
[chrome-trace]: https://chromium.googlesource.com/devtools/devtools-frontend/%2B/HEAD/front_end/panels/timeline/docs/tracing_profiling.md
[guard]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-guard-the-context-window/SKILL.md
[recall]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/recall/SKILL.md
[ketchup]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/ketchup/SKILL.md
[video]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/ketchup-video/SKILL.md
[pickup]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/session-pickup.md
[bug-fix]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/bug-fix.md
[perf-issue]: https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/perf-issue.md
