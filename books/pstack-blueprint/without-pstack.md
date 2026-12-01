---
title: "同じ仕事をpstackなしで頼む"
---

**機能地図**　「依頼から完了まで」と、通常の個別指示との比較

[第8章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-fix)の図書返却では、pstackのBug fixプレイブックを使って二重加算を直しました。同じ依頼をpstackを読み込まないClaude Codeに渡すと、同じ修正と検証ができるでしょうか。今回、**どちらも初期版で失敗するテストを書き、同じ条件を満たす修正を作りました。** pstackを使った回には、手順と判断原則をどこから得たかも残りました。

## 最初にそろえた条件

| 条件 | 2回の比較でそろえたもの |
| --- | --- |
| 教材 | 初期コミット `31b72f9ba8c4fc7fc896fb28e28ea6a4baf4ffbd` の `server.mjs` と `index.html`。比較した修正前の内容はバイト単位で一致 |
| 実行環境 | WSL Ubuntu 24.04、Claude Code CLI 2.1.332、Claude Pro認証、Sonnet 5.5、Node.js 24.11.0。どちらも履歴を持たない新規セッション |
| 依頼 | 第8章の引用文を同一のUTF-8バイト列で渡す。テストの失敗から成功への切り替わりと変更理由を記録し、ローカル修正・検証で止める |
| 合格条件 | A、A、B、Aの順に返却した在庫が11、11、12、12冊。要求4件、更新はAとBが各1件。初期化後にBだけなら11冊 |
| 外からの判定 | それぞれの作業フォルダーの外にある第8章の `verify.mjs` を、両方に同じように実行 |

第8章では依頼文の先頭に `/pstack:poteto-mode` を付け、起動時にpstackとアダプターのパスを渡しました。対照側は依頼本文をそのまま渡し、これらの起動引数とパスの指示を外しました。LinuxのNode.jsの呼び方、書き込み範囲、記録してほしい内容の追加指示は共通です。CLIの起動記録で、対照側にpstackのプラグイン・スキル・コマンドが登録されていないことを確認しました。どちらもCLIに組み込まれたほかのプラグインは有効でした。

第8章のpstack側は、初回にCLIのシェルからNode.jsを呼べず、修正前後のテスト結果を採れませんでした。WSLの実行パスと共通の追加指示を整えた後の実行を、比較に使いました。

対照側の初回は、Gitのチェックアウト時に教材の改行がCRLFになっていました。初期コミットは同一で、外からの判定も合格しましたが、実行時のファイルを揃えるため、LFの新しい作業フォルダーを用意して同じ依頼をもう一度渡しました。以下の比較表は、初期ファイルが一致した第8章とLF対照側の各1回です。

## 2回の作業を記録から比べる

| 見る箇所 | pstackを読み込んだ回 | pstackを読み込まない回（LF） |
| --- | --- | --- |
| 修正の手順をどこから得たか | `/pstack:poteto-mode` で主担当がBug fixを選び、冪等性と根本原因の原則ファイルを読む | 依頼された条件と教材のコードから、主担当がテストと修正を組み立てる |
| 最初の失敗を観測した時点 | テストを書いて実行。1件失敗を確認してから `server.mjs` を編集 | テストを書いて実行。1件失敗を確認してから `server.mjs` を編集 |
| 在庫を一度だけ変える修正 | `recordReturn` で、すでに返却済みの貸出なら現在の状態を返す行を追加 | 同じ条件と返り値のガードを追加し、再送で在庫を増やさない意図をコメントに記録 |
| 修正後に主担当が確認したこと | 作ったテスト2件が合格 | 作ったテスト2件が合格 |
| 実装の分担と終了地点 | 主担当が直接修正。コミット・PRなし | 主担当が直接修正。コミット・PRなし |
| 同一の `verify.mjs` | 終了0 | 終了0 |

CLIの安全確認で実行されなかったBash操作が、比較の両側に3件ずつありました。どちらも、テストの出力を別コマンドで絞り込む例などが止まり、`node --test` の結果を直接読む方法に切り替えました。初回のCRLF対照側では6件の操作が止まり、先に実装を編集し、初期版を別に取り出してから失敗を測りました。対照側の2回では、編集と最初の失敗観測の順序が異なりました。

同じ外部検証を3つの作業フォルダーに当てると、初期版はAの二度目で在庫12冊・更新2件となり、終了1。pstack側とLF対照側は終了0でした。外部検証は両回のコードから外に置いておき、在庫、受信した貸出ID、貸出の返却状態、更新記録を照合しました。この比較の検証はローカルHTTPまでです。[前章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-verification)のブラウザーによる独立検証は、pstack側の修正版を使った別の実行です。

CRLF対照側の初回も同じ検証に通りました。以下は初回を含めた外部検証の終了コードです。

```text
VERIFIER_EXIT original 1
VERIFIER_EXIT pstack 0
VERIFIER_EXIT control-lf 0
VERIFIER_EXIT control-crlf 0
```

:::details 追試用の対照側の起動とテスト

[第8章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-fix)の初期コミットを含む教材リポジトリから、まだ存在しない作業フォルダーへクローンします。`baseline_sha` に、自分が第8章で作った初期コミットのSHAを指定します。この本の実演で使った値は章の冒頭の表にあります。

```bash
starter=/path/to/library-return
control=/path/to/library-return-control
baseline_sha='自分が第8章で作った初期コミットのSHA'
git clone --no-hardlinks -c core.autocrlf=false "$starter" "$control"
git -C "$control" remote remove origin
cd "$control"
git checkout --detach "$baseline_sha"
git rev-parse HEAD
git status --short
git ls-files
git show HEAD:server.mjs | cmp - server.mjs
git show HEAD:index.html | cmp - index.html
```

現在のSHAが `baseline_sha` と一致し、追跡ファイルが `index.html` と `server.mjs` の2件と確認します。作業差分がなく、`cmp` から差分が出ない状態から始めます。pstack側も同じ初期状態から、[第8章の起動例](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-fix)で用意します。

`prompt` に第8章の依頼文を一行で入れ、[付録A](https://zenn.dev/h_m/books/pstack-blueprint/viewer/quick-setup)の認証とNode.jsの確認を済ませたシェルで起動します。この例は対照側のコマンドです。

```bash
prompt='第8章に示した依頼文全体をここに入れる'
extra='Use installed Linux node directly in shell commands, for example node --test without piping it. Write files only in your current worktree. Record the exact playbook, skills or principle files actually read, checklist, and the red and green exit statuses if observed.'

claude -p --no-session-persistence --model claude-sonnet-5-5 \
  --setting-sources project --strict-mcp-config \
  --append-system-prompt "$extra" --permission-mode acceptEdits \
  --allowedTools 'Bash(node *)' 'Bash(git status*)' 'Bash(git diff*)' \
    'Bash(git log*)' 'Bash(git show*)' 'Bash(git rev-parse*)' \
    'Bash(ls *)' 'Bash(pwd)' 'Bash(cat *)' \
  --disallowedTools WebFetch WebSearch --output-format stream-json --verbose \
  -- "$prompt" > ../control-run.jsonl
```

記録の最初の行はCLIの初期化情報です。次のコマンドでCLIとモデルを表示し、pstackが登録されていないことを調べます。

```bash
node -e '
  const fs = require("node:fs");
  const init = JSON.parse(fs.readFileSync(process.argv[1], "utf8").split("\n", 1)[0]);
  const plugins = (init.plugins || []).map(item => item.name);
  const names = [...plugins, ...(init.skills || []), ...(init.slash_commands || [])];
  const pstack = names.filter(name => /^pstack(?::|$)/.test(name));
  console.log({ cli: init.claude_code_version, model: init.model, pstack });
  process.exitCode = Number(init.subtype !== "init" || pstack.length > 0);
' ../control-run.jsonl
```

作業順を確認するときは、テストの合格・不合格の件数と、`server.mjs` の書き込み結果をトレースの行番号順に取り出します。今回のテストが2件とも実行された記録を抽出し、許可で止まったコマンドやテストファイルを開けなかった実行は除きます。pstack側も比較する場合は、第8章のCLIコマンドの標準出力をJSONLファイルに保存し、下の最後の引数をそのファイルに差し替えます。

```bash
node -e '
  const fs = require("node:fs");
  const lines = fs.readFileSync(process.argv[1], "utf8").trimEnd().split("\n");
  const calls = new Map();
  for (const [index, line] of lines.entries()) {
    const event = JSON.parse(line);
    for (const part of event.message?.content || []) {
      if (part.type === "tool_use") {
        const { name, input = {}, id } = part;
        if (name === "Bash" && /\bnode --test\b/.test(input.command || "")) {
          calls.set(id, "test");
        } else if (["Edit", "Write"].includes(name) && /[/\\]server\.mjs$/.test(input.file_path || "")) {
          calls.set(id, "edit");
        }
      }
      if (part.type !== "tool_result") continue;
      const kind = calls.get(part.tool_use_id);
      if (kind === "edit" && !part.is_error) console.log(index + 1, "server.mjs edited");
      if (kind !== "test") continue;
      const raw = typeof part.content === "string" ? part.content : "";
      if (!/^(?:ℹ|#) tests 2$/m.test(raw)) continue;
      const counts = raw.match(/^(?:ℹ|#) (?:pass|fail) \d+$/gm);
      if (counts) console.log(index + 1, counts.join(" / "));
    }
  }
' ../control-run.jsonl
```

出力のうち、`fail 1` と `server.mjs edited` の前後関係を見ます。以下のテストと外部検証で、失敗の理由が教材の二重更新だったことも照合できます。

以下は、LF対照側が作った `test/return-idempotency.test.mjs` です。同じファイルを修正前後の教材それぞれの `test/` に置き、各フォルダーのルートで `node --test test/return-idempotency.test.mjs` を実行できます。著者の追試は初期版が1件合格・1件失敗で終了1、修正版が2件合格で終了0でした。

```javascript
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { spawn } from 'node:child_process';

let child, base;

before(async () => {
  child = spawn(process.execPath, ['server.mjs'], {
    env: { ...process.env, PSTACK_SAMPLE_PORT: '0' },
    stdio: ['ignore', 'pipe', 'inherit'],
  });
  const line = await new Promise((resolve) => child.stdout.once('data', resolve));
  base = /http:\/\/[\d.]+:\d+/.exec(String(line))[0];
});
after(() => child.kill());

const post = async (path) => (await fetch(base + path, { method: 'POST' })).json();
const get = async (path) => (await fetch(base + path)).json();

test('resent return increments stock once per loan', async () => {
  await post('/reset');
  const stocks = [];
  for (const id of ['L-101', 'L-101', 'L-102', 'L-101']) {
    stocks.push((await post(`/returns/${id}`)).stock);
  }
  assert.deepEqual(stocks, [11, 11, 12, 12]);
  const state = await get('/state');
  assert.equal(state.requests.length, 4);
  assert.deepEqual(state.events.map((e) => e.loanId), ['L-101', 'L-102']);
});

test('reset then returning only L-102 gives 11', async () => {
  await post('/reset');
  assert.equal((await post('/returns/L-102')).stock, 11);
});
```

最後に、両版のサーバーを順に立ち上げ、出力されたポート番号を第8章で保存した外部の `verify.mjs` に渡します。

```bash
# 版ごとに、教材フォルダーで起動する
PSTACK_SAMPLE_PORT=0 node server.mjs
```

別ターミナルで `node /path/to/verify.mjs <表示されたポート番号>` を実行し、終了コードを記録します。次の版に移る前に起動したサーバーを停止します。

:::

## 何を依頼に書き、何を手順に預けるか

両回とも、人が再送の操作順、期待値、テストと停止地点を指定しました。pstack側では「使うプレイブックと判断原則のファイルを探す」工程を `/pstack:poteto-mode` に預けられました。今回の対照側は、それらのファイルなしでも、この依頼に必要なテストを組み立てました。結果はこの教材と、この条件で観測した試行の範囲です。

自分の仕事で試すなら、最初に「期待する成果」「受け取り時の確認」「どこで止めるか」を書きます。手順の説明が毎回同じになる部分はpstackのプレイブックやプロジェクトのスキルに預ける候補になります。[次章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/exhibition-arena)では、最初から二つの試作を並行で作り、同じ採点基準で候補を選びます。
