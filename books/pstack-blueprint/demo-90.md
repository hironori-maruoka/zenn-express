---
title: "第3部　見慣れない在庫CLIの依頼を読み解く"
---

「棚卸しの差が見えるようにしたい」。この依頼を受けたとき、まず確かめたいのは、現行のCLIが何と何の差を出しているかです。今回の教材では「帳簿と実棚の差」と「入荷予定を含む見込み」を切り分け、値の根拠を示した上で、次の改修依頼を組み立てます。

| 今回使うもの | 依頼の中での働き |
|---|---|
| Investigation | 現在の処理を読み取り専用で調べ、コードと実行結果を根拠に答える |
| /setup-pstack、/poteto-help、/poteto-mode | 設定を準備し、入口を選び、依頼に対応する手順で調査を進める |
| /in-your-own-words、/sharpen、/reframe、/how | ゴールを言い直す、依頼文を深める、概念を捉え直す、処理の流れを説明する |
| Foundational Thinking | 改修に入る前に、事実と派生値を分け、型と集計キーを選ぶ |

![在庫CLIの相談を、検証できる改修案へ。曖昧な相談。棚卸し差を分かりやすく。現行の事実。PENは帳簿10・実棚8・差−2。次に渡す依頼。確定した差と入荷予定を別に扱う。](/images/pstack-blueprint/illustrations/demo-90.png)

本文の実演記録をもとにした説明図。

## 教材と最初に確かめること

教材は、入出庫イベントと実棚の数を1件のスナップショットとして読む小さなCLIです。実サービスや業務データの接続は必要ありません。以下の4ファイルを同じディレクトリ構成で用意します。教材ファイルは章末の相対パスで保存します。

```bash
(cd fixture && node cli.mjs data/snapshot.json)
```

```json
{"sku":"PEN","book":10,"counted":8,"variance":-2}
{"sku":"PAD","book":7,"counted":8,"variance":1}
```

PENの帳簿は受領12個から出庫2個を引いた10個です。数えたのは8個なので、差は−2個。入荷予定の6個は帳簿に入りません。PADは帳簿7個、実棚8個なので＋1個です。ここで観察できるのは過不足で、差が生じた原因は別途調べます。

今回使った環境はWSL Ubuntu 24.04、Node.js 24.11.0、Claude Code 2.1.332、Claude Proのサブスクリプション認証、Sonnet 5.5です。pstackは公式 v0.15.49 の固定コミット `4d5593ed7f5d978ab643800443aad3d8c131d289` を使いました。Windows側の通常設定と、実行に使ったWSL側の設定は独立しています。手元では利用する環境で `claude auth status` を実行し、`loggedIn` が `true`、`authMethod` が `claude.ai` であることを確かめます。 [固定版pstack](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 固定版を用意する

追試では、Bashで公式プラグインを取得し、実演と同じコミットを指定します。以下は練習用の作業フォルダーで実行します。

```bash
git clone https://github.com/cursor/plugins.git cursor-plugins
git -C cursor-plugins checkout --detach 4d5593ed7f5d978ab643800443aad3d8c131d289
export PSTACK_PLUGIN_DIR="$PWD/cursor-plugins/harness/pstack/claude-code"
test -f "$PSTACK_PLUGIN_DIR/docs/harness/claude-code.md"
```

## 設定の提案から読み込みまで

`/pstack:setup-pstack` で、モデルを役割別に選びます。教材の操作役として推論予算を `medium` にし、役割表を確認してから2ターン目で設定を承認しました。今回の役割はすべて `inherit-parent` です。初回の役割案にはOpusとFableがありましたが、モデルごとの実起動はこの場で検証していないため、承認時に親モデルを使う形にそろえました。この設定では `arena runners` は3席でも、別ベンダーの審査は成立しません。 [設定スキル](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/setup-pstack/SKILL.md)

Claude Code用アダプターが指定する `~/.claude/rules/pstack-models.md` への書き込みは、非対話モードでは拒否されました。同じセッションを対話モードで再開し、教材用の空ディレクトリをそのプロセスだけで `~/.claude` に重ねた状態で、提示されたファイル1件への書き込みを許可しました。`Write` の成功と、13行のルールファイルが隔離先に生成されたことを確認しました。

同じ内容のルールを別の検証用プロジェクトの `.claude/rules/pstack-models.md` に配置して起動すると、ファイルを読むツールを使わずに、`medium (high)`、`feature, refactoring` の `inherit-parent`、`arena runners` の3席を回答できました。ここで調べたのは、別プロジェクトでその3点が読み込まれることです。後続の実演は分離したセッションで起動し、検証用ルールの適用や担当モデルの切り替えを試した実行には数えません。

手元で設定を試す場合は、既存のルールを変更してよい検証環境を用意します。`/setup-pstack` は `~/.claude/rules/pstack-models.md` があれば全体を上書きし、その設定は新しいセッションから使われます。教材のために試すなら、実演と同様にルールの保存先を隔離します。普段使う設定を意図的に更新する場合は、既存のファイルを退避してから続けます。 [Claude Codeアダプターの設定手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md#setup-pstack)

隔離済みの検証環境、または既存ルールを更新すると決めた環境の教材フォルダーから、対話モードで起動します。最初に `$PSTACK_PLUGIN_DIR/docs/harness/claude-code.md` を読んでもらい、この文書は固定版のプラグイン配下にあり、公式リポジトリの `pstack/docs/harness/claude-code.md` と同じ内容です。次に `/pstack:setup-pstack` を入力します。予算と役割表を確認して承認し、ファイルの作成・編集を求められたら許可する対象を確認します。最後に保存されたファイルの予算行と役割を照合します。

```bash
claude --model claude-sonnet-5-5 --plugin-dir "$PSTACK_PLUGIN_DIR" --add-dir "$PSTACK_PLUGIN_DIR"
```

WSLで実演と同じ方法で隔離する場合の手順と入力は、章末の「設定の隔離と確認」に載せています。

## 依頼を整える三つの使い方

`/pstack:poteto-help` に「まず今の計算と入荷予定の扱いを知りたい」と尋ねると、先に `/pstack:how` で仕組みを調べるよう提案し、次に入力できる依頼文を返しました。ここでは調査担当の起動や実装は行っていません。 [ヘルプの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-help/SKILL.md)

次の入力は、実演時の依頼を短くしたものです。全文は章末の `prompts.json` に収めています。

| 操作 | 短い入力例 | 今回の応答で確かめたこと |
|---|---|---|
| `/pstack:in-your-own-words` | 「望んでいる結果と問題をあなたの言葉で返してください」 | 帳簿と実棚の違いを現場に伝えたいという目的を言い直し、入荷予定が含まれているかを未確認の点として返した |
| `/pstack:sharpen` | 「単一スナップショットの現状を調べてもらう依頼文を仕上げてください」 | 単一スナップショットという範囲を保ち、実測、手計算との照合、報告する証拠を盛り込んだ依頼文を返した。提案された比較試作は将来の案で、このターンでは実行していない |
| `/pstack:reframe` | 「帳簿と実棚の差と、入荷予定まで入れた差をどう呼び分けるか整理してください」 | コードと外部の一次資料を読み、棚卸差異と見込在庫を別の指標として命名し、依頼文を書き直した |

`/sharpen` が挙げた `jq` はこの実行環境で使えることを確認していません。書き直された依頼文から実行する操作を選ぶ際は、環境で使える手段と、合意した範囲を確認します。 [言い直し](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/in-your-own-words/SKILL.md) · [依頼文の具体化](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/sharpen/SKILL.md) · [問題の捉え直し](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reframe/SKILL.md)

`/reframe` の応答では、棚卸差異は「実際に数えた数と帳簿の差」、見込在庫は「今後の入出庫などを踏まえた見込み」と整理されました。根拠の一つとして、Shopifyの資料は未着の `incoming` を物理的に存在する `on_hand` と区別しています。教材では、入荷予定を帳簿10個に足すと比較値が16個になり、差は−2個から−8個に変わります。現行のCLIはこの合算を行いません。望むのが現在の過不足の表示なら、入荷予定は別の項目として扱うと、依頼を具体的にできます。 [Shopifyの在庫状態](https://shopify.dev/docs/apps/build/inventory-management-apps#inventory-states)

## 実物を調べる

章末にある `replay.sh`、`prompts.json`、`fixture/` を、記載の構成で同じ作業フォルダーに保存します。そこで追試を起動します。Claude Codeにサブスクリプションでサインインした状態で、次のコマンドをBashから実行します。スクリプトは教材を一時フォルダーにコピーし、ローカルGitの初期コミットを作ってから起動します。

```bash
PSTACK_CHECK_STEPS=1 bash replay.sh investigation > investigation.jsonl
PSTACK_CHECK_STEPS=1 bash replay.sh how-agent > how-agent.jsonl
```

スクリプトは記録にある依頼文で起動し、アダプターの参照と教材内の読み取りを指示します。`PSTACK_CHECK_STEPS=1` を付けると、調査では選んだ手順の実ファイル参照を、`how-agent` では読み取り専用の担当の起動を追加で頼みます。起動時に使うツールと空のMCP設定もスクリプトに明記しています。`how-agent` では読み取り専用の委任に使う `Agent` を有効にします。`help`、`restate`、`sharpen`、`reframe`、`principle` を引数にすると、ほかの実演も試せます。著者の追試では、追加指定なしの2回とも数値は一致しましたが、調査側では手順ファイルの参照がなく、`how-agent` 側では委任がありませんでした。追加指定ありで再実行すると、それぞれ `investigation.md` の参照と `Explore` の起動を確認できました。数値と、手順やスキルの動作は、ログ上の別々の観察点として確認します。JSONLでは、`assistant` イベントの `message.content` から `type: tool_use` を探します。調査は `Read` の `input.file_path` が `/playbooks/investigation.md` で終わること、委任は `Agent` の `input.subagent_type` が `Explore` であることを見ます。続く `tool_result` の `tool_use_id` が同じで、`is_error` が `true` になっていないことを照合します。今回の委任では、同じIDの `task_notification` で `status: completed` も確認できました。PENとPADの数値は出力または最終応答の別の記録で確認します。

- **/poteto-mode → Investigation。** ログには `investigation.md` を読み、コードとサンプルを読み取り、Node.jsでCLIを実行した記録があります。イベントにしか現れないSKUを追加した補助入力でも、実棚の件数だけが出力行になることを確かめました。実行前の初期コミットに対し、終了後のHEADは同一で、`git status --porcelain` の出力は空でした。CLIと補助入力の標準出力は章末の実行記録の抜粋に載せています。 [Investigationの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/investigation.md)
- **/how。** 初回は `Agent` ツールを許可した実行構成にしていなかったため、主担当が直接読みました。再実行では、アダプターの対応に従って読み取り専用の `Explore` を起動し、入力・集計・出力の説明を受け取りました。担当が示した数値はコードからの手計算です。ここでの実測は前のInvestigationと著者による別実行から得ています。 [howの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/how/SKILL.md) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

`src/stock.mjs` の4〜6行目では `received` と `shipped` だけを集計します。8〜11行目の `counts.map` が出力行を作るため、帳簿側だけにある品目は行になりません。10行目の `counted - book` が符号を決めます。

## ロジックを書く前に、データの形を決める

最後に `/pstack:poteto-mode` へ、現行の出力契約を保ったまま、Foundational Thinkingを適用して設計候補を比べるよう依頼しました。この実行では原則の定義を読み、実際の出力を確かめた上で、次の判断を返しました。 [固定版の原則](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-foundational-thinking/SKILL.md) · [原則の適用ガイド](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/08-principles.md)

| 選択 | 比べた案と今回の判断 |
|---|---|
| 集計キー | SKUのみと日付・場所を含む複合キーを比較。単一のスナップショットではSKUで集計し、出力は `counts` の順序を保つ |
| 差分の管理 | 差を保存する案と、その都度導く案を比較。事実として保持するのは入出庫と実棚の数で、`book` と `variance` はそこから計算する |
| 入荷予定の表現 | 種別を任意の文字列で扱う案と、受領・出庫・未着を型に表す案を比較。未着を帳簿に加えない規則を明示できる構造を選ぶ |

これは着手前の設計案です。現行の入力との互換性を保つ案では、未知のイベントを今と同じく読み飛ばします。入力時に拒否する案は、同じ入力に対する振る舞いが変わるため、入力契約の変更として扱います。型や画面はこの章では実装していません。

### 次の改修に渡す依頼文

> 単一スナップショットの棚卸差異を今のまま出し、入荷予定を人が見る別の帳票に表示する改修案を出してください。既存のJSON Linesは `sku`、`book`、`counted`、`variance` の4項目と現在の行順を保ちます。PENは帳簿10、実棚8、差−2、入荷予定6と読み分けられること。PADの差は＋1のままにしてください。実棚が未記録の品目と未知のイベントの扱いに変更が必要なら、選択肢と理由を示してください。今回は案と確認方法までを依頼します。

## この実演で確かめた範囲

| 分類 | 主実演の種類数 | 確認 |
|---|---:|---|
| プレイブック | 1 | Investigationの選択、ファイル参照、実行と説明を確認 |
| スキル | 7 | 7種類で目的の応答または操作を確認。/setup-pstackは対話モードでファイル作成を確認。/howの再実行や設定の複数ターンはそれぞれ同じ1種類として数える |
| 原則 | 1 | Foundational Thinkingの定義を参照し、選択肢と採用理由を記録 |

手作業なら調査順や確認事項をその都度組み立てます。pstackを使うと、調査の手順、依頼文の整え方、設計判断の観点を、別の仕事でも呼び出して再利用できます。

## 教材ファイルと追試の記録

:::details 教材の4ファイル
次の4ファイルを `fixture/` の下に記載どおりに置きます。

### `fixture/README.md`

````markdown
# Inventory snapshot
Single snapshot CLI. Input has stock movement events and physical counts, one physical count per SKU. "expected" events have not been received. The CLI currently prints JSON Lines. No external systems or dated reconciliation are represented.

    node cli.mjs data/snapshot.json
````

### `fixture/cli.mjs`

```js
import { readFile } from "node:fs/promises";
import { summarizeStock } from "./src/stock.mjs";

const input = JSON.parse(await readFile(process.argv[2] ?? "data/snapshot.json", "utf8"));
for (const row of summarizeStock(input)) console.log(JSON.stringify(row));
```

### `fixture/src/stock.mjs`

```js
export function summarizeStock({ events, counts }) {
  const quantities = new Map();
  for (const { sku, kind, quantity } of events) {
    if (kind !== "received" && kind !== "shipped") continue;
    const delta = kind === "received" ? quantity : -quantity;
    quantities.set(sku, (quantities.get(sku) ?? 0) + delta);
  }
  return counts.map(({ sku, counted }) => {
    const book = quantities.get(sku) ?? 0;
    return { sku, book, counted, variance: counted - book };
  });
}
```

### `fixture/data/snapshot.json`

```json
{
  "events": [
    { "sku": "PEN", "kind": "received", "quantity": 12 },
    { "sku": "PEN", "kind": "shipped", "quantity": 2 },
    { "sku": "PEN", "kind": "expected", "quantity": 6 },
    { "sku": "PAD", "kind": "received", "quantity": 7 }
  ],
  "counts": [
    { "sku": "PEN", "counted": 8 },
    { "sku": "PAD", "counted": 8 }
  ]
}
```
:::

:::details 追試の入力と起動スクリプト

### `prompts.json`

```json
{
  "Runs": [
    {
      "Run": "help",
      "LauncherSkill": "/pstack:poteto-help",
      "Input": "在庫CLIに慣れていない。棚卸しの差を見せたいが、まず今の計算と入荷予定の扱いを理解したい。pstackでどの手順やスキルを使うとよく、次に何と入力すればよい？今回は使い方を知りたいので、実装には着手しないで。"
    },
    {
      "Run": "restate",
      "LauncherSkill": "/pstack:in-your-own-words",
      "Input": "棚卸しの差が見えるようにしたい。帳簿在庫と実棚在庫の違いを現場で伝えたいが、手元の『差』は入荷予定を含む数字かもしれない。まず、私の望んでいる結果と問題をあなたの言葉で返してください。今回はコードを変更しないでください。"
    },
    {
      "Run": "sharpen",
      "LauncherSkill": "/pstack:sharpen",
      "Input": "依頼文は『棚卸しの差が見えるようにしたい。まずこの在庫CLIの現状を調べて』です。対象はこの単一スナップショット。まだ変更は頼んでいません。調査を頼むプロンプトを仕上げてください。調査や修正自体はまだ依頼していません。"
    },
    {
      "Run": "reframe",
      "LauncherSkill": "/pstack:reframe",
      "Input": "棚卸しの差が見えるようにしたい。現場で『帳簿と実棚の差』と『入荷予定まで入れた差』が混ざっている気がする。教材のREADME・入力とコードを見て、どういう別問題か、何と呼ぶと伝わるかを整理し、今回の依頼を言い換えて。外部の例は一次資料を実際に開いて確認してから引用し、コードは変えないで。今回の合意は単一スナップショットに限る。"
    },
    {
      "Run": "how-agent",
      "LauncherSkill": "/pstack:how",
      "Input": "この在庫CLIで、入力から JSON Lines の variance が出るまでの処理をコードの位置と具体例で説明してください。expected の扱いと counts のないSKUが出るかどうかも知りたい。実装や変更は不要です。 調査担当を委任する場合は読み取り専用にし、本教材の4ファイルだけを対象にしてください。"
    },
    {
      "Run": "investigation",
      "LauncherSkill": "/pstack:poteto-mode",
      "Input": "棚卸しの差が見えるようにしたい。まず在庫CLIの今の計算をコードを変えずに調べてください。このサンプルを動かして、帳簿と実棚の値、差の符号、入荷予定、出力に出ない品目を根拠付きで説明してください。手順の選択は任せます。改修案は着手前の候補までにし、実装・PRは不要です。"
    },
    {
      "Run": "principle",
      "LauncherSkill": "/pstack:poteto-mode",
      "Input": "在庫CLIで将来の変更に着手する前に、foundational-thinking を適用してデータの形を決めてください。単一スナップショットで帳簿数・実棚数・差分を説明でき、今の出力契約は壊さないことが目的です。既存の型の選択肢と、集計のキーや差分を保存するかを比較して、どの判断がこの原則で変わったかと根拠を返してください。ここでは設計の説明までで、コード変更、作業の委任、PRは不要です。"
    }
  ]
}
```

### `replay.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C.UTF-8
case "${1:-}" in
  investigation|help|restate|sharpen|reframe|how-agent|principle) run=$1 ;;
  *) printf 'Usage: bash replay.sh {investigation|help|restate|sharpen|reframe|how-agent|principle}\n' >&2; exit 2 ;;
esac
here=$(cd "$(dirname "$0")" && pwd)
: "${PSTACK_PLUGIN_DIR:?Point PSTACK_PLUGIN_DIR to the fixed harness/pstack/claude-code directory}"
plugin=$(cd "$PSTACK_PLUGIN_DIR" && pwd)
adapter="$plugin/docs/harness/claude-code.md"
test -f "$adapter"
unset ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
fixture=$(mktemp -d)
cp -R "$here/fixture/." "$fixture/"
cd "$fixture"
git init -q
git add README.md cli.mjs src/stock.mjs data/snapshot.json
git -c user.name='pstack book fixture' -c user.email='fixture@example.invalid' commit -qm 'Add inventory CLI fixture'
skill=$(node -e 'const x=JSON.parse(require("node:fs").readFileSync(process.argv[1],"utf8").replace(/^\uFEFF/,"")).Runs.find(x=>x.Run===process.argv[2]);process.stdout.write(x.LauncherSkill)' "$here/prompts.json" "$run")
prompt=$(node -e 'const x=JSON.parse(require("node:fs").readFileSync(process.argv[1],"utf8").replace(/^\uFEFF/,"")).Runs.find(x=>x.Run===process.argv[2]);process.stdout.write(x.Input)' "$here/prompts.json" "$run")
if [[ "${PSTACK_CHECK_STEPS:-0}" == 1 ]]; then
  case "$run" in
    investigation) prompt+=$'\n回答前に適用する公式プレイブックを実ファイルから読み、そこに記載された手順に沿って調べてください。手順の選択は任せます。' ;;
    how-agent) prompt+=$'\nこの回は読み取り専用の調査担当を1名起動し、担当が確認した根拠を使って回答してください。' ;;
  esac
fi
system="This is a new, local, synthetic inventory CLI fixture. The fixed official pstack plugin is at $plugin. Use its unmodified files. At the beginning read $adapter. Restrict filesystem access to the inventory project and the named plugin files. Read no credentials, personal files, or unrelated transcripts. No remote Git actions, external writes, or edits of the inventory fixture. For model choice and unavailable tools, report only what you observed. If a skill cannot run, say what stopped it."
tools="Read,Glob,Grep,Skill,WebSearch,WebFetch,Bash"
allowed="Read,Glob,Grep,Skill,WebSearch,WebFetch,Bash(node *)"
turns=12
case "$run" in
  investigation) turns=14 ;;
  principle) turns=15 ;;
  reframe) turns=22 ;;
  how-agent) tools="Read,Glob,Grep,Skill,Agent"; allowed="$tools"; turns=15 ;;
esac
mcp="$fixture/../$(basename "$fixture").mcp.json"
printf '{"mcpServers":{}}\n' >"$mcp"
claude --print --model claude-sonnet-5-5 --effort medium \
  --max-turns "$turns" --output-format stream-json --verbose \
  --plugin-dir "$plugin" --add-dir "$plugin" --setting-sources project \
  --strict-mcp-config --mcp-config "$mcp" --tools "$tools" \
  --allowedTools "$allowed" --append-system-prompt "$system" \
  -- "$skill $prompt"
```
:::

:::details 設定の隔離と確認（WSL）

実演では、Claude Proでサインイン済みの `CLAUDE_CONFIG_DIR` が `~/.claude` の外にあることを確かめました。次の方法では認証の場所を保ち、子プロセスから見える `~/.claude` を教材用に置き換えます。`unshare` と `mount` が利用でき、既に `~/.claude` ディレクトリが存在するWSL環境を前提にしています。

```bash
test -n "${CLAUDE_CONFIG_DIR:-}" && test -d "$CLAUDE_CONFIG_DIR" && test -d "$HOME/.claude" || exit 1
config_path=$(realpath "$CLAUDE_CONFIG_DIR")
regular_path=$(realpath "$HOME/.claude")
case "$config_path/" in "$regular_path/"*) echo "認証は ~/.claude の外に置いてください"; exit 1;; esac
mkdir -p "$PWD/.pstack-setup-lab/rules"
unshare -Ur -m bash -c '
  set -e
  mount --bind "$1" "$HOME/.claude"
  claude --model claude-sonnet-5-5 --plugin-dir "$2" --add-dir "$2" \
    --setting-sources project --strict-mcp-config --mcp-config '\''{"mcpServers":{}}'\'' \
    --tools Read,Glob,Write,Edit,Agent --permission-mode default
' _ "$PWD/.pstack-setup-lab" "$PSTACK_PLUGIN_DIR"
```

起動後、`$PSTACK_PLUGIN_DIR` の実際のパスにある `docs/harness/claude-code.md` を読むよう伝えます。その後は次の二つを別のターンで送ります。

1. `/pstack:setup-pstack` に「教材用に推論予算を `medium` にします。役割案を見せ、承認まで止めてください」と入力します。
2. 表を確認し、「全役割の全席を `inherit-parent` にして承認します。隔離したルールファイルにだけ書いてください」と入力します。書き込み許可は提示されたファイル1件に限ります。

終了後、`.pstack-setup-lab/rules/pstack-models.md` に `# budget: medium (high)` と `feature, refactoring: inherit-parent` があることを確認します。実演の設定は4行のコメントと9行の役割で、全席が `inherit-parent` でした。

作成と読み込みを分けて確かめる場合は、作ったファイルを別の検証用プロジェクトの `.claude/rules/pstack-models.md` にコピーし、そのプロジェクトから 次のように新規セッションを起動します。この実演では `medium (high)`、`inherit-parent`、3席が返りました。

```bash
claude -p --setting-sources project --tools "" -- \
  '起動時に既に渡されたルールにある予算行、featureとrefactoringの値、arena runnersの席数だけを答えてください。値は推測しないでください。'
```

:::

:::details 実行記録の抜粋

| 操作 | 観察した証拠 |
|---|---|
| 設定への書き込み | 非対話モードで対象パスへの `Write` を拒否。対話モードで提示されたファイルを1件だけ許可し、同じパスへの `Write` が成功 |
| `/poteto-help` | 「`/pstack:how 在庫CLIで現在の在庫数がどう計算されるか、入荷予定(incoming)がその計算にどう扱われるか`」で始まる次の入力を提示 |
| `/in-your-own-words` | 「棚卸しの差を、現場の人に誤解なく伝えられる形で見えるようにしたい」と目的を言い直し、「今は分かりません」と入荷予定を含むかを未確認として残した |
| `/sharpen` | 書き直した依頼に「手計算・`jq` と CLI の照合結果。」を報告項目として追加 |
| `/reframe` | 言い換えた依頼に「2つを同じ『差』と呼ばず、名前と列を分ける」と盛り込んだ。2つは棚卸差異と見込在庫 |
| ルールファイル | 13行。先頭側に `# defaults: 3`、`# budget: medium (high)`、`feature, refactoring: inherit-parent`。Arenaの候補は `inherit-parent` が3席 |
| 元の調査 | `Read` で `playbooks/investigation.md` を参照し、Bashで `node cli.mjs data/snapshot.json` と補助入力を実行 |
| 元の `/how` | `Agent` の `Explore` を起動し、担当の説明を受け取った |
| 原則の検証 | `Read` で `principle-foundational-thinking/SKILL.md` を参照し、SKUを集計キーにし、差分を派生値にする設計判断を返した |
| 追加指定なしの追試 | 両回ともPENとPADの数値に一致。調査側のプレイブック参照と `/how` 側の `Explore` 起動は各0件 |
| 追加指定ありの追試 | 両回ともPENとPADの数値に一致。調査側のプレイブック参照と `/how` 側の `Explore` 起動を各1件確認 |

元の調査で `node cli.mjs data/snapshot.json` を実行したときの標準出力です。

```json
{"sku":"PEN","book":10,"counted":8,"variance":-2}
{"sku":"PAD","book":7,"counted":8,"variance":1}
```

補助確認では、同じ教材フォルダーで `summarizeStock` を直接実行しました。次のコマンドはJSON Linesを出力するラッパーを通しません。

```bash
node -e 'import("./src/stock.mjs").then(({summarizeStock}) => {
  console.log(summarizeStock({
    events: [
      { sku: "A", kind: "received", quantity: 5 },
      { sku: "B", kind: "shipped", quantity: 1 },
      { sku: "C", kind: "adjusted", quantity: 3 }
    ],
    counts: [{ sku: "C", counted: 2 }, { sku: "C", counted: 9 }]
  }));
});'
```

イベントにしかないAとBは行にならず、実棚の入力に2件あったCだけが次のように出ました。現行コードでは重複の検査をしません。

```text
[ { sku: 'C', book: 0, counted: 2, variance: 2 },
  { sku: 'C', book: 0, counted: 9, variance: 9 } ]
```

終了時のHEADは初期コミット `2d9c0f0920e251e18a4743ba3137b8cbf36119ff` と一致し、`git status --porcelain` の出力は空でした。
:::

## 第2部の対応項目

[Investigation](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-9-investigation) · [/poteto-mode](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-31-poteto-mode) · [/setup-pstack](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-32-setup-pstack) · [/poteto-help](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-33-poteto-help) · [/in-your-own-words](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-34-in-your-own-words) · [/sharpen](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-35-sharpen) · [/reframe](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-36-reframe) · [/how](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-38-how) · [foundational-thinking](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-67-foundational-thinking)
