---
title: "別担当が、修正を実画面で確かめる"
---

**機能地図**　「実測・実動作・形式検証」「検証」「分担・検証・長時間作業」

[前章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-fix)では、同じ貸出を返し直しても在庫の更新が一度で済むことをHTTPのテストで確かめました。本章では、利用者の操作から同じことが言えるかを調べます。「返却」を本物のブラウザーで押し、画面に表示された在庫と返却記録をサーバー側の記録と照合します。pstackでその手順をプロジェクトの検証スキルにし、実装時の会話を持たないClaude Codeセッションに同じ操作を任せます。

## 先に合格条件を決める

貸出Aは `L-101`、貸出Bは `L-102` です。ケースごとに画面の「初期状態に戻す」を押し、在庫が10冊、要求と在庫更新の記録が0件であることを確認します。

| 操作 | 画面の合格条件 | サーバー側の合格条件 |
| --- | --- | --- |
| Aを二度返す。各応答を待ってから次を押す | 在庫は10→11→11冊。返却の記録はAの10→11冊の1行 | Aを2回受け付け、どちらもHTTP 200。更新はAの1件 |
| 初期化し直し、Bを一度返す | 在庫は10→11冊。返却の記録はBの10→11冊の1行 | 要求と更新がBの各1件。Aは未返却 |

在庫11冊だけを見ると、二度目のボタンが送信されなかった場合も合格に見えます。ボタンが送った `POST /returns/L-101` の応答と、読み取り専用の `GET /state` に残る要求の件数まで見ることで、**2回受け付けて1回だけ更新した**と判断できます。

表の条件は、補助スクリプトの18項目と、著者による通信・状態記録の照合を合わせて確認しました。HTTP 200は `result.json` の `net` と `run.log` のボタン操作行から、Bのサーバー側の更新1件は `result.json` の `states` から、それぞれ別に確認します。追試でも、この2点を終了コードに加えて確認してください。

## 検証スキルを作って採用する

[第6章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/verification)の **Create Verification Skill** は、プロジェクト固有の検証手順を作るpstackのスキルです。検証対象の起動、疎通の診断、実操作、証拠の保存、後片付けを明記し、繰り返し実行する操作を補助スクリプトにします。 [公式スキルの定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-verification-skill/SKILL.md)

[付録A](https://zenn.dev/h_m/books/pstack-blueprint/viewer/quick-setup)のClaude Code CLIにpstack v0.15.49を読み込み、`/pstack:create-verification-skill` に依頼しました。引用は、実演の依頼の要点を読者向けに整理した文面です。

> 図書返却アプリの画面を実際に操作する検証スキルを作ってください。貸出Aを二度返すケースと、初期化して貸出Bを一度返すケースを通してください。画面の在庫と記録を読み取り専用の `/state` と照合します。修正前・修正後の両方で、画面画像、判定、実行ログを保管してください。補助スクリプトを用意し、起動したプロセスを終了した後も証拠を確認できるようにしてください。教材の実装とテストは編集しないでください。

初回はClaude Code内から `.claude/` への書き込みを許可されず、その実行ではファイルができませんでした。新しいセッションで `verification-staging/verify-library-return/` に出力するよう指定し直しました。作成側のCLIの試走ログでは、修正前で18項目中4件が不合格、修正後は18件が合格でした。

生成物は `SKILL.md`、`helpers/ui-verify.cjs`、`features/README.md`、`features/return-loan.md`、`features/repeat-return.md`、`features/reset.md` の6ファイルです。著者が手順と補助スクリプトの操作対象を確認した上で、これらをプロジェクトの `.claude/skills/verify-library-return/` にコピーし、前後のハッシュを照合しました。Claude Codeの配置先はpstackのClaude Codeアダプターに従っています。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

| 検証手順 | 今回スキルに記録したこと |
| --- | --- |
| Launch・Doctor（起動・診断） | 対象の教材を空いているローカルポートで起動。`GET /` のHTTP 200と画面タイトル、`GET /state` の形式と初期状態を確認 |
| Drive（実操作） | ヘッドレスChromeで返却ボタンを押し、送信・応答・ボタンの再有効化を待つ。画面の在庫・記録を読み取り、`GET /state` を採取 |
| Evidence（証拠） | 各ケースの初期化後と各返却後の画像5枚、判定と観測値の `result.json`、起動・操作・停止を記録した `run.log` を出力 |
| Cleanup（片付け） | 補助スクリプトが `browser.close()` を呼び、サーバー停止を `run.log` に記録。終了後、別コマンドで証拠7ファイルの存在とサイズを点検 |

## 別セッションに操作を渡す

Claude Code CLI 2.1.332を、Claude Proで認証した同じWSL環境から、新規セッションとして修正版の作業フォルダーで起動しました。実装時の会話を引き継がず、登録済みのプロジェクトスキルを使う検証担当が、両版の画面を操作して結果を採り直しました。スキルの `SKILL.md` には合格条件と、修正前は4件不合格・修正後は18件合格になるという期待値があります。ここで分けたのは実装と実行の担当です。担当モデルは前章と同じSonnet 5.5です。作業後、アプリの2ファイルと前章のテストに変更がないことを照合しました。

実演では、両版をWindowsのドライブ上（WSLからは `/mnt/c/...`）に置き、WSLのBashからWindowsの `node.exe` を実行しました。作業フォルダーからの相対パスまたはWindows形式のパスを引数に使えます。この構成で、Node.js 24.11.0、Chrome 158.0.8127.37、Playwright Core 1.65.1を使いました。他の構成で試す場合は、使うNode.jsと `--chrome` に渡す実行ファイルを決め、起動から点検します。

同じ構成で別セッションに渡すには、次の順に準備します。実演時の修正前フォルダーは初期版の複製です。次に示すworktreeとPlaywright Coreの準備方法は、著者が掲載コードを追試するときに実行しました。例のパスは手元の環境に合わせてください。

1. [前章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/library-return-fix)のガードを入れた `server.mjs` と追加した `returns.test.mjs` がある修正版フォルダーをWSLで開きます。前章で自分が作った初期コミットのSHAを指定して `git worktree add --detach /mnt/c/pstack-lab/library-return-baseline <初期コミットのSHA>` を実行し、修正前のファイルを別のフォルダーに用意します。
2. 修正版に上の手順で検証スキルを採用します。Windows側にNode.jsとChromeを用意し、PowerShellの `npm.cmd install --prefix C:/pstack-lab/browser-tooling playwright-core@1.65.1` でPlaywright Coreを専用フォルダーに入れます。
3. 修正版フォルダーで新しいClaude Codeを起動し、検証スキルに両版の場所と実行環境を渡します。担当に渡す依頼の例を以下に示します。

> /verify-library-return 修正前は `C:/pstack-lab/library-return-baseline`、修正後は現在のフォルダーです。Windowsの `node.exe` を使い、`--evidence-root C:/pstack-lab/browser-evidence`、`--playwright C:/pstack-lab/browser-tooling/node_modules/playwright-core`、`--chrome "C:/Program Files/Google/Chrome/Application/chrome.exe"` を付けて、両方を画面で操作してください。自動判定と、HTTP 200とBの更新件数の照合結果、証拠の保存先を報告してください。

実演の別セッションは、証拠の保存先を渡し、Playwright CoreとChromeには採用済みのヘルパーの既定値を使いました。この既定値は実演環境のパスです。自分の環境でスキルを生成した場合は、`SKILL.md` と補助スクリプトを開いてパスと引数名を確かめ、上の依頼例と同じように実際のパスを渡します。著者の追試では、`/verify-library-return` から始まる依頼を新規CLIセッションに渡すときの入力を保存しました。3つのパスを明示したこの実行でも、修正前は4件が不合格、修正後は18件が合格しました。

下の折りたたみでは、同じ補助スクリプトを手元のシェルで直接実行し、保存された記録を照合します。

:::details 追試用のコマンドと補助スクリプトの掲載版

この補助スクリプトは前章の教材に合わせてあります。サーバーは `PSTACK_SAMPLE_PORT=0` で空きポートを取り、起動時に `http://127.0.0.1:<ポート>` を出力します。`GET /state` は `stock`、`loans`、`requests`、`events` を返します。画面の観測に `#stock`、`#events`、`#status` と `button[data-action]` を使い、画面の「初期状態に戻す」が `POST /reset` を送ります。自分のアプリに転用する場合は、起動方法とこれらの接点を差し替えます。

修正版の作業フォルダーをWSLのBashで開き、次のコマンドを実行します。`before` には、先に用意した修正前フォルダーを指定します。採用した補助スクリプトを使うか、掲載版を `ui-verify.cjs` として保存し、`helper` をその場所に変更します。下の例では `run` ごとに終了コードを表示します。

```bash
helper=.claude/skills/verify-library-return/helpers/ui-verify.cjs
before=C:/pstack-lab/library-return-baseline
evidence=C:/pstack-lab/browser-evidence
playwright=C:/pstack-lab/browser-tooling/node_modules/playwright-core
chrome='C:/Program Files/Google/Chrome/Application/chrome.exe'

node.exe "$helper" doctor --target .
node.exe "$helper" run --target "$before" --label baseline \
  --evidence-root "$evidence" --playwright "$playwright" --chrome "$chrome"
printf 'baseline exit=%s\n' "$?"
node.exe "$helper" run --target . --label fixed \
  --evidence-root "$evidence" --playwright "$playwright" --chrome "$chrome"
printf 'fixed exit=%s\n' "$?"
```

`run` が `evidence:` と表示したフォルダーを一つずつ `check-evidence` に渡します。製品の不合格は終了1、起動やブラウザーの異常は終了2です。18の自動判定がすべて通れば終了0です。`check-evidence` は、証拠ファイルが存在して中身が空でないことを確かめます。

```bash
run_dir='C:/pstack-lab/browser-evidence/出力されたフォルダー名'
node.exe "$helper" check-evidence --dir "$run_dir"
```

同じ `run_dir` で次を実行すると、自動判定とは別にAのHTTP応答とBのサーバー側の更新を照合できます。両版で `AのHTTP: [200,200]` と `Bの更新: [{"loanId":"L-102","before":10,"after":11}]` が表示され、条件が合えば終了0になります。

```bash
node.exe -e '
  const fs = require("node:fs");
  const { net, states } = JSON.parse(fs.readFileSync(process.argv[1], "utf8"));
  const statuses = net
    .filter(entry => entry.kind === "response" && entry.url === "/returns/L-101")
    .map(entry => entry.status);
  const events = states.find(entry => entry.tag === "B-only:after-B")?.state.events;
  console.log("AのHTTP:", JSON.stringify(statuses));
  console.log("Bの更新:", JSON.stringify(events));
  process.exitCode = Number(
    statuses.length !== 2 || statuses.some(code => code !== 200) ||
    events?.length !== 1 || events[0].loanId !== "L-102" ||
    events[0].before !== 10 || events[0].after !== 11
  );
' "$run_dir/result.json"
```

追試のために上の例で作った修正前のworktreeは、証拠を保存した後で `git worktree remove /mnt/c/pstack-lab/library-return-baseline` で片付けられます。

掲載版では、実演環境のPlaywright Coreの既定パスをパッケージ名に置き換え、冒頭のコメントを採用後のパスに合わせています。上のコマンドのように `--playwright` を指定すると、渡したパスが使われます。

```javascript
#!/usr/bin/env node
// verify-library-return helper. Drives the real library-return screen in headless Chrome.
// Usage (from the checkout root, with Windows node.exe on WSL, or plain node elsewhere):
//   node.exe .claude/skills/verify-library-return/helpers/ui-verify.cjs doctor --target <dir>
//   node.exe .claude/skills/verify-library-return/helpers/ui-verify.cjs run --target <dir> --label <name> --evidence-root <dir>
//   node.exe .claude/skills/verify-library-return/helpers/ui-verify.cjs check-evidence --dir <run evidence dir>
// Options (env fallbacks in parentheses):
//   --target <dir>        folder holding server.mjs + index.html to verify (default ".")
//   --label <name>        run label, e.g. fixed / baseline (default "run")
//   --evidence-root <dir> where evidence folders are created (PSTACK_EVIDENCE_ROOT)
//   --playwright <dir>    playwright-core package dir (PSTACK_PLAYWRIGHT_CORE)
//   --chrome <exe>        Chrome executable (PSTACK_CHROME)
// Exit code: 0 all checks passed, 1 a product check failed (bug found), 2 harness/usage error.
'use strict';
const { spawn } = require('node:child_process');
const fs = require('node:fs');
const path = require('node:path');
const http = require('node:http');

const DEFAULT_PW = 'playwright-core';
const DEFAULT_CHROME = 'C:/Program Files/Google/Chrome/Application/chrome.exe';

function parseArgs(argv) {
  const [cmd, ...rest] = argv;
  const opts = {};
  for (let i = 0; i < rest.length; i += 2) opts[rest[i].replace(/^--/, '')] = rest[i + 1];
  return { cmd, opts };
}

function getJson(url) {
  return new Promise((resolve, reject) => {
    http.get(url, (res) => {
      let body = '';
      res.on('data', (c) => (body += c));
      res.on('end', () => resolve({ status: res.statusCode, body }));
    }).on('error', reject);
  });
}

// Start a fresh server process on an OS-assigned loopback port. Ready = banner line printed.
async function startServer(target) {
  const target_ = path.resolve(target);
  if (!fs.existsSync(path.join(target_, 'server.mjs')) || !fs.existsSync(path.join(target_, 'index.html'))) {
    throw new Error(`target ${target_} lacks server.mjs/index.html`);
  }
  const child = spawn(process.execPath, ['server.mjs'], {
    cwd: target_,
    env: { ...process.env, PSTACK_SAMPLE_PORT: '0' },
    stdio: ['ignore', 'pipe', 'pipe'],
  });
  let stderr = '';
  child.stderr.on('data', (d) => (stderr += d));
  const banner = await new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error('server did not print banner in 10s: ' + stderr)), 10000);
    child.once('error', reject);
    child.once('exit', (code) => reject(new Error(`server exited early (${code}): ${stderr}`)));
    child.stdout.once('data', (d) => { clearTimeout(timer); resolve(String(d)); });
  });
  const base = /(http:\/\/127\.0\.0\.1:\d+)/.exec(banner)[1];
  return { child, base, banner: banner.trim(), target: target_ };
}

function stopServer(srv) {
  if (srv && srv.child && srv.child.exitCode === null) srv.child.kill();
}

// Doctor: read-only. Page identity, /state shape, fresh state.
async function doctor(base) {
  const checks = [];
  const add = (name, ok, detail) => checks.push({ name, ok, detail });
  const page = await getJson(base + '/');
  add('GET / is 200 and has title 図書返却', page.status === 200 && page.body.includes('<title>図書返却</title>'), `status ${page.status}`);
  const st = await getJson(base + '/state');
  let s = null;
  try { s = JSON.parse(st.body); } catch { /* reported below */ }
  add('GET /state is JSON with stock/loans/requests/events', !!s && ['stock', 'loans', 'requests', 'events'].every((k) => k in s), st.body.slice(0, 120));
  add('fresh process: stock 10, no requests, no events', !!s && s.stock === 10 && s.requests.length === 0 && s.events.length === 0, JSON.stringify(s && { stock: s.stock, requests: s.requests.length, events: s.events.length }));
  return checks;
}

async function run(opts) {
  const label = opts.label || 'run';
  const root = opts['evidence-root'] || process.env.PSTACK_EVIDENCE_ROOT;
  if (!root) throw new Error('--evidence-root (or PSTACK_EVIDENCE_ROOT) is required');
  const stamp = new Date().toISOString().replace(/[:.]/g, '-');
  const dir = path.join(root, `${label}-${stamp}`);
  fs.mkdirSync(dir, { recursive: true });
  const pwDir = opts.playwright || process.env.PSTACK_PLAYWRIGHT_CORE || DEFAULT_PW;
  const chromeExe = opts.chrome || process.env.PSTACK_CHROME || DEFAULT_CHROME;
  const { chromium } = require(pwDir);

  const log = [];
  const note = (m) => { const l = `${new Date().toISOString()} ${m}`; log.push(l); console.log(l); };
  const results = [];
  const check = (scenario, name, actual, expected) => {
    const ok = JSON.stringify(actual) === JSON.stringify(expected);
    results.push({ scenario, name, ok, actual, expected });
    note(`${ok ? 'PASS' : 'FAIL'} [${scenario}] ${name}: actual=${JSON.stringify(actual)} expected=${JSON.stringify(expected)}`);
  };

  let srv; let browser; let harnessError = null;
  const net = []; // requests/responses seen by the browser
  const states = []; // read-only GET /state snapshots
  try {
    srv = await startServer(opts.target || '.');
    note(`server up pid=${srv.child.pid} ${srv.banner} target=${srv.target}`);
    const doc = await doctor(srv.base);
    for (const c of doc) note(`doctor ${c.ok ? 'ok' : 'NOT OK'}: ${c.name} (${c.detail})`);
    if (!doc.every((c) => c.ok)) throw new Error('doctor failed; refusing to drive this instance');

    browser = await chromium.launch({ executablePath: chromeExe, headless: true });
    const context = await browser.newContext({ viewport: { width: 900, height: 800 } });
    const page = await context.newPage();
    page.on('request', (r) => { if (r.url().startsWith(srv.base)) net.push({ t: Date.now(), kind: 'request', method: r.method(), url: r.url().replace(srv.base, '') }); });
    page.on('response', (r) => { if (r.url().startsWith(srv.base)) net.push({ t: Date.now(), kind: 'response', status: r.status(), url: r.url().replace(srv.base, '') }); });

    const snap = async (tag) => { // read-only GET /state from outside the page
      const r = await getJson(srv.base + '/state');
      const s = JSON.parse(r.body);
      states.push({ tag, state: s });
      return s;
    };
    const shot = async (name) => { await page.screenshot({ path: path.join(dir, name + '.png'), fullPage: true }); };
    const idle = () => page.waitForFunction(() => [...document.querySelectorAll('button[data-action]')].every((b) => !b.disabled));
    const screen = async () => ({
      stock: (await page.locator('#stock').innerText()).trim(),
      rows: await page.locator('#events tr').evaluateAll((trs) => trs.map((tr) => [...tr.cells].map((c) => c.textContent))),
      status: (await page.locator('#status').innerText()).trim(),
    });
    // Click a button and wait for its HTTP response, then for the screen to settle.
    const press = async (name, urlEnd) => {
      const respP = page.waitForResponse((r) => r.url().endsWith(urlEnd) && r.request().method() === 'POST', { timeout: 10000 });
      await page.getByRole('button', { name }).click();
      const resp = await respP;
      await idle();
      note(`pressed "${name}" -> POST ${urlEnd} ${resp.status()}`);
      return resp.status();
    };
    const reset = async (scenario) => { // every scenario starts with the real reset button
      await press('初期状態に戻す', '/reset');
      const s = await snap(`${scenario}:after-reset`);
      check(scenario, 'reset: server stock 10, no requests, no events', [s.stock, s.requests.length, s.events.length], [10, 0, 0]);
      check(scenario, 'reset: screen shows 10冊 and empty record', [(await screen()).stock, (await screen()).rows.length], ['10冊', 0]);
    };

    await page.goto(srv.base + '/');
    await page.waitForFunction(() => document.querySelector('#stock').textContent.includes('冊'));

    // Scenario 1: loan A (L-101) pressed twice
    const S1 = 'A-twice';
    await reset(S1);
    await shot('1-A-twice-0-after-reset');
    await press('L-101を返却', '/returns/L-101');
    let s = await snap(`${S1}:after-1st`); let ui = await screen();
    check(S1, '1st press: screen stock', ui.stock, '11冊');
    check(S1, '1st press: server stock', s.stock, 11);
    await shot('1-A-twice-1-first-press');
    await press('L-101を返却', '/returns/L-101');
    s = await snap(`${S1}:after-2nd`); ui = await screen();
    await shot('1-A-twice-2-second-press');
    check(S1, '2nd press: server saw 2 return requests', s.requests.map((r) => r.loanId), ['L-101', 'L-101']);
    check(S1, '2nd press: screen stock stays 11冊 (no double count)', ui.stock, '11冊');
    check(S1, '2nd press: server stock stays 11', s.stock, 11);
    check(S1, '2nd press: record has one L-101 row 10->11', ui.rows, [['L-101', '10', '11']]);
    check(S1, '2nd press: server events has one entry', s.events, [{ loanId: 'L-101', before: 10, after: 11 }]);
    check(S1, '2nd press: screen record matches server events', ui.rows, s.events.map((e) => [e.loanId, String(e.before), String(e.after)]));

    // Scenario 2: reset, then only B (L-102)
    const S2 = 'B-only';
    await reset(S2);
    await shot('2-B-only-0-after-reset');
    await press('L-102を返却', '/returns/L-102');
    s = await snap(`${S2}:after-B`); ui = await screen();
    await shot('2-B-only-1-after-press');
    check(S2, 'B press: screen stock', ui.stock, '11冊');
    check(S2, 'B press: server stock', s.stock, 11);
    check(S2, 'B press: record has one L-102 row 10->11', ui.rows, [['L-102', '10', '11']]);
    check(S2, 'B press: server saw only the L-102 request', s.requests.map((r) => r.loanId), ['L-102']);
    check(S2, 'B press: no state left over from scenario 1', s.loans.map((l) => [l.id, l.returned]), [['L-101', false], ['L-102', true]]);
    check(S2, 'no error status shown', ui.status, '');
  } catch (e) {
    harnessError = e;
    note(`HARNESS ERROR: ${e && e.stack || e}`);
  } finally {
    // Cleanup: only what this run started. Evidence stays.
    try { if (browser) await browser.close(); } catch (e) { note('browser close: ' + e.message); }
    stopServer(srv);
    if (srv) {
      await new Promise((r) => (srv.child.exitCode !== null ? r() : srv.child.once('exit', r)));
      note(`server pid=${srv.child.pid} stopped`);
    }
  }

  const failed = results.filter((r) => !r.ok);
  const summary = { label, target: srv && srv.target, base: srv && srv.base, evidenceDir: dir, harnessError: harnessError && String(harnessError.message), total: results.length, failed: failed.length, results, states, net };
  fs.writeFileSync(path.join(dir, 'result.json'), JSON.stringify(summary, null, 2));
  fs.writeFileSync(path.join(dir, 'run.log'), log.join('\n') + '\n');
  note(`evidence: ${dir}`);
  note(harnessError ? 'VERDICT: HARNESS ERROR' : failed.length ? `VERDICT: FAIL (${failed.length}/${results.length} checks failed)` : `VERDICT: PASS (${results.length} checks)`);
  return harnessError ? 2 : failed.length ? 1 : 0;
}

// After cleanup: confirm evidence is still on disk.
function checkEvidence(dir) {
  const need = ['result.json', 'run.log', '1-A-twice-0-after-reset.png', '1-A-twice-1-first-press.png', '1-A-twice-2-second-press.png', '2-B-only-0-after-reset.png', '2-B-only-1-after-press.png'];
  let bad = 0;
  for (const f of need) {
    const p = path.join(dir, f);
    const ok = fs.existsSync(p) && fs.statSync(p).size > 0;
    if (!ok) bad++;
    console.log(`${ok ? 'present' : 'MISSING'} ${f}${ok ? ' (' + fs.statSync(p).size + ' bytes)' : ''}`);
  }
  return bad ? 1 : 0;
}

(async () => {
  const { cmd, opts } = parseArgs(process.argv.slice(2));
  try {
    if (cmd === 'doctor') {
      const srv = await startServer(opts.target || '.');
      try {
        const checks = await doctor(srv.base);
        for (const c of checks) console.log(`${c.ok ? 'ok' : 'NOT OK'}: ${c.name} (${c.detail})`);
        process.exitCode = checks.every((c) => c.ok) ? 0 : 1;
      } finally { stopServer(srv); }
    } else if (cmd === 'run') {
      process.exitCode = await run(opts);
    } else if (cmd === 'check-evidence') {
      process.exitCode = checkEvidence(opts.dir);
    } else {
      console.error('usage: ui-verify.cjs doctor|run|check-evidence [--target dir --label name --evidence-root dir --dir dir]');
      process.exitCode = 2;
    }
  } catch (e) {
    console.error(String(e && e.stack || e));
    process.exitCode = 2;
  }
})();
```

:::

## 画面の表示と実測を照合する

| 別セッションでの操作 | 修正前 | 修正後 |
| --- | --- | --- |
| Aの二度目の返却まで | 在庫10→11→12冊。Aの要求2件ともHTTP 200、更新2件、画面の記録2行 | 在庫10→11→11冊。Aの要求2件ともHTTP 200、更新1件、画面の記録1行 |
| 初期化してBを一度返す | 在庫10→11冊。Bの要求・更新が各1件。Aは未返却 | 在庫10→11冊。Bの要求・更新が各1件。Aは未返却 |
| 自動判定18項目 | 14件合格・4件不合格。終了コード1 | 18件合格。著者の追試で終了コード0 |

修正後の独立検証の `run.log` には、Aの返却が二度ともHTTP 200だったことと、サーバーの更新が1件だったことが残っています。以下は該当行の抜粋です。

```text
2026-11-30T22:59:21.049Z pressed "L-101を返却" -> POST /returns/L-101 200
2026-11-30T22:59:21.109Z pressed "L-101を返却" -> POST /returns/L-101 200
2026-11-30T22:59:21.148Z PASS [A-twice] 2nd press: server events has one entry: actual=[{"loanId":"L-101","before":10,"after":11}] expected=[{"loanId":"L-101","before":10,"after":11}]
```

修正前の4件の不合格は、Aの二度目を押した後の画面とサーバーの在庫、画面の返却記録とサーバーの更新記録です。どちらも `run.log` にサーバー停止が記録され、直後の `check-evidence` で画像5枚、`result.json`、`run.log` が残っていると確認できました。後片付けの実測はサーバー停止と証拠の残存までです。以下の2枚はその実行から取り出した、Aの二度目の返却直後の画面です。

![修正前。二度目の返却で在庫が12冊になり、L-101の返却記録が2行ある](/images/pstack-blueprint/library-return-browser-before.png)

![修正後。二度目の返却の後も在庫は11冊で、L-101の返却記録は1行](/images/pstack-blueprint/library-return-browser-after.png)

この結果は、教材をローカルで起動し、一つのブラウザーで順次操作した範囲のものです。同時クリックを別端末から送る場合や、データベースに保存する本番運用は、別の条件と検証手順で確かめます。今回再利用できるのは、別セッションが呼べる検証スキルと、各判定を画面・通信・状態から説明できる記録です。自分のプロジェクトでは、利用者の操作を一つ選び、その結果を照合できる状態と、変更を戻して再試行する手順を先に決めると、同じ形で引き継げます。

[次章](https://zenn.dev/h_m/books/pstack-blueprint/viewer/without-pstack)では、図書返却の修正を同じ初期版から、pstackを読み込まないClaude Codeにも依頼します。
