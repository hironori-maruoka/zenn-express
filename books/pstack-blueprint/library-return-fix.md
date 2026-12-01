---
title: "図書返却の二重処理を再現して直す"
---

**機能地図**　「依頼から完了まで」「開発・改善」「設計」

既存の操作が期待と違い、同じ入力で再現できるなら、[機能地図](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)の「開発・改善」にある Bug fix が候補です。「依頼から完了まで」の入口 `/pstack:poteto-mode` に症状と合格条件を渡します。依頼文は修正前に失敗し、修正後に通るテストを求めました。「設計」の冪等性は、受信を記録しながら在庫更新を一度に抑える判断に現れます。

## 同じ貸出を二度返すと在庫が増えすぎる

図書返却のサンプルでは、貸出A（`L-101`）と貸出B（`L-102`）がどちらも未返却で、在庫は10冊です。返却を受け付けた回数は `requests` に、在庫の更新は `events` に残ります。再送を受け付けても、同じ貸出の在庫更新は一度で止まるのが期待する挙動です。

折りたたみを開き、`server.mjs` と `index.html` を同じ作業フォルダーに保存します。掲載した2ファイルは、実行に使った修正前のコミット `31b72f9ba8c4fc7fc896fb28e28ea6a4baf4ffbd` と同じ内容です。

:::details 修正前の教材コード（2ファイル）

```js:server.mjs
import { createServer } from 'node:http';
import { readFile } from 'node:fs/promises';

const page = await readFile(new URL('./index.html', import.meta.url));
const port = Number(process.env.PSTACK_SAMPLE_PORT ?? 4178);

function createScenario() {
  return {
    stock: 10,
    loans: new Map([
      ['L-101', { returned: false }],
      ['L-102', { returned: false }],
    ]),
    requests: [],
    events: [],
  };
}

let scenario = createScenario();

function currentState() {
  return {
    stock: scenario.stock,
    loans: [...scenario.loans].map(([id, state]) => ({ id, ...state })),
    requests: scenario.requests,
    events: scenario.events,
  };
}

function sendJson(response, status, value) {
  response.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Cache-Control': 'no-store',
  });
  response.end(JSON.stringify(value));
}

function recordReturn(loanId) {
  const loan = scenario.loans.get(loanId);
  if (!loan) return null;

  const before = scenario.stock;
  loan.returned = true;
  scenario.stock += 1;
  scenario.events.push({ loanId, before, after: scenario.stock });
  return currentState();
}

const server = createServer((request, response) => {
  const path = new URL(request.url, 'http://localhost').pathname;

  if (request.method === 'GET' && path === '/') {
    response.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
    response.end(page);
    return;
  }

  if (request.method === 'GET' && path === '/state') {
    sendJson(response, 200, currentState());
    return;
  }

  if (request.method === 'POST' && path === '/reset') {
    scenario = createScenario();
    sendJson(response, 200, currentState());
    return;
  }

  const returnMatch = /^\/returns\/(L-\d+)$/.exec(path);
  if (request.method === 'POST' && returnMatch) {
    const loanId = returnMatch[1];
    scenario.requests.push({ loanId });
    const result = recordReturn(loanId);
    if (result) {
      sendJson(response, 200, result);
      return;
    }
  }

  sendJson(response, 404, { error: '対象が見つかりません' });
});

server.listen(port, '127.0.0.1', () => {
  process.stdout.write(`Library returns · http://127.0.0.1:${server.address().port}\n`);
});
```

```html:index.html
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>図書返却</title>
  <style>
    :root { color: #183333; background: #f7f5ed; font: 1rem/1.55 system-ui, sans-serif; }
    main { max-width: 42rem; margin: 3rem auto; padding: 0 1.2rem; }
    h1 { margin: 0; font-size: 2.6rem; }
    h2 { margin-top: 2rem; }
    .reading { margin-block: 1.5rem; padding: 1rem 1.2rem; border: 1px solid #92aca2; background: #fff; }
    output { display: block; font-size: 2rem; font-weight: 700; }
    .actions { display: flex; gap: .6rem; flex-wrap: wrap; }
    button { border: 1px solid #20564d; border-radius: .35rem; color: #fff; background: #20564d; padding: .6rem .8rem; font: inherit; }
    button[data-action="reset"] { color: #20564d; background: transparent; }
    table { width: 100%; border-collapse: collapse; text-align: left; }
    td, th { padding: .45rem; border-bottom: 1px solid #92aca2; }
    #status { min-height: 1.5rem; }
  </style>
</head>
<body>
  <main>
    <h1>図書返却</h1>
    <div class="reading">
      <label for="stock">現在の在庫</label>
      <output id="stock" aria-live="polite">読み込み中</output>
    </div>
    <div class="actions">
      <button type="button" data-action="returns/L-101">L-101を返却</button>
      <button type="button" data-action="returns/L-102">L-102を返却</button>
      <button type="button" data-action="reset">初期状態に戻す</button>
    </div>
    <p id="status" role="status"></p>
    <h2>返却の記録</h2>
    <table>
      <thead><tr><th scope="col">貸出ID</th><th scope="col">処理前</th><th scope="col">処理後</th></tr></thead>
      <tbody id="events"></tbody>
    </table>
  </main>
  <script type="module">
    const stock = document.querySelector('#stock');
    const events = document.querySelector('#events');
    const status = document.querySelector('#status');
    const buttons = [...document.querySelectorAll('button[data-action]')];

    async function update(action) {
      const path = action ? `/${action}` : '/state';
      const response = await fetch(path, { method: action ? 'POST' : 'GET' });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();

      stock.textContent = `${data.stock}冊`;
      events.replaceChildren(...data.events.map(({ loanId, before, after }) => {
        const row = document.createElement('tr');
        for (const value of [loanId, before, after]) row.insertCell().textContent = String(value);
        return row;
      }));
    }

    for (const button of buttons) {
      button.addEventListener('click', async () => {
        for (const control of buttons) control.disabled = true;
        status.textContent = '';
        try {
          await update(button.dataset.action);
        } catch (error) {
          status.textContent = `処理できませんでした（${error.message}）`;
        } finally {
          for (const control of buttons) control.disabled = false;
        }
      });
    }

    update().catch(error => { status.textContent = `在庫を読み込めませんでした（${error.message}）`; });
  </script>
</body>
</html>
```

:::

Windowsで修正前の挙動を手元で見る場合は、教材フォルダーでWindowsのPowerShellから `node server.mjs` を実行します。ブラウザーで `http://127.0.0.1:4178/` を開くと、在庫と返却の記録が表示されます。次の操作は、別のWindows PowerShellから同じサーバーに送ります。各返却の応答を待ってから `GET /state` で状態を読み直します。下の表の修正前列は、このPowerShell手順で実測しました。

```powershell
$root = 'http://127.0.0.1:4178'
Invoke-RestMethod -Method Post "$root/reset" | Out-Null

foreach ($loan in @('初期状態', 'L-101', 'L-101', 'L-102', 'L-101')) {
  if ($loan -ne '初期状態') {
    Invoke-RestMethod -Method Post "$root/returns/$loan" | Out-Null
  }

  $state = Invoke-RestMethod "$root/state"
  [pscustomobject]@{
    Step = $loan
    Stock = $state.stock
    Requests = $state.requests.Count
    Updates = $state.events.Count
    ReturnedLoans = (($state.loans | Where-Object returned).id -join ', ')
  }
}
```

| 操作 | 修正前の在庫（実測） | 修正後の在庫（合格条件） | 受信件数 | 在庫更新件数の合格条件 | 返却済みの貸出 |
| --- | ---: | ---: | ---: | ---: | --- |
| 初期化直後 | 10 | 10 | 0 | 0 | なし |
| Aを返却 | 11 | 11 | 1 | 1 | A |
| Aを再送 | 12 | 11 | 2 | 1 | A |
| Bを返却 | 13 | 12 | 3 | 2 | A・B |
| Aを再送 | 14 | 12 | 4 | 2 | A・B |

修正前に四つの要求すべてで在庫が増え、`events` はAが3件、Bが1件でした。初期化してBを一度だけ返すと、在庫は11冊で、Bだけが返却済みになりました。修正の合格条件には、この通常の返却が引き続き通ることも含めます。この教材では一度に一つずつ要求を送り、前の要求の結果を読んでから次へ進みます。

## 修正前後で同じ合格条件を確かめる

在庫が合っていても、再送の受信記録が消えたり、別の貸出の状態が変わったりすれば、この課題では合格になりません。比較に使う検証コードを、教材フォルダーの一つ上に `verify.mjs` として保存します。本書の前後比較では、サーバーと検証コードの両方をWSLで実行しました。手元で試す場合は、教材フォルダーのWSL Bashで `node server.mjs` を起動し、同じWSLの別のBashで教材フォルダーから `node ../verify.mjs` を実行します。Windowsで試す場合は両方をWindowsで起動します。図書返却のテスト用サーバーだけを対象にしてください。検証のたびに初期化し、返却を送ってから `/state` を読み直します。既定のポートを変更した場合は `node ../verify.mjs 4180` のように番号を指定します。

:::details 合格条件を照合するコード（verify.mjs）

```js:verify.mjs
import assert from 'node:assert/strict';

const port = Number(process.argv[2] ?? 4178);
assert(Number.isInteger(port) && port > 0 && port <= 65535, 'ポート番号を確認してください');
const base = `http://127.0.0.1:${port}`;
const a = 'L-101';
const b = 'L-102';

async function request(path, method = 'GET') {
  const response = await fetch(base + path, { method, signal: AbortSignal.timeout(5000) });
  assert(response.ok, `${method} ${path} → HTTP ${response.status}`);
  return response;
}

async function observe(loans) {
  await request('/reset', 'POST');
  const snapshots = [];
  for (const loan of [null, ...loans]) {
    if (loan) await request(`/returns/${loan}`, 'POST');
    const state = await (await request('/state')).json();
    snapshots.push({
      stock: state.stock,
      requests: state.requests.map(entry => entry.loanId),
      loans: Object.fromEntries(state.loans.map(entry => [entry.id, entry.returned])),
      updates: state.events.map(event => [event.loanId, event.before, event.after]),
    });
  }
  return snapshots;
}

function expected(stock, requests, returned) {
  return {
    stock,
    requests,
    loans: { [a]: returned.includes(a), [b]: returned.includes(b) },
    updates: returned.map((id, index) => [id, 10 + index, 11 + index]),
  };
}

try {
  const actual = await observe([a, a, b, a]);
  const normal = await observe([b]);
  const expectedSequence = [
    expected(10, [], []),
    expected(11, [a], [a]),
    expected(11, [a, a], [a]),
    expected(12, [a, a, b], [a, b]),
    expected(12, [a, a, b, a], [a, b]),
  ];

  for (const [index, snapshot] of actual.entries()) {
    assert.deepEqual(snapshot, expectedSequence[index], `再送ケースの手順${index}（0は初期化直後）`);
  }
  assert.deepEqual(normal, [expected(10, [], []), expected(11, [b], [b])], 'Bだけを返却');
  console.log('合格：再送でも在庫更新は貸出につき一度。通常返却も通過。');
} catch (error) {
  console.error(error.message);
  if (error.operator === 'deepStrictEqual') {
    console.error('実測:', error.actual);
    console.error('期待:', error.expected);
  }
  process.exitCode = 1;
}
```

:::

この検証は、修正担当のテストとは別に、同じ条件で修正前後を比較するために使います。本書では実装を任せる作業フォルダーの外に `verify.mjs` を置き、同じコードを各実行結果に対して使います。修正前の実行はAを再送する手順2で終了コード1になりました。出力は、実測在庫12冊と期待11冊、実測更新2件と期待1件でした。

修正を受け取ったら、修正前から起動しているサーバーを止めます。修正版のフォルダーで `node server.mjs` を起動し直し、同じ `verify.mjs` をもう一度実行します。

## pstackへの依頼

この実演では、WSLのUbuntu 24.04でClaude Code 2.1.332を起動し、公式pstack v0.15.49のClaude Code用プラグインを読み込みました。認証はClaude Pro、主担当はSonnet 5.5、テストの実行はNode.js 24.11.0です。プラグインの配置と起動方法は[付録A](https://zenn.dev/h_m/books/pstack-blueprint/viewer/quick-setup)で確認できます。修正前の教材を置いたフォルダーで、Claude Code CLIの引数に `/pstack:poteto-mode` と次の依頼を一続きで渡しました。

> 同じ貸出の返却を再送しても、その貸出による在庫の増加が一度だけになるようにしてください。初期在庫は10冊です。貸出A（L-101）、A、貸出B（L-102）、Aと順に送ると、在庫は11、11、12、12冊になり、要求は4件、在庫更新は各貸出1件になります。初期化後にBだけを返すと11冊になります。修正前に失敗し、修正後に通るテストと、変更の理由を示す証拠を残してください。作業をローカルの修正と検証までに区切り、コミット・PR・外部への送信は行わないでください。

初回はCLIのシェルからNode.jsを呼べず、前後の結果を採れませんでした。再試行ではNode.jsの実行パスを整え、起動時にアダプターの場所、編集範囲、記録してほしい事項を伝えました。追試する場合は以下のコマンドをWSLのBashで実行します。

:::details 実演と同じCLI起動方法

教材の2ファイルだけを置いた専用フォルダーで、最初の状態をローカルのGitコミットに記録します。上に記載したコミットIDは、本書で使った教材の照合用です。この初期コミットを用意してから、Claude Codeに依頼を渡します。

```bash
git init
git add -- server.mjs index.html
git -c user.name='Library return demo' -c user.email='demo@example.invalid' \
  commit -m 'Add library return baseline'
git status --short
```

`git status --short` に表示がなければ、最初の状態が記録できています。

次に、Claude Codeを実行するのと同じLinuxのログインシェルで認証とNode.jsを確認します。この実演では通常の設定で認証がなく、サブスクリプションでサインイン済みの専用CLI設定を選びました。設定先を切り替えている場合は[付録A](https://zenn.dev/h_m/books/pstack-blueprint/viewer/quick-setup)に沿ってサインイン時と同じ設定を選び、`loggedIn` が `true`、`authMethod` が `claude.ai` であることを確かめます。

```bash
claude auth status --json
bash -lc 'command -v node && node --version'
```

初回はNode.jsを一時フォルダーに用意しましたが、Claude Code内のシェルで `node` を呼べませんでした。再試行では公式Node.js 24.11.0の実行ファイルを、WSLのログインシェルの `PATH` に含まれる `~/.local/bin/node` に置き、上の確認を通してから起動しました。

付録Aで確認したプラグインの絶対パスを `pstack_dir` に入れ、上の依頼文全体を `prompt` に入れます。作業フォルダーで次の形で実行しました。追加指示でアダプターの場所、Linuxの `node` を単独で呼ぶ方法、編集範囲、実行記録の取り方を伝えました。Bug fixを選ぶという指示は追加していません。

```bash
pstack_dir=/path/to/plugins/harness/pstack/claude-code
prompt='上に示した依頼文全体をここに入れる'
extra="Read-only plugin reference root for this task: $pstack_dir. In this Claude Code run the official adapter is $pstack_dir/docs/harness/claude-code.md. Use installed Linux node directly in shell commands, for example node --test without piping it. Write files only in your current worktree. Record the exact playbook, skills or principle files actually read, checklist, and the red and green exit statuses if observed."

claude -p --no-session-persistence --model claude-sonnet-5-5 \
  --setting-sources project --strict-mcp-config \
  --plugin-dir "$pstack_dir" --add-dir "$pstack_dir" \
  --append-system-prompt "$extra" --permission-mode acceptEdits \
  --allowedTools 'Bash(node *)' 'Bash(git status*)' 'Bash(git diff*)' \
    'Bash(git log*)' 'Bash(git show*)' 'Bash(git rev-parse*)' \
    'Bash(ls *)' 'Bash(pwd)' 'Bash(cat *)' \
  --disallowedTools WebFetch WebSearch --output-format stream-json --verbose \
  -- "/pstack:poteto-mode $prompt"
```

:::

## pstackでの作業と結果

実行記録には、アダプター `docs/harness/claude-code.md`、22のプレイブックから選んだ `bug-fix.md`、次に示す原則2件のファイルを順に読み込んだことが残っています。Bug fixの原本には調査と実装の委譲、段階的なコミット、PRの作成も含まれます。この回は委譲の工程を省き、主担当が調査と修正を直接行いました。段階的なコミットとPRは依頼の範囲外とし、ローカルのHTTP検証で終えました。ToDo専用のツールは提示されなかったため、実際の進行順をツールの記録からたどります。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md) · [Bug fix](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/bug-fix.md)

1. **判断に使う資料を読む。** **Make Operations Idempotent** と **Fix Root Causes** の原則を読みました。主担当は、同じ貸出の返却の再送を正当な入力として扱いました。受信記録を保ちながら、在庫を二度変える原因を状態更新の関数で調べました。 [Make Operations Idempotent](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-make-operations-idempotent/SKILL.md) · [Fix Root Causes](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-fix-root-causes/SKILL.md)
2. **修正前にテストを実行する。** `returns.test.mjs` を作り、実際にサーバーを起動してHTTPで返却しました。`node --test` は、再送のケースが失敗、初期化後にBだけを返すケースが合格で、終了コードは1でした。再送ケースの実測は `[11, 12, 13, 14]`、期待値は `[11, 11, 12, 12]` でした。
3. **原因の位置で直す。** `recordReturn` が返却済みの貸出でも毎回在庫を増やしていました。同じ返却要求が通信の再試行などで届くことを扱うため、在庫を変える関数で返却済みを判定し、現在の状態を返す一行を足しました。受信記録はこの関数の呼び出しより前に残るため、再送も受信件数に入り、在庫と更新記録は維持されます。著者側で教材のサーバー全体を確認し、在庫を増やす処理はこの関数の一箇所にありました。
4. **同じテストと別の検証で確かめる。** 修正後の `node --test` は2件とも合格しました。著者側でも同じテストを再実行し、終了コード0を確認しました。さらに修正担当のテストとは別に `verify.mjs` を実行し、終了コード0と「合格：再送でも在庫更新は貸出につき一度。通常返却も通過。」を確認しました。修正後の在庫は10→11→11→12→12冊、受信は4件、更新はAとBの各1件です。HTTPの検証を終えた状態で初期コミットからの差分を引き取りました。

:::details Claude Codeが追加したテスト（returns.test.mjs）

教材フォルダーに `returns.test.mjs` として保存し、修正前のフォルダーと修正後のフォルダーで同じ `node --test returns.test.mjs` を実行します。テストが各回に専用の一時ポートでサーバーを起動します。修正前は1件失敗して終了コード1、修正後は2件合格して終了コード0です。

```js:returns.test.mjs
import { test, before, after } from 'node:test';
import assert from 'node:assert/strict';
import { spawn } from 'node:child_process';

let child;
let base;

before(async () => {
  child = spawn(process.execPath, ['server.mjs'], {
    env: { ...process.env, PSTACK_SAMPLE_PORT: '0' },
    stdio: ['ignore', 'pipe', 'inherit'],
  });
  const line = await new Promise((resolve, reject) => {
    child.once('error', reject);
    child.stdout.once('data', (d) => resolve(String(d)));
  });
  base = /(http:\/\/127\.0\.0\.1:\d+)/.exec(line)[1];
});

after(() => child.kill());

const post = (path) => fetch(base + path, { method: 'POST' }).then((r) => r.json());
const state = () => fetch(base + '/state').then((r) => r.json());

test('resending a return for the same loan raises stock only once', async () => {
  await post('/reset');
  assert.equal((await state()).stock, 10);

  const stocks = [];
  for (const id of ['L-101', 'L-101', 'L-102', 'L-101']) {
    stocks.push((await post(`/returns/${id}`)).stock);
  }
  assert.deepEqual(stocks, [11, 11, 12, 12]);

  const s = await state();
  assert.equal(s.requests.length, 4);
  assert.deepEqual(s.events.map((e) => e.loanId), ['L-101', 'L-102']);
});

test('after reset, returning only L-102 gives 11', async () => {
  await post('/reset');
  assert.equal((await post('/returns/L-102')).stock, 11);
});
```

:::

起動時の登録とテストの順序は、実行ログから次のように確認できます。読み込んだファイルのパスはpstackのフォルダーからの相対パスです。編集後の終了コード0は、著者が同じテストを再実行して確認した値です。

```text
init       slash_commands: pstack:poteto-mode
Read       docs/harness/claude-code.md
Read       skills/poteto-mode/playbooks/bug-fix.md
Read       skills/principle-make-operations-idempotent/SKILL.md
Read       skills/principle-fix-root-causes/SKILL.md
node --test（編集前） pass 1 / fail 1 / exit 1
Edit       server.mjs
node --test（編集後） pass 2 / fail 0
```

```diff js:server.mjs
 function recordReturn(loanId) {
   const loan = scenario.loans.get(loanId);
   if (!loan) return null;
+  if (loan.returned) return currentState();

   const before = scenario.stock;
```

初回は修正前後のテスト結果を採れなかったため、2回目は同じ修正前コミットから作業フォルダーを用意し直しました。掲載した実測は、条件を整えて完走した1回分の逐次HTTP検証です。画面を押したときの振る舞いは次章で確かめます。

## 自分の不具合に当てはめる

修正したい挙動を一連の操作で再現できるなら、症状と合格条件を渡し、Bug fixの経路を確かめます。原因や再現条件の調査を依頼する段階では、[調査の手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/investigation)を使います。依頼文の初期状態、入力順、期待値、維持する通常動作を自分の事例に置き換えます。修正前の失敗を残し、同じテストと別の検証で修正後を確かめます。ローカル・実画面・PRのどこまで任せるかも依頼に書きます。

次は[別担当による実画面検証](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-verification)に進みます。
