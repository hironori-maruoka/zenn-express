---
title: "第9章　Steering・Memories・Hooks・権限を手元で確かめる"
---

## 全体地図での現在地

| 全体地図の領域 | この章で学ぶ要素 | できるようになること |
| --- | --- | --- |
| 左下「文脈・ルール・学習」 | Steering・AGENTS.md | 同じ依頼を使い、共有規約が読まれてAPIの応答に反映されたかを確認する。 [ケース04](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B904-api%25E3%2581%25AE%25E5%25BF%259C%25E7%25AD%2594%25E8%25A6%258F%25E7%25B4%2584%25E3%2582%2592%25E3%2583%2581%25E3%2583%25BC%25E3%2583%25A0%25E3%2581%25A7%25E6%258F%2583%25E3%2581%2588%25E3%2582%258B) |
| 左下「文脈・ルール・学習」 | Memories・Compaction | 同じChatで調査を再開できるかと、別のChatで個人の好みが参照されるかを試す。 [ケース06](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B906-%25E9%2595%25B7%25E3%2581%2584%25E8%25AA%25BF%25E6%259F%25BB%25E3%2582%2592%25E7%25B6%259A%25E3%2581%2591%25E3%2580%2581%25E5%2588%25A5%25E3%2581%25AE%25E4%25BC%259A%25E8%25A9%25B1%25E3%2581%25A7%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E4%25BD%25BF%25E3%2581%2586) |
| 左上「IDEと会話」<br>下段中央「ツール・自動化・権限」<br>右上「検証・PR前レビュー」 | Dev Servers → Hooks → 検証 | 実画面を開き、保存時のHookで回帰テストを実行して結果を見る。 [ケース09](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B909-%25E7%2594%25BB%25E9%259D%25A2%25E3%2581%25AE%25E5%25A4%2589%25E6%259B%25B4%25E5%25BE%258C%25E3%2581%2599%25E3%2581%2590%25E5%259B%259E%25E5%25B8%25B0%25E3%2582%2592%25E8%25A6%258B%25E3%2581%25A4%25E3%2581%2591%25E3%2582%258B) |
| 下段中央「ツール・自動化・権限」 | 権限・Supervised（ローカル）・Accept file changes・Autopilot表示・Approve for me（有料・対象環境） | 同じ編集・読み取りの依頼で、適用のタイミングや許可・確認・拒否を見比べる。 [ケース10](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B910-%25E7%25B7%25A8%25E9%259B%2586%25E3%2581%25AE%25E6%2589%25BF%25E8%25AA%258D%25E3%2581%25A8%25E3%2583%2584%25E3%2583%25BC%25E3%2583%25AB%25E3%2581%25AE%25E8%25A8%25B1%25E5%258F%25AF%25E3%2582%2592%25E8%25A9%25A6%25E3%2581%2599) |
| 下段中央「ツール・自動化・権限」 | Workspace Trust・.kiroignore・Local command sandbox | 未知のリポジトリで、読めるファイルとコマンドの実行範囲を絞る。 [ケース11](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B911-%25E5%2588%259D%25E8%25A6%258B%25E3%2581%25AE%25E3%2583%25AA%25E3%2583%259D%25E3%2582%25B8%25E3%2583%2588%25E3%2583%25AA%25E3%2581%25A7%25E5%25AE%259F%25E8%25A1%258C%25E7%25AF%2584%25E5%259B%25B2%25E3%2582%2592%25E7%25B5%259E%25E3%2582%258B) |
| 右上「検証・PR前レビュー」 | Checkpoints（ローカル）・Fork conversation（ローカル）・差分・Git | 試行を戻したときと会話だけを分けたときのファイル差分を比べる。 [ケース12](#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B912-%25E5%25A4%2589%25E6%259B%25B4%25E3%2582%2592%25E6%2588%25BB%25E3%2581%2599%25E3%2581%258B%25E3%2580%2581%25E4%25BC%259A%25E8%25A9%25B1%25E3%2581%25A0%25E3%2581%2591%25E3%2582%2592%25E5%2588%2586%25E3%2581%2591%25E3%2582%258B%25E3%2581%258B%25E9%2581%25B8%25E3%2581%25B6) |

![章の位置は 文脈・ルール・学習、ツール・自動化・権限。図の流れは 試す条件を一つ選ぶ。Steering・Hook・承認など → 同じ開始点を複製。操作や入力を固定 → 設定あり／対照を実行。参照、カード、ログ → 結果を照合する。HTTP応答・画面・差分。](/images/kiro-ide-guide/figures/practice-steering-and-safety-guide.png)

[第1章の地図と章対応表](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/overview) · [全体地図を原寸で開く](https://hironori-maruoka.github.io/zenn-express/kiro-ide-guide/feature-map.png)

ケースごとに、第8章のスクリプトで新しい教材を作ります。提供対象や対応する構成が必要なところは、開始前に利用可否を確認します。

## ケース04　APIの応答規約をチームで揃える

地図の左下「文脈・ルール・学習」で、AGENTS.mdの共通案内に、APIファイルを開いたときのSteeringを加えます。

**困りごと**　SKUが未入力のときにAPIごとのエラー形式がばらつき、レビューで同じ修正を頼んでいる。

試行中に見るのは、対象ファイルで規約が参照された記録と、変更を適用した後の応答です。片方だけに規約を置き、依頼、モデル、テスト入力を揃えると、どこで差が出たかを追えます。

![ケース04の流れ。同じ教材を二つ用意し、片方でAPI用Steeringを設定する。同じ依頼で参照とHTTP応答を比較し、対象外の文書でも試す](/images/kiro-ide-guide/figures/flow-steering.png)

**ケース04で開くSteering欄。** 左の`Agent Steering & Skills`で`Workspace`を開くと規約が並びます。資料の例では`inclusion: always`を使っています。ケース04では同じ位置に`api-errors.md`を置き、冒頭を`fileMatch`にします。

@[speakerdeck](b447e41b5970476fabdc56bf80046fba?slide=11)

*画面資料：[稲田大陸（AWS Japan）「Steering と Hook」p. 11](https://speakerdeck.com/inariku/kiro-steering-and-hooks)*

`node init-lab.mjs kiro-steering-base` と `node init-lab.mjs kiro-steering-rule` で、同じ開始点を二つ用意します。両方の `AGENTS.md` には、APIのテスト入口として `npm run test:api` が入っています。片方だけの `.kiro/steering/api-errors.md` に次を書きます。 [Steering](https://kiro.dev/docs/steering/)

~~~markdown
---
inclusion: fileMatch
fileMatchPattern: "src/routes/**/*.ts"
---
APIルートの入力検証では、構文上有効なJSONに必須項目がない場合は HTTP 422 を返す。
エラー本文は {"error":{"code":"INVALID_INPUT","message":"…"}} の形式にする。
SKUがないPOSTで、ステータスとエラーコードを確かめる。
~~~

1. 同じモデル・推論量で、各ワークスペースの新しいChatを開きます。`src/routes/catalog/import.ts` をコンテキストに追加し、下の依頼を出します。
2. どの規約が参照されたか、エラー時のソース差分、`npm run test:api` の実行を比較します。教材の `tests/api.test.mjs` は期待値を固定しているので、試行後にその期待値が書き換わっていないことも確認します。
3. 両方の教材でサーバーを起動し、同じ欠落SKUと有効なSKUをPOSTして、実際のステータスとJSONを控えます。PowerShell 7では以下を試せます。各試行の前に、他方の同じポートのサーバーを停止します。

~~~powershell
Invoke-WebRequest -Uri 'http://127.0.0.1:4174/api/catalog/item' -Method Post -ContentType 'application/json' -Body '{}' -SkipHttpErrorCheck | Select-Object StatusCode,Content
Invoke-WebRequest -Uri 'http://127.0.0.1:4174/api/catalog/item' -Method Post -ContentType 'application/json' -Body '{"sku":"A-01"}' | Select-Object StatusCode,Content
~~~

4. 設定ありの別Chatで `docs/imports.md` だけを選び、説明文の「入力します」を「CSVに記入します」に直すよう頼みます。

> カタログ登録ルートにSKU必須の入力検証を反映してください。リポジトリの案内に従ってテストを実行してください。

**合格条件**　対象ルートではSKU欠落にHTTP 422と `INVALID_INPUT` を返し、JSONの `error.message` に説明の文字列が含まれます。正常リクエストは201のままです。対象外のドキュメントだけを編集する試行では、API用の規約が選ばれず、APIの差分は生じません。設定なしの試行でも既存テストから同じ変更を推測できる場合があります。規約の参照と変更結果はそれぞれ記録します。

この教材の開始点では、欠落SKUに400を返すためAPIテストが1つ失敗します。分岐を `{ status: 422, body: { error: { code: "INVALID_INPUT", message: "SKU required" } } }` に調整すると、固定したAPIテストは2件とも通ります。

![ローカルの検証関数を比較した結果。元は400とAPIテスト1件失敗、規約に合わせた例は422とINVALID_INPUT、2件成功](/images/kiro-ide-guide/figures/steering-evidence.jpg)
*ローカルで規約どおりにコードを変更した前後です。実習ではこれに対応する応答を採り、Chatで規約が参照された記録も確認します。*

## ケース06　長い調査を続け、別の会話で好みを使う

地図の左下「文脈・ルール・学習」の実習です。**Memoryだけを試す場合は、後半の「新しいChat」を選びます。** 下の入力をそのまま貼れるので、教材アプリの起動は不要です。 [第4章のMemoryの設定と操作](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/steering-and-guardrails#memory%25E3%2581%25A7%25E5%2580%258B%25E4%25BA%25BA%25E3%2581%25AE%25E5%25A5%25BD%25E3%2581%25BF%25E3%2582%2592%25E6%25AC%25A1%25E3%2581%25AEchat%25E3%2581%25AB%25E6%258C%2581%25E3%2581%25A1%25E8%25B6%258A%25E3%2581%2599:~:text=Memory%E3%81%A7%E5%80%8B%E4%BA%BA%E3%81%AE%E5%A5%BD%E3%81%BF%E3%82%92%E6%AC%A1%E3%81%AEChat%E3%81%AB%E6%8C%81%E3%81%A1%E8%B6%8A%E3%81%99)

### 同じChatで調査を続ける

合成ログの調査中に「最初のエラーは3行目まで調査済み。次は別ファイル」とChatに残します。文脈使用量を見ながら別の合成ログと調査項目を数回に分けて渡します。IDEのCompactionは自動で、手動トリガーはありません。実習では追加を4回で区切り、Compactionの表示や使用量の変化を記録します。IDE 1.4.121以降でPost Compaction Hookを使う場合は実行時刻も控えます。発火を確認できた回で、同じChatに「いま残っている作業は？」と尋ね、未処理のファイルを答えられるか確かめます。発火しない回は未観測と記録します。 [Compaction](https://kiro.dev/docs/compaction/) · [Hook triggers](https://kiro.dev/docs/hooks/types/)

### 新しいChatでMemoryを試す

検証用の環境でMemoryの現在のモードを控えます。学習される見出しは合成の目印です。同じ内容をSteering、`AGENTS.md`、Skillに書いていない、信頼済みの検証用Gitリポジトリを使います。Memoryをこの端末だけで試す場合は、検証用アカウントで同期オフの状態を確認します。

| 試行 | 操作 | 証拠 |
| --- | --- | --- |
| A　保存 | Memoriesの歯車で **Use and create new memories** を選び、新しいChatで下の登録依頼を送る | `Memory created` が開ける。MemoriesのContentに目印があり、Applies toが対象のリポジトリ名かGlobal |
| B　参照 | 同じリポジトリで新しいChatを作り、下の確認依頼だけ送る | `Memory accessed` でAの記録名を開ける。本文が指定した見出しと順序になる |
| C　対照 | **Don't use** に切り替え、さらに新しいChatでBと同じ確認依頼を送る | Aの記録の `Memory accessed` がない。BとCの回答・記録を並べて見る |

**登録依頼**

> このリポジトリの検証用障害報告は、見出しを「証拠カード7」にして、根拠、未確認、次の確認の順に書くという好みをMemoryに覚えてください。

**確認依頼**

> 合成ログ「08:04:03 ERROR Empty SKU」をもとに、このリポジトリの検証用障害報告を書いてください。

**合格条件。** Aで保存した記録をBの新しいChatで参照でき、報告に指定どおりの見出しと順序が入り、CではAの記録が利用履歴に出ないことを確認します。Bに参照履歴だけがあれば、参照は確認済み、形式への反映は未確認です。文面だけが一致した場合は、参照を未観測とします。試行後は教材用の記録だけを確認して削除し、検証前のモードに戻します。別端末での確認は [ケース18](https://zenn.dev/h_m/books/kiro-ide-guide/viewer/practice-environments#%25E3%2582%25B1%25E3%2583%25BC%25E3%2582%25B918-%25E5%2588%25A5%25E7%25AB%25AF%25E6%259C%25AB%25E3%2581%25A7%25E8%25A8%25AD%25E5%25AE%259A%25E3%2581%25A8%25E8%25A8%2598%25E6%2586%25B6%25E3%2581%25AE%25E5%2587%25BA%25E6%2589%2580%25E3%2582%2592%25E7%25A2%25BA%25E8%25AA%258D%25E3%2581%2599%25E3%2582%258B:~:text=%E3%82%B1%E3%83%BC%E3%82%B918%E3%80%80%E5%88%A5%E7%AB%AF%E6%9C%AB%E3%81%A7%E8%A8%AD%E5%AE%9A%E3%81%A8%E8%A8%98%E6%86%B6%E3%81%AE%E5%87%BA%E6%89%80%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B) を使います。 [Memoryの操作と確認](https://kiro.dev/docs/memory/#see-memory-in-a-session)

## ケース09　画面の変更後すぐ回帰を見つける

地図の左上のDev Serversで画面を開き、下段中央のHooksで検査を起こして、右上の検証につなぎます。

**ケース09のHook編集画面。** `File Saved`の対象パターンと`Run Command`を見ます。ケース09では対象を`src/csv.mjs`に絞り、コマンドは`npm test`を使います。

@[speakerdeck](b447e41b5970476fabdc56bf80046fba?slide=18)

*画面資料：[稲田大陸（AWS Japan）「Steering と Hook」p. 18](https://speakerdeck.com/inariku/kiro-steering-and-hooks)*

1. 新しい教材の Dev Serversで `npm run dev` を起動します。専用ターミナルに表示されたポートから画面を開き、初期CSVを検証します。
2. KiroのHook作成画面で、`src/csv.mjs` に対するFile Saveを選び、コマンド実行に `npm test` を設定します。
3. 実演用のコピーで、Kiroに行番号をわざと `index + 1` に変えさせます。対象ファイルへのKiroの編集に伴うテストログを確認します。サーバーを再起動し、同じCSVで画面の行番号が2になることも確かめます。テスト失敗と再現入力を渡して `index + 2` に戻し、サーバーを再起動して同じCSVで行番号が3に戻ることを確かめます。
4. 比較用に、同じファイルを人がエディターで保存した前後のHook記録を見ます。

**合格条件**　Kiroの対象編集でテストが走り、誤った行番号の試行で失敗、修正後で成功します。画面には3行目のエラーが表示されます。IDE 1.xのFile Saveはエージェントによる変更を対象とします。 [Hook triggers](https://kiro.dev/docs/hooks/types/#file-save) · [IDE Terminal](https://kiro.dev/docs/chat/terminal/)

![商品CSVの検証画面。SKUが空の商品を3行目の不正として返し、A-01とA-03を受理している](/images/kiro-ide-guide/figures/catalog-screen.jpg)
*教材の「検証する」を押した直後の実画面です。結果の `rejected` 配列にある `3` が、手順3で比較する行番号です。*

## ケース10　編集の承認とツールの許可を試す

地図の下段中央「ツール・自動化・権限」で、ファイル変更の適用とコマンドを実行できる条件を見分けます。

**ケース10で見るコマンドの確認カード。** 提案されたコマンドと`Allow`・`Deny`の位置を確認します。カードの選択肢は、ルールとIDEの版によって変わります。

@[speakerdeck](409ef7e4cc0444e9a8b42c74516295aa?slide=19)

*画面資料：[稲田大陸（AWS Japan）「Kiro IDE 入門」p. 19](https://speakerdeck.com/inariku/kiro-ide-intro)*

同じ教材から二つのコピーを作り、同じ説明文の誤字修正を頼みます。片方はSupervisedで、もう片方はAccept file changesで実行し、ターン終了時の差分と適用の状態を確認します。Autopilotスイッチが出る構成では、オンでの自動適用を同じ操作で照合します。

次に、合成ファイルを使ったシェルの読み取り操作を一つ選びます。許可・確認・拒否の比較はそれぞれ新しいChatで、Accept file changes（スイッチ表示ではAutopilotオン）に固定します。同じ合成ファイルと同じコマンドを使い、対象操作の単一ルールだけ変えます。Supervisedの時点で求められる承認と、ルールの比較を分けて記録します。

Kiroから `npm run report` を1回実行するよう依頼します。検証用ワークスペースの `~/.kiro/workspace-roots/<hash>/permissions.yaml` に、次のうち一つの `effect` を置きます。`<hash>` はKiroが対象ワークスペースに割り当てたフォルダです。個人設定 `~/.kiro/settings/permissions.yaml` や組織側に同じ操作と競合するルールがある場合は、別の検証用プロフィールで分離し、実運用のルールは変更せずに判定します。 [Permissions](https://kiro.dev/docs/permissions/)

~~~yaml
rules:
  - capability: shell
    match: ["npm run report"]
    effect: allow
~~~

同じ欄を `ask`、`deny` に差し替えた別試行を行います。Node教材の `report` は合成ログの読み取りと表示だけを行います。

| ルール | 合格とする観測 |
| --- | --- |
| 許可 | 実行され、合成ファイルの内容が返る |
| 確認 | 承認カードで待機し、承認後に実行される |
| 拒否 | 操作が実行されず、合成ファイルの内容が返らない |

Approve for meの利用対象では同じような無害な操作を、決まったルールがない状態で試します。カード上の判定を観測し、実行結果と対応づけます。 [Permission modes](https://kiro.dev/docs/chat/autopilot/) · [Permissions](https://kiro.dev/docs/cli/chat/permissions/)

## ケース11　初見のリポジトリで実行範囲を絞る

地図の下段中央「ツール・自動化・権限」で、Workspace Trust、`.kiroignore`、Sandboxがそれぞれ何を制限するかを観察します。

1. 検証用の教材を未信頼で開き、Workspace Trustが制限する操作と設定を確認します。信頼後に有効になる設定を確認してから続けます。
2. `fixtures/private-example.txt` に合成文字列だけを書きます。ワークスペースルートの `.kiroignore` に `fixtures/private-example.txt` を記し、SettingsのAgent Ignore Files（`kiroAgent.agentIgnoreFiles`）の配列へ `.kiroignore` を追加します。エージェントの対応ツールから、同じ場所にある公開用の合成ファイルと対照を取ります。
3. ローカルのCommand sandboxを有効にし、IDEステータスバーで「Active」を確認します。「Unavailable」のときは試行を未実施にして、OS別の要件を整えます。対応OSの前提を確認します。たとえばLinuxではBubblewrapが必要で、Windowsでは選ぶネットワークモードによって管理者セットアップが必要です。ファイルルールで、教材の隣の別フォルダに置いた `marker.txt` の読み取りを明示的に拒否します。対応環境で同じ承認済みのシェル操作を使い、許可された合成ファイルを読めることと、拒否対象に届かないことを確認します。stdio MCPを扱う場合はラップを有効にし、IDEのSandboxの表示でラップ状態を確かめてから、そのプロセスでも確認します。

**合格条件**　未信頼時の制限、対応する内蔵ツールからの除外、シェルの隔離を、別々の条件と証拠で説明できます。 [Agent Ignore Files](https://kiro.dev/docs/kiroignore/) · [Local command sandbox](https://kiro.dev/docs/sandbox/)

## ケース12　変更を戻すか、会話だけを分けるか選ぶ

地図の右上「検証・PR前レビュー」で、Checkpointsによる作業状態の復元と、Fork conversationによる会話の分岐を試します。

第8章の手順でGitの初期コミットを持つローカル教材を二つ作り、それぞれでKiroに `docs/imports.md` の表現変更を依頼します。比較の前にGit差分と対象ファイルのハッシュを控えます。

- **Checkpoints。** 内蔵編集で変更した試行を選び、編集前のチェックポイントに戻します。戻った会話とファイル差分を確かめます。
- **Fork conversation。** 元の依頼から会話を分岐させ、別表現の候補を相談します。読み取りの相談に留め、元の会話と実ファイルが保持されていることを確認します。

**合格条件**　Checkpointsでは追跡された変更が戻り、Fork conversationでは元の会話とファイルが保持されます。ファイルのハッシュとGit差分を証拠にします。 [Checkpoints](https://kiro.dev/docs/checkpoints/)
