---
title: "依頼を作業に変える /poteto-mode"
---

**[機能地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)で扱う場所**　「依頼から完了まで」「導入・依頼を整える」

「貸出状況の一覧に、返却期限で絞り込む操作を追加して」と頼むと、エージェントは変更を始められます。ここに「今日が期限の貸出を含める」「絞り込みを解除すると元の一覧に戻る」と加えると、どんな結果を合格とするかまで伝わります。`/poteto-mode` では、この目的と合格条件から使うプレイブックを選びます。

![同じコードでも、欲しい結果で手順が分かれる。共通の対象。同じコードや画面。現状を知りたい。Investigationで調べる。動作を直したい。Bug fixで再現し修正。](/images/pstack-blueprint/illustrations/poteto-mode.png)

章の内容をもとにした説明図。

## 依頼には、欲しい結果と確かめ方を書く

次は、図書貸出の一覧に操作を追加する想定の依頼です。Cursorではスラッシュメニューで `/poteto-mode` を選んでから依頼を送ります。Claude Codeでは `/pstack:poteto-mode` を使います。スキルの添付方法や継続利用の設定は[Claude Codeで試す](https://zenn.dev/h_m/books/pstack-blueprint/viewer/extending-pstack#claude-codeで試す)で扱います。 [公式の依頼ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/02-poteto-mode.md#what-goes-in-a-prompt)

```text
貸出一覧に「今日までが返却期限」の絞り込みを追加してください。
現行の一覧には返却期限が表示されています。期限の基準日はアプリの表示と同じ日本時間で扱ってください。
時計を2026年12月1日00:30（日本時間）に固定し、期限が11月30日・12月1日・12月2日の貸出A・B・Cを用意してください。絞り込んだ状態でAとBだけが表示され、解除すると同じ3件が戻れば合格です。
データ移行は行いません。ローカルでの動作確認と証拠の保存で止めてください。pushとPR作成は行わないでください。
固定した時刻の記録と、絞り込む前、絞り込んだあと、解除したあとの画面を残してください。画面では各貸出のIDと期限を読み取れるようにしてください。
```

| 依頼に入れた情報 | 上の例で何が決まるか |
| --- | --- |
| 目的 | 一覧に「今日までが期限」の絞り込みを追加する。 |
| 合格条件 | 絞り込み後は11月30日と12月1日が期限のA・Bだけが表示される。解除後は同じ3件に戻る。 |
| 分かっている事実 | 現行の一覧に返却期限が表示されている。 |
| 制約 | 日本時間で期限を判定し、データ移行は行わず、ローカル検証で止める。 |
| 欲しい証拠 | 固定時刻の記録と、各貸出のID・期限を読める操作前、絞り込み後、解除後の3画面。 |

この時刻を選んだのは、日本では12月1日、UTCでは11月30日になるためです。両方で日付が同じ時刻を選ぶと、今日の基準にUTCを使う誤りを見分けられません。

目的と合格条件を先に書き、ほかの項目は伝えることがあるときに足します。観測した症状やログは早めに渡すと、エージェントが調べる範囲を絞れます。原因が推測の段階なら、まず観測した事実から問題を言い直してもらうと、最初から一つの仮説に沿って調べるのを避けられます。 [公式の依頼ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/02-poteto-mode.md#say-the-goal-not-the-ceremony)

## 同じ対象でも、依頼する結果が変わると手順が変わる

上の例では新しい操作を追加するので、Featureが該当します。同じ貸出一覧について尋ねても、問いを変えると到達点が変わります。次の表は、公式の振り分け規則を貸出一覧に当てはめた例です。エージェントの実行ログは[第3部の実演](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-90)で扱います。 [公式ガイドの振り分け](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/02-poteto-mode.md#what-happens-to-your-prompt)

| 依頼すること | 該当するプレイブック | 受け取るもの |
| --- | --- | --- |
| 期限がどこで計算されるか調べる。変更はしない。 | Investigation | 根拠のファイルと行を添えた説明。 |
| 今日が期限の貸出が既存の絞り込みから漏れる。 | Bug fix | 再現、原因、修正差分、同じ操作での再確認。 |
| 「今日までが期限」で絞り込む機能を加える。 | Feature | 新しい操作が通り、解除後に元へ戻ると確認できる変更。 |
| 一覧の構造を整理する。表示と操作は現行のまま。 | Refactoring | 構造の差分と、挙動が保たれた証拠。 |
| 同じ3万件で一覧の初回表示が1.8秒かかる。短縮したい。 | Perf issue | 指定条件での修正前後の実測と、何が変わったかの説明。 |

## 選んだ手順を開始時の作業リストで確認する

依頼を受けたチャットが、作業全体の進行を担当します。`/poteto-mode` の定義に沿って原則の一覧を読み、依頼に合うプレイブックを開きます。作業リストの先頭には、プレイブックの手順を原文のまま一項目ずつ並べます。工程で必要になったスキルを読み、判断で原則を使うときは個別の定義も確認します。報告には、適用した原則名と、その原則によって変わった判断を残します。 [公式READMEのUsage](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md#usage) · [モードの処理規則](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md)

作業リストの表示は実行環境で変わります。Claude Codeでは `TodoWrite` が使えるセッションならそれを使います。使えない場合は応答内に手順を書いて、工程ごとに更新します。工程の途中で別のスキルを使うときは、Claude Code版では対象の `SKILL.md` を読んで指示に従います。 [Claude Codeアダプターの対応表](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#tools)

以下は、固定版のFeatureの序盤を貸出一覧の依頼に当てはめた読み方の例です。作業リストに転記される手順の意味を、この題材の言葉で説明します。

1. 貸出一覧の表示と期限計算をたどる。
2. `/architect` の定義に沿って、絞り込みのデータと処理の配置を設計する。
3. 分担前の確認を、次の四つの独立した作業リスト項目として記録する。該当しない項目も `n/a: 理由` として残す。
   - 先に解消すること。並行作業を始める前に通す確認は何か。
   - 独立に進められる作業。同じファイルや同じ状態を書き換えずに進められる作業は何か。
   - 共有される可変状態。まず担当ごとに書き込み先を分けられるかを確認する。同じ対象への書き込みが整合性を保つために必要なら、その理由と書き込みの順番を記録する。
   - 安全に進めるための最小限の分担。実装の委任先を1担当に絞る場合は、その理由を記録する。
4. 変更範囲と合格条件を渡し、実装を委任する。
5. 稼働中の一覧を操作し、絞り込みの前後と解除後の画面を保存する。プロジェクトに対応する検証スキル（例 `verify-library`）があれば、その手順に従う。実画面を操作できなければ、確認できなかった操作と理由を報告する。 [プロジェクトの検証スキル](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md#create-a-project-verification-skill)

たとえば表示と絞り込みが一つの変更にまとまる場合は、独立に進められる作業の項目に `n/a: 表示と絞り込みで同じ一覧を変更するため` と残します。

Investigationでは、対象コードをたどって根拠を添えた回答を返すのが到達点です。現状を調べてほしかったのにリストに実装が入っていたら、「根拠付きの説明が返れば完了。コード変更は行わない」と依頼を言い直します。 [Featureの手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/feature.md) · [Investigationの手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/investigation.md)

作業リストは、どう進めたかを知る材料です。Prove It Worksの原則に沿い、合格は実際に操作した結果で判断します。この例なら、固定時刻を確認し、画面でA・Bの期限が11月30日と12月1日であること、絞り込みではその2件だけが残り、解除後は元のA・B・Cに戻ることを確かめます。 [Prove It Worksの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-prove-it-works/SKILL.md) · [検証の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/06-verify-and-ship.md#state-the-finish-condition-up-front)

標準のFeatureは、終盤に `Opening a PR` を含みます。この例ではローカル検証と証拠の保存を終点に指定します。着手時には、標準手順の転記とあわせて、pushと `Opening a PR` が今回の実行対象外だと明記されているかを確認します。PR作成などの操作を禁止する要件があるなら、環境側のツール権限や、認証情報を渡さない実行環境で制限します。 [Featureの終盤](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/feature.md) · [Claude Codeの権限制御](https://code.claude.com/docs/en/best-practices#enforce-the-rules-that-cant-have-exceptions)

## 依頼が固まらないときの四つの入口

下の表ではCursorで入力するコマンド名を使います。Claude Codeで直接入力するときは、`/pstack:sharpen` のように `pstack:` を先頭に付けます。 [Claude Codeでのコマンド名](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#tools)

| 困っていること | 選ぶスキル | 返ってくるもの |
| --- | --- | --- |
| AIが意図をどう解釈したか知りたい。 | [`/in-your-own-words`](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/in-your-own-words/SKILL.md) | AIが理解した目的と問題の言い直し。 |
| やりたいことは分かるが、材料や検証方法が弱い。 | [`/sharpen`](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/sharpen/SKILL.md) | 参照する資料、具体的な手法、正しさを確かめる方法を補った依頼文。実験で選べる案と、人に残す製品上の判断も分ける。 |
| 何を問題として扱うか、そもそも言葉にしにくい。 | [`/reframe`](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reframe/SKILL.md) | 手元の記述やコードをもとに、識別に使える専門用語、実在する例、隣接分野の類例、書き換えた依頼文。 |
| pstackのどこから始めるか分からない。 | [`/poteto-help`](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-help/SKILL.md) | 問いへの回答、根拠へのリンク、次に送れる依頼文。使い方を尋ねた段階では作業の実行に進まない。 |

`/sharpen` で整えた依頼文を読んだら、成果と検証方法が自分の目的に合うか確認し、実行を頼みたいときに送ります。スキルを指定するのは「この比較には `/arena` を使って」のように、工程の選択を明示したいときです。依頼にスキルの順番まで列挙すると、プレイブックに含まれる工程を飛ばしたり並べ替えたりすることがあります。 [スキルを指定する場合の公式ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/02-poteto-mode.md#leave-it-running)

## 仕事を続ける、切り替える、手順から組み立てる

- **同じ仕事を続ける。** 依頼と合格条件が会話にあり、継続モードなどで `/poteto-mode` が有効なら、「未確認の解除操作を確認して」のように差分だけ伝えます。
- **別の仕事に切り替える。** `/poteto-mode` が有効な会話で `new task` と書き、新しい目的を渡すと、手順を選び直します。有効でなければ、そのメッセージでモードを呼び出します。たとえば「new task。貸出一覧の期限の計算箇所を調べて。コード変更は行わない」と頼みます。 [別件への切り替え](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/02-poteto-mode.md#switch-tasks-with-new-task)
- **仕事に合わせて手順を設計し、実行する。** 大規模・横断的・無人の作業や適合する手順がない作業は `/figure-it-out` の対象です。最初に合格条件と範囲を具体化し、独立に検証できる単位と順番を設計します。その手順で実行と検証を進め、判断を記録します。 [Figure it outの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/figure-it-out/SKILL.md)
- **複数段階の計画書を受け取る。** 計画書を成果物として欲しい場合は `/poteto-mode` にその範囲を指定します。Multi-phase planでは、段階の依存関係と検証条件を計画書に残し、渡した時点で止まります。実装は人が開始を明示した時点で始まります。 [複数段階の計画](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/multi-phase-plan.md)

次章の[調査と診断](https://zenn.dev/h_m/books/pstack-blueprint/viewer/investigation)では、コードの現在の仕組み、変更の経緯、実行中の症状を調べる依頼を見比べます。実際に不具合修正の手順が選ばれた記録は、[通知の不具合修正](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-93)で追います。
