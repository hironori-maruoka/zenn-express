---
title: "会議室の予約導線を試作して選ぶ"
---

「初めて使う人が、09:30のCedarを見つけて予約できるようにしてほしい」。同じ目的で複数案を作り、操作数、満室の伝わり方、取消と復帰、日本語の案内を見て採用案を選びます。採用した案は、共通の状態モデルを持つ別の実装に移します。

| 工程 | プレイブック | スキル | 原則 |
|---|---|---|---|
| どんな選び方があるか試す | Prototype | `/arena` | Experience First、Exhaust the Design Space |
| 採用後に作る構造を決める | Feature | `/architect` | Model the Domain |
| 実装を委任してブラウザーで確認する | Feature | — | — |
| 二人の確定をモデルで検査する | — | `/statechart` | — |

![予約の操作を比べ、選んだ画面を検査する。三つの候補からAを採用。Cedarの確定は2操作、日本語の案内が決め手。採用案を実装して操作。取消で元の枠へ戻る。確定は1件。同じ枠は再選択不可。二人の操作をモデルで検証。確定時に空き確認あり：探索範囲で二重確定なし。空き確認を省いたモデル：最短4操作の反例。](/images/pstack-blueprint/illustrations/demo-91.png)

本文の実演記録をもとにした説明図。

## 何を比べるか決める

教材の枠は4つです。Cedarは09:00が満室、09:30が空き。Birchは09:00が空き、09:30が満室です。候補に同じ入力と要件を渡しました。

> 09:30のCedarを見つけて予約できること。満室は選べず、確定の前に戻れること。一度確定した枠は、その場で再度確定できないこと。

公式pstack v0.15.49と、Claude Proで認証したWSLのClaude Code CLI 2.1.332を使いました。候補AとBは `/pstack:arena` から二つの担当に同じ依頼を渡し、書き込み先を `scratch/A`、`scratch/B` に分けました。実行ログではPrototype、Arenaと二つの原則の参照を確認しました。 [Prototypeの固定版手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/prototype.md) · [Arenaの固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md)

初回の2案は、縦横の置き方が違っても、どちらも部屋と時刻を表で見せる構造でした。そこで追加の一案Cには、時刻から部屋を絞る構造を指定しました。A・Bが同じ依頼から独立に生まれた比較で、Cは設計の幅を広げるための追加試作です。 [Exhaust the Design Spaceの固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-exhaust-the-design-space/SKILL.md)

![候補Aの日本語の格子型表示](/images/pstack-blueprint/ch91/A.png)

![候補Bの確認欄。Escで戻れることが表示されている](/images/pstack-blueprint/ch91/B-confirmation.png)

![候補Cは時刻を選んでから部屋を見る](/images/pstack-blueprint/ch91/C.png)

## 操作した結果で選ぶ

ChromeとPlaywrightで、960×720の画面を各案で開きました。比較したのは、Cedarの09:30を選ぶ、確認から戻る、もう一度選んで確定する、同じ枠をもう一度選べないことを確認する一連の操作です。表の操作数には、確定までの最短のクリックだけを数え、取消や検査用の操作は含めません。

| 候補 | 探し方 | 確定まで | 満室の表示 | 取消時のフォーカス |
|---|---|---:|---|---|
| A | 部屋×時刻の表、日本語 | 2操作 | 初期画面で「満室」「選択不可」 | 元の空き枠に戻った |
| B | 時刻×部屋の表、英語 | 2操作 | 初期画面で「Full」、操作不可 | 元の空き枠に戻った |
| C | 時刻を選んで部屋を絞る、日本語 | 3操作 | 空室のみのフィルターを外すと表示、操作不可 | 元の空き枠に戻った |

A・B・CのHTMLと画面、実測の操作結果を、匿名の候補として別セッションのCodexに渡しました。操作数、満室の伝わり方、取消とフォーカス、日本語の案内の4軸で各2点とし、Aは8点、BとCは6点でした。採点内訳は「操作数、満室、取消と復帰、日本語」の順に、Aが2・2・2・2、Bが2・2・2・0、Cが1・1・2・2でした。これは固定シナリオによる比較です。利用者を招いた実地の調査は含みません。Claude Codeから直接別ベンダーを呼んだのではなく、著者が別プロセスの審査へつなぎました。 [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

AとBは日本語以外の3軸で同点で、Aの日本語の案内が決め手でした。Cと比べると、Aは少ない操作で確定でき、満室は初期表示で分かります。Aを採用し、Bの確認欄にあった「Escでも取り消せる」という案内を取り込みます。AでもEscは動いていたので、操作そのものを追加する必要はなく、利用者に見える案内を増やす判断でした。候補ごとの実際の操作を比較した結果が、Experience Firstを適用した記録です。 [Experience Firstの固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-experience-first/SKILL.md)

## 採用した見た目を、状態を一か所で扱う実装へ移す

`/pstack:architect` が比較したのは、各ボタンや画面の条件で個別に状態を判断する案と、予約操作を共通の状態遷移で扱う案です。満室を選べるか、確認中か、取消や確定に応答してよいかは、画面部品をまたいで同じルールを使います。そこでModel the Domainの定義を読み、判断を `booking.js` の状態遷移に集める案を採りました。 [Architectの固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/architect/SKILL.md) · [Model the Domainの固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-model-the-domain/SKILL.md)

Architectは、枠の空き状況と、利用者が一覧と確認のどちらにいるかを個別の状態とし、それぞれの更新責任を一か所に持たせる構成を選びました。採用後の `booking.js` では、`reduce(state, action)` が `browsing` と `confirming` の間の遷移を扱い、画面は操作を `dispatch` に渡します。

Featureでは、主担当が上の作業範囲を定め、実装を担当に委任しました。実装担当による `production/booking.js` と `production/index.html` の作成は、担当の呼び出しと完了通知が同じIDでつながるログから確認しました。試作の各HTMLはそのままです。状態遷移では、選択時だけでなく確定時にも枠が空いているかを調べます。Chrome 158.0.8127.37で別に実行し、満室枠は選べない、Escで確認を閉じると元の枠に戻る、確定後の予約件数は1、同じ枠は再度選べないことを確認しました。この実演はローカルの試作と実動作確認までです。比較用の専用スイッチャーの代わりにHTMLを別々に開き、リベースとPRは扱っていません。 [Featureの固定版手順](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/feature.md)

![採用案を実装し、Cedarの09:30を確定した画面](/images/pstack-blueprint/ch91/booked.png)

Featureの引き継ぎでは、採用した実装と予約枠データを非公開の教材PR #5に載せました。最初のCIは予約枠データがなく失敗しました。データを同梱したhead `2cb0a3b` では、同じテストが通り、Actionsのログでcheckout先のSHAも一致しました。

## 二人が同時に確定しようとする場合をモデルで調べる

画面の操作検査は1セッションを対象にしました。これとは別に、`/pstack:statechart` では二人の操作がさまざまな順序で起きるモデルをTLA+で用意し、固定版のスクリプトからTLA+ Tools v1.7.4に同梱されているTLCを呼びました。Statechartは、配布に含まれるTypeScriptの実行入口から起動しました。

| モデル | 探索結果 |
|---|---|
| 空きを確認し、同じ遷移で予約済みに更新する | 10状態・14ステップを探索。二重確定を禁止する `NoDoubleConfirm` は成立 |
| 確定時に状態を確認しない | 9状態・13ステップを探索。二人が選択し、順番に確定する4ステップの最短反例 |

成立したモデルでは、空きの確認と確定への更新が一つの遷移です。その間に別の操作は入りません。二人とも選択した場合、先に確定した人が枠を取り、後から確定を試みた人は拒否に進みます。確認を省いたモデルでは、Statechartが生成したMermaidに違反した状態が示されました。以下は、Statechartの検査レポートが示した最短反例の経路を、生成図から抜き出して日本語の状態名で表したものです。生成図での状態IDは `s0 → s1 → s5 → s6 → s8` です。

![空き確認を省くと、u2が選択し、u1が選択して確定したあと、u2も確定できる](/images/pstack-blueprint/ch91/counterexample.png)

検査レポートに記録された4操作を順に追うと、次のようになります。

1. u2が空き枠を選ぶ。
2. u1も同じ枠を選ぶ。
3. u1が確定し、枠が予約済みになる。
4. 空きの再確認がないためu2も確定する。

最後の「二重確定」が `NoDoubleConfirm` の違反です。

モデルの成立範囲は「二人が同じ一枠を対象に、各自一度まで確定を試みる」という設定です。実サービスの同時アクセスやデータベースの更新の検査とは範囲が異なります。 [Statechartの固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/statechart/SKILL.md)

pstackを使うと、試作を比べて選び、別の担当に実装を渡し、画面操作と状態の両方で確かめる手順を再利用できます。

## 手元で確かめる

候補のHTMLを別々に開き、Cedarの09:30で「選ぶ、取り消す、再び選ぶ、確定する」の順に操作します。採用後の画面では、同じフォルダーに `booking.js` を置きます。確定後は予約が1件になり、同じ枠は選べません。確定に必要なクリックはAとBで2回、Cで3回です。取消後は選んだ枠へフォーカスが戻ります。BにはEscの案内が表示されます。

TLA+のファイルと同名の設定ファイルを保存します。実演の構成はNode.js 24.11.0、Java 25、TLA+ Tools v1.7.4です。同じ版の `tla2tools.jar` を取得し、環境変数 `TLA2TOOLS` にJARの絶対パスを指定します。JavaがPATHにない場合は `JAVA` に実行ファイルの絶対パスを指定します。第90章で設定した `PSTACK_PLUGIN_DIR` を使い、モデルを保存したフォルダーで次を実行します。反例モデルはファイル名・設定名・出力先を `SlotBookingNoCheck` に変えて実行します。再実行するときも、`--out` は新規または空の出力先にします。

```bash
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" \
  SlotBooking.tla --config SlotBooking.cfg --out verified-SlotBooking
```

出力先に `report.md` と `chart.mmd` が生成されます。成立版のレポートは `NoDoubleConfirm` の成立、反例版は `NoDoubleConfirm breaks` と最短4ステップを示します。 [TLA+ Tools v1.7.4の配布](https://github.com/tlaplus/tlaplus/releases/tag/v1.7.4)

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

:::details A/index.html

```html:A/index.html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>会議室の予約(試作 A)</title>
<style>
  :root {
    --ink: #1d2433; --muted: #5b6577; --line: #c9d0dc; --bg: #f4f6fa;
    --open: #0b6b3a; --open-bg: #e6f6ec; --full: #6b7280; --full-bg: #e5e7eb;
    --sel: #1d4ed8; --sel-bg: #e8efff; --mine: #7c2d92; --mine-bg: #f6e8fa;
  }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, "Hiragino Sans", "Noto Sans JP", sans-serif; color: var(--ink); background: var(--bg); }
  main { max-width: 640px; margin: 0 auto; padding: 24px 16px 64px; }
  h1 { font-size: 1.4rem; margin: 0 0 4px; }
  .lead { margin: 0 0 16px; color: var(--muted); }
  .legend { display: flex; gap: 16px; flex-wrap: wrap; margin: 0 0 12px; padding: 0; list-style: none; font-size: .9rem; }
  .legend li { display: flex; align-items: center; gap: 6px; }
  .swatch { width: 16px; height: 16px; border-radius: 4px; border: 2px solid; display: inline-block; }
  .swatch.open { background: var(--open-bg); border-color: var(--open); }
  .swatch.full { background: repeating-linear-gradient(45deg, var(--full-bg), var(--full-bg) 3px, #fff 3px, #fff 6px); border-color: var(--full); }
  table.grid { width: 100%; border-collapse: separate; border-spacing: 8px; table-layout: fixed; }
  .grid th { font-weight: 600; text-align: center; padding: 4px; }
  .grid th[scope=row] { text-align: right; width: 5.5em; }
  .slot { width: 100%; min-height: 72px; border-radius: 10px; border: 2px solid; font: inherit; cursor: pointer;
          display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px; }
  .slot .state { font-weight: 700; }
  .slot .hint { font-size: .8rem; }
  .slot[data-state=open] { background: var(--open-bg); border-color: var(--open); color: var(--open); }
  .slot[data-state=open]:hover { background: #d3f0de; }
  .slot[data-state=full] { background: repeating-linear-gradient(45deg, var(--full-bg), var(--full-bg) 6px, #fff 6px, #fff 12px);
                           border-color: var(--full); color: var(--full); cursor: not-allowed; }
  .slot[data-state=mine] { background: var(--mine-bg); border-color: var(--mine); color: var(--mine); cursor: default; }
  .slot[aria-pressed=true] { background: var(--sel-bg); border-color: var(--sel); color: var(--sel); box-shadow: 0 0 0 3px #bcd0ff; }
  .slot:focus-visible, button.btn:focus-visible, #confirm-panel:focus-visible { outline: 3px solid #f59e0b; outline-offset: 2px; }
  #confirm-panel { margin-top: 16px; padding: 16px; background: #fff; border: 2px solid var(--sel); border-radius: 12px; }
  #confirm-panel h2 { font-size: 1.1rem; margin: 0 0 4px; }
  #confirm-panel p { margin: 0 0 12px; }
  .actions { display: flex; gap: 8px; flex-wrap: wrap; }
  button.btn { font: inherit; padding: 10px 18px; border-radius: 8px; border: 2px solid var(--sel); cursor: pointer; min-height: 44px; }
  #confirm-button { background: var(--sel); color: #fff; font-weight: 700; }
  #confirm-button:disabled { background: #9aa6c4; border-color: #9aa6c4; cursor: not-allowed; }
  #cancel-button { background: #fff; color: var(--sel); }
  #status-message { margin-top: 16px; padding: 12px 16px; border-radius: 10px; background: var(--mine-bg); border: 2px solid var(--mine); }
  #status-message.error { background: #fdecec; border-color: #b42318; color: #7a1a12; }
  [hidden] { display: none !important; }
  #bookings { margin-top: 24px; }
  #bookings h2 { font-size: 1rem; margin: 0 0 4px; }
  #bookings ul { margin: 0; padding-left: 1.2em; }
</style>
</head>
<body>
<main>
  <h1>会議室の予約</h1>
  <p class="lead" id="instructions">空いている枠(緑)を選ぶと、確認が表示されます。確認するまで予約は確定しません。</p>

  <ul class="legend" aria-label="凡例">
    <li><span class="swatch open" aria-hidden="true"></span>空き(選べます)</li>
    <li><span class="swatch full" aria-hidden="true"></span>満室(選べません)</li>
  </ul>

  <table class="grid" id="slot-grid" aria-describedby="instructions">
    <caption class="sr-only" style="position:absolute;left:-9999px">会議室と時間ごとの空き状況</caption>
    <thead><tr id="time-header"><td></td></tr></thead>
    <tbody id="room-rows"></tbody>
  </table>

  <section id="confirm-panel" role="region" aria-labelledby="confirm-title" tabindex="-1" hidden>
    <h2 id="confirm-title">この内容で予約しますか?</h2>
    <p id="confirm-summary"></p>
    <div class="actions">
      <button type="button" class="btn" id="confirm-button">予約を確定する</button>
      <button type="button" class="btn" id="cancel-button">戻る(予約しない)</button>
    </div>
  </section>

  <div id="status-message" tabindex="-1" role="status" aria-live="polite" hidden></div>

  <section id="bookings" hidden>
    <h2>あなたの予約</h2>
    <ul id="booking-list"></ul>
  </section>
</main>

<script>
// Embedded copy of slots.json (no fetch, works from file://)
const SLOTS = [{"id":"cedar-0900","room":"Cedar","time":"09:00","status":"booked"},{"id":"cedar-0930","room":"Cedar","time":"09:30","status":"open"},{"id":"birch-0900","room":"Birch","time":"09:00","status":"open"},{"id":"birch-0930","room":"Birch","time":"09:30","status":"booked"}];

const state = { slots: SLOTS.map(s => ({...s})), selectedId: null, mine: [] };
const $ = id => document.getElementById(id);
const byId = id => state.slots.find(s => s.id === id);
const rooms = [...new Set(SLOTS.map(s => s.room))];
const times = [...new Set(SLOTS.map(s => s.time))];

function slotState(s) {
  if (state.mine.includes(s.id)) return 'mine';
  return s.status === 'booked' ? 'full' : 'open';
}

function render() {
  const header = $('time-header');
  if (!header.dataset.built) {
    header.innerHTML = '<td></td>' + times.map(t => `<th scope="col" data-time="${t}">${t}</th>`).join('');
    header.dataset.built = '1';
  }
  $('room-rows').innerHTML = rooms.map(room => {
    const cells = times.map(t => {
      const s = state.slots.find(x => x.room === room && x.time === t);
      if (!s) return '<td></td>';
      const st = slotState(s);
      const selected = state.selectedId === s.id;
      const label = { open: '空き', full: '満室', mine: 'あなたの予約' }[st];
      const aria = `${s.room} ${s.time} ${label}` + (st === 'full' ? '、選択できません' : st === 'open' ? '、選択して予約の確認へ' : '');
      const hint = st === 'open' ? (selected ? '選択中' : 'クリックで選択') : st === 'full' ? '選択不可' : '予約済み';
      return `<td><button type="button" class="slot" id="slot-${s.id}" data-slot-id="${s.id}" data-state="${st}"
        aria-label="${aria}" ${st === 'open' ? `aria-pressed="${selected}"` : 'disabled'}>
        <span class="state">${label}</span><span class="hint" aria-hidden="true">${hint}</span></button></td>`;
    }).join('');
    return `<tr data-room="${room}"><th scope="row">${room}</th>${cells}</tr>`;
  }).join('');

  const sel = state.selectedId && byId(state.selectedId);
  $('confirm-panel').hidden = !sel;
  if (sel) {
    $('confirm-summary').textContent = `${sel.room} / ${sel.time} の枠を予約します。`;
    $('confirm-button').disabled = slotState(sel) !== 'open';
  }
  $('bookings').hidden = state.mine.length === 0;
  $('booking-list').innerHTML = state.mine.map(id => {
    const s = byId(id); return `<li data-booking-id="${id}">${s.room} ${s.time}</li>`;
  }).join('');
}

function message(text, isError) {
  const el = $('status-message');
  el.textContent = text; el.className = isError ? 'error' : ''; el.hidden = !text;
}

function select(id) {
  const s = byId(id);
  if (!s || slotState(s) !== 'open') return;   // full / already-booked slots cannot be selected
  state.selectedId = id;
  message('');
  render();
  $('confirm-panel').focus();
}

function cancel() {
  const id = state.selectedId;
  state.selectedId = null;
  render();
  message('予約はしていません。');
  if (id && $('slot-' + id)) $('slot-' + id).focus();
}

function confirmBooking() {
  const s = state.selectedId && byId(state.selectedId);
  if (!s) return;
  if (slotState(s) !== 'open') {                // same slot cannot be confirmed twice
    message(`${s.room} ${s.time} はすでに予約されています。`, true);
    state.selectedId = null; render(); return;
  }
  s.status = 'booked';
  state.mine.push(s.id);
  state.selectedId = null;
  render();
  message(`予約しました: ${s.room} ${s.time}`);
  $('status-message').focus();
}

$('room-rows').addEventListener('click', e => {
  const b = e.target.closest('button.slot');
  if (b && !b.disabled) select(b.dataset.slotId);
});
$('confirm-button').addEventListener('click', confirmBooking);
$('cancel-button').addEventListener('click', cancel);
document.addEventListener('keydown', e => { if (e.key === 'Escape' && state.selectedId) cancel(); });

render();
</script>
</body>
</html>
```

:::

:::details B/index.html

```html:B/index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Book a meeting room (prototype B)</title>
<style>
  :root {
    --open-bg: #e8f5ec; --open-border: #2e7d4f; --open-text: #1b5e36;
    --full-bg: #f1f1f1; --full-border: #b5b5b5; --full-text: #6b6b6b;
    --sel-bg: #1f5fbf; --sel-text: #fff;
    --mine-bg: #fff4d6; --mine-border: #b8860b; --mine-text: #6b4e00;
  }
  * { box-sizing: border-box; }
  body { font-family: system-ui, -apple-system, "Segoe UI", sans-serif; margin: 0; padding: 24px; color: #1d1d1d; background: #fafafa; }
  main { max-width: 560px; margin: 0 auto; }
  h1 { font-size: 1.4rem; margin: 0 0 4px; }
  .hint { margin: 0 0 16px; color: #444; }
  .legend { display: flex; gap: 16px; flex-wrap: wrap; font-size: .85rem; margin-bottom: 12px; padding: 0; list-style: none; }
  .legend li { display: flex; align-items: center; gap: 6px; }
  .swatch { width: 18px; height: 18px; border-radius: 4px; border: 2px solid; display: inline-block; }
  .swatch.open { background: var(--open-bg); border-color: var(--open-border); }
  .swatch.full { background: repeating-linear-gradient(45deg, var(--full-bg) 0 4px, #dcdcdc 4px 8px); border-color: var(--full-border); }
  .swatch.mine { background: var(--mine-bg); border-color: var(--mine-border); }

  table { width: 100%; border-collapse: separate; border-spacing: 8px; }
  th { font-weight: 600; text-align: left; font-size: .95rem; }
  thead th { text-align: center; }
  td { padding: 0; }

  .slot {
    width: 100%; min-height: 64px; border-radius: 8px; border: 2px solid; font: inherit;
    display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
  }
  .slot .label { font-weight: 600; }
  .slot .state { font-size: .8rem; }
  .slot[data-status="open"] { background: var(--open-bg); border-color: var(--open-border); color: var(--open-text); cursor: pointer; }
  .slot[data-status="open"]:hover { filter: brightness(.96); }
  .slot[data-status="open"][aria-pressed="true"] { background: var(--sel-bg); border-color: var(--sel-bg); color: var(--sel-text); }
  .slot[data-status="booked"] {
    background: repeating-linear-gradient(45deg, var(--full-bg) 0 6px, #e2e2e2 6px 12px);
    border-color: var(--full-border); border-style: dashed; color: var(--full-text); cursor: not-allowed;
  }
  .slot[data-status="booked"] .label { text-decoration: line-through; }
  .slot[data-status="mine"] { background: var(--mine-bg); border-color: var(--mine-border); color: var(--mine-text); cursor: default; }
  .slot:focus-visible { outline: 3px solid #f0a500; outline-offset: 2px; }

  #confirm-panel {
    margin-top: 16px; padding: 16px; border-radius: 10px; background: #fff;
    border: 2px solid var(--sel-bg); box-shadow: 0 2px 8px rgba(0,0,0,.08);
  }
  #confirm-panel[hidden] { display: none; }
  #confirm-panel h2 { font-size: 1.05rem; margin: 0 0 6px; }
  #confirm-panel p { margin: 0 0 14px; }
  .actions { display: flex; gap: 10px; flex-wrap: wrap; }
  .actions button { font: inherit; padding: 10px 18px; border-radius: 6px; cursor: pointer; border: 2px solid; }
  #confirm-booking { background: var(--sel-bg); border-color: var(--sel-bg); color: #fff; font-weight: 600; }
  #confirm-booking:disabled { opacity: .5; cursor: not-allowed; }
  #cancel-booking { background: #fff; border-color: #888; color: #222; }
  .kbd-hint { font-size: .8rem; color: #666; margin-top: 8px; }

  #status-message { margin-top: 16px; min-height: 1.5em; font-weight: 500; }
  #status-message.success { color: #1b5e36; }
  #status-message.error { color: #a12020; }
  .sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }
</style>
</head>
<body>
<main>
  <h1 id="page-title">Book a meeting room</h1>
  <p class="hint" id="page-hint">Pick a green slot, then confirm. Grey striped slots are full and can't be picked.</p>

  <ul class="legend" aria-label="Legend">
    <li><span class="swatch open" aria-hidden="true"></span>Open</li>
    <li><span class="swatch full" aria-hidden="true"></span>Full</li>
    <li><span class="swatch mine" aria-hidden="true"></span>Booked by you</li>
  </ul>

  <table id="slot-grid" aria-labelledby="page-title" aria-describedby="page-hint">
    <thead id="slot-grid-head"></thead>
    <tbody id="slot-grid-body"></tbody>
  </table>

  <section id="confirm-panel" role="region" aria-labelledby="confirm-title" hidden>
    <h2 id="confirm-title">Confirm your booking</h2>
    <p id="confirm-summary"></p>
    <div class="actions">
      <button type="button" id="confirm-booking" data-action="confirm">Confirm booking</button>
      <button type="button" id="cancel-booking" data-action="cancel">Back, don't book</button>
    </div>
    <div class="kbd-hint">Nothing is booked until you press Confirm. Press Esc or pick another slot to change your mind.</div>
  </section>

  <div id="status-message" role="status" aria-live="polite"></div>
</main>

<script>
  // Embedded copy of slots.json (no fetch, works from file://).
  const SLOTS = [
    {"id":"cedar-0900","room":"Cedar","time":"09:00","status":"booked"},
    {"id":"cedar-0930","room":"Cedar","time":"09:30","status":"open"},
    {"id":"birch-0900","room":"Birch","time":"09:00","status":"open"},
    {"id":"birch-0930","room":"Birch","time":"09:30","status":"booked"}
  ];

  // status: "open" | "booked" (full, someone else) | "mine" (booked in this session)
  const state = { slots: SLOTS.map(s => ({ ...s })), selectedId: null };

  const grid = {
    head: document.getElementById('slot-grid-head'),
    body: document.getElementById('slot-grid-body'),
  };
  const panel = document.getElementById('confirm-panel');
  const summary = document.getElementById('confirm-summary');
  const confirmBtn = document.getElementById('confirm-booking');
  const cancelBtn = document.getElementById('cancel-booking');
  const statusMsg = document.getElementById('status-message');

  const rooms = [...new Set(state.slots.map(s => s.room))];
  const times = [...new Set(state.slots.map(s => s.time))].sort();
  const findSlot = id => state.slots.find(s => s.id === id);
  const STATE_TEXT = { open: 'Open', booked: 'Full', mine: 'Booked by you' };

  function buildGrid() {
    const hr = document.createElement('tr');
    hr.appendChild(Object.assign(document.createElement('th'), { scope: 'col', innerHTML: '<span class="sr-only">Time</span>' }));
    rooms.forEach(r => hr.appendChild(Object.assign(document.createElement('th'), { scope: 'col', textContent: r })));
    grid.head.appendChild(hr);

    times.forEach(t => {
      const tr = document.createElement('tr');
      tr.appendChild(Object.assign(document.createElement('th'), { scope: 'row', textContent: t }));
      rooms.forEach(r => {
        const td = document.createElement('td');
        const slot = state.slots.find(s => s.room === r && s.time === t);
        if (slot) {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'slot';
          btn.id = 'slot-' + slot.id;
          btn.dataset.slotId = slot.id;
          btn.dataset.room = slot.room;
          btn.dataset.time = slot.time;
          btn.innerHTML = '<span class="label"></span><span class="state"></span>';
          btn.querySelector('.label').textContent = slot.time;
          btn.addEventListener('click', () => selectSlot(slot.id));
          td.appendChild(btn);
        }
        tr.appendChild(td);
      });
      grid.body.appendChild(tr);
    });
  }

  function render() {
    state.slots.forEach(slot => {
      const btn = document.getElementById('slot-' + slot.id);
      const selected = state.selectedId === slot.id;
      btn.dataset.status = slot.status;
      btn.querySelector('.state').textContent = selected ? 'Selected' : STATE_TEXT[slot.status];
      // Full / already-booked slots are truly disabled (not focusable, not clickable).
      btn.disabled = slot.status !== 'open';
      btn.setAttribute('aria-pressed', String(selected));
      btn.setAttribute('aria-label',
        `${slot.room} ${slot.time}, ${STATE_TEXT[slot.status]}` + (selected ? ', selected' : ''));
    });

    const sel = state.selectedId && findSlot(state.selectedId);
    if (sel && sel.status === 'open') {
      summary.textContent = `Room ${sel.room} at ${sel.time}.`;
      summary.dataset.slotId = sel.id;
      confirmBtn.disabled = false;
      confirmBtn.setAttribute('aria-label', `Confirm booking for ${sel.room} at ${sel.time}`);
      panel.hidden = false;
    } else {
      delete summary.dataset.slotId;
      confirmBtn.disabled = true;
      panel.hidden = true;
    }
  }

  function setMessage(text, kind) {
    statusMsg.textContent = text;
    statusMsg.className = kind || '';
  }

  function selectSlot(id) {
    const slot = findSlot(id);
    if (!slot || slot.status !== 'open') {
      setMessage(`${slot ? slot.room + ' ' + slot.time : 'That slot'} is full and can't be booked.`, 'error');
      return;
    }
    state.selectedId = id;
    setMessage('');
    render();
    confirmBtn.focus();
  }

  function cancelSelection() {
    const prev = state.selectedId;
    if (!prev) return;
    state.selectedId = null;
    render();
    setMessage('No booking made.', '');
    const btn = document.getElementById('slot-' + prev);
    if (btn && !btn.disabled) btn.focus();
  }

  function confirmBooking() {
    const slot = state.selectedId && findSlot(state.selectedId);
    // Guard: a slot can only be confirmed once, and only while open.
    if (!slot || slot.status !== 'open') {
      setMessage('This slot is no longer available to confirm.', 'error');
      state.selectedId = null;
      render();
      return;
    }
    confirmBtn.disabled = true; // prevent double click before re-render
    slot.status = 'mine';
    state.selectedId = null;
    render();
    setMessage(`Booked: ${slot.room} at ${slot.time}.`, 'success');
    document.body.dataset.lastBooked = slot.id;
  }

  confirmBtn.addEventListener('click', confirmBooking);
  cancelBtn.addEventListener('click', cancelSelection);
  document.addEventListener('keydown', e => {
    if (e.key === 'Escape' && !panel.hidden) cancelSelection();
  });

  buildGrid();
  render();
</script>
</body>
</html>
```

:::

:::details C/index.html

```html:C/index.html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>会議室の予約(試作 C: 時刻先行リスト)</title>
<style>
  :root { --ink:#1d2433; --muted:#5b6577; --line:#c9d0dc; --bg:#f4f6fa; --open:#0b6b3a; --open-bg:#e6f6ec;
          --full:#6b7280; --full-bg:#e5e7eb; --sel:#1d4ed8; --sel-bg:#e8efff; --mine:#7c2d92; --mine-bg:#f6e8fa; }
  * { box-sizing: border-box; }
  body { margin:0; font:16px/1.5 system-ui,"Hiragino Sans","Noto Sans JP",sans-serif; color:var(--ink); background:var(--bg); }
  main { max-width:560px; margin:0 auto; padding:24px 16px 64px; }
  h1 { font-size:1.4rem; margin:0 0 4px; }
  h2 { font-size:1rem; margin:20px 0 8px; }
  .lead { margin:0 0 8px; color:var(--muted); }
  .times { display:flex; gap:8px; flex-wrap:wrap; }
  .time { font:inherit; min-height:56px; min-width:112px; padding:6px 14px; border-radius:10px; border:2px solid var(--line);
          background:#fff; cursor:pointer; display:flex; flex-direction:column; align-items:center; }
  .time .count { font-size:.8rem; color:var(--muted); }
  .time[aria-checked=true] { border-color:var(--sel); background:var(--sel-bg); color:var(--sel); font-weight:700; }
  .time[aria-checked=true] .count { color:var(--sel); }
  .filter { display:flex; align-items:center; gap:8px; margin:12px 0 0; min-height:44px; }
  .filter input { width:20px; height:20px; }
  ul.rooms { list-style:none; margin:0; padding:0; display:grid; gap:8px; }
  .room { width:100%; min-height:64px; padding:8px 16px; border-radius:10px; border:2px solid; font:inherit; text-align:left;
          display:flex; justify-content:space-between; align-items:center; cursor:pointer; }
  .room .name { font-weight:700; }
  .room[data-state=open] { background:var(--open-bg); border-color:var(--open); color:var(--open); }
  .room[data-state=open]:hover { background:#d3f0de; }
  .room[data-state=full] { background:repeating-linear-gradient(45deg,var(--full-bg),var(--full-bg) 6px,#fff 6px,#fff 12px);
                           border-color:var(--full); border-style:dashed; color:var(--full); cursor:not-allowed; }
  .room[data-state=full] .name { text-decoration:line-through; }
  .room[data-state=mine] { background:var(--mine-bg); border-color:var(--mine); color:var(--mine); cursor:default; }
  .room[aria-pressed=true] { background:var(--sel-bg); border-color:var(--sel); color:var(--sel); box-shadow:0 0 0 3px #bcd0ff; }
  .empty { padding:16px; border:2px dashed var(--line); border-radius:10px; background:#fff; color:var(--muted); }
  :focus-visible { outline:3px solid #f59e0b; outline-offset:2px; }
  #confirm-panel { margin-top:16px; padding:16px; background:#fff; border:2px solid var(--sel); border-radius:12px; }
  #confirm-panel h2 { margin:0 0 4px; font-size:1.1rem; }
  #confirm-panel p { margin:0 0 12px; }
  .actions { display:flex; gap:8px; flex-wrap:wrap; }
  button.btn { font:inherit; padding:10px 18px; border-radius:8px; border:2px solid var(--sel); cursor:pointer; min-height:44px; }
  #confirm-button { background:var(--sel); color:#fff; font-weight:700; }
  #confirm-button:disabled { background:#9aa6c4; border-color:#9aa6c4; cursor:not-allowed; }
  #cancel-button { background:#fff; color:var(--sel); }
  #status-message { margin-top:16px; padding:12px 16px; border-radius:10px; background:var(--mine-bg); border:2px solid var(--mine); }
  #status-message.error { background:#fdecec; border-color:#b42318; color:#7a1a12; }
  [hidden] { display:none !important; }
  #bookings ul { margin:0; padding-left:1.2em; }
</style>
</head>
<body>
<main>
  <h1>会議室の予約</h1>
  <p class="lead" id="instructions">先に時刻を選ぶと、その時刻の部屋が一覧に出ます。空いている部屋を選び、確認してから確定します。</p>

  <h2 id="time-label">1. 時刻を選ぶ</h2>
  <div class="times" id="time-list" role="radiogroup" aria-labelledby="time-label"></div>

  <h2 id="room-label">2. 部屋を選ぶ</h2>
  <label class="filter"><input type="checkbox" id="only-open" checked> 空室だけ表示</label>
  <ul class="rooms" id="room-list" aria-labelledby="room-label"></ul>

  <section id="confirm-panel" role="region" aria-labelledby="confirm-title" tabindex="-1" hidden>
    <h2 id="confirm-title">この内容で予約しますか?</h2>
    <p id="confirm-summary"></p>
    <div class="actions">
      <button type="button" class="btn" id="confirm-button">予約を確定する</button>
      <button type="button" class="btn" id="cancel-button">戻る(予約しない)</button>
    </div>
  </section>

  <div id="status-message" tabindex="-1" role="status" aria-live="polite" hidden></div>

  <section id="bookings" hidden>
    <h2>あなたの予約</h2>
    <ul id="booking-list"></ul>
  </section>
</main>

<script>
// Embedded copy of slots.json (no fetch, works from file://)
const SLOTS = [{"id":"cedar-0900","room":"Cedar","time":"09:00","status":"booked"},{"id":"cedar-0930","room":"Cedar","time":"09:30","status":"open"},{"id":"birch-0900","room":"Birch","time":"09:00","status":"open"},{"id":"birch-0930","room":"Birch","time":"09:30","status":"booked"}];

const times = [...new Set(SLOTS.map(s => s.time))].sort();
const state = { slots: SLOTS.map(s => ({...s})), time: times[0], onlyOpen: true, selectedId: null, mine: [] };
const $ = id => document.getElementById(id);
const byId = id => state.slots.find(s => s.id === id);
const slotState = s => state.mine.includes(s.id) ? 'mine' : s.status === 'booked' ? 'full' : 'open';
const LABEL = { open:'空き', full:'満室', mine:'あなたの予約' };

function render() {
  $('time-list').innerHTML = times.map(t => {
    const n = state.slots.filter(s => s.time === t && slotState(s) === 'open').length;
    return `<button type="button" role="radio" class="time" data-time="${t}" aria-checked="${t === state.time}">
      <span>${t}</span><span class="count">空き ${n} 室</span></button>`;
  }).join('');

  const all = state.slots.filter(s => s.time === state.time);
  const shown = state.onlyOpen ? all.filter(s => slotState(s) === 'open' || s.id === state.selectedId) : all;
  $('room-list').innerHTML = shown.length ? shown.map(s => {
    const st = slotState(s), sel = state.selectedId === s.id;
    const aria = `${s.room} ${s.time} ${LABEL[st]}` + (st === 'full' ? '、選択できません' : '');
    return `<li><button type="button" class="room" id="slot-${s.id}" data-slot-id="${s.id}" data-state="${st}" aria-label="${aria}"
      ${st === 'open' ? `aria-pressed="${sel}"` : 'disabled'}>
      <span class="name">${s.room}</span><span>${sel ? '選択中' : LABEL[st]}</span></button></li>`;
  }).join('') : `<li class="empty">${state.time} に空いている部屋はありません。別の時刻を選んでください。</li>`;

  const sel = state.selectedId && byId(state.selectedId);
  $('confirm-panel').hidden = !sel;
  if (sel) {
    $('confirm-summary').textContent = `${sel.room} / ${sel.time} の枠を予約します。`;
    $('confirm-button').disabled = slotState(sel) !== 'open';
  }
  $('bookings').hidden = !state.mine.length;
  $('booking-list').innerHTML = state.mine.map(id => { const s = byId(id); return `<li data-booking-id="${id}">${s.room} ${s.time}</li>`; }).join('');
}

function message(text, isError) {
  const el = $('status-message'); el.textContent = text; el.className = isError ? 'error' : ''; el.hidden = !text;
}

function pickTime(t) {
  state.time = t; state.selectedId = null; message(''); render();
  const b = document.querySelector(`.time[data-time="${t}"]`); if (b) b.focus();
}

function select(id) {
  const s = byId(id);
  if (!s || slotState(s) !== 'open') return;   // full / already-booked rooms cannot be selected
  state.selectedId = id; message(''); render(); $('confirm-panel').focus();
}

function cancel() {
  const id = state.selectedId; if (!id) return;
  state.selectedId = null; render(); message('予約はしていません。');
  const b = $('slot-' + id); if (b && !b.disabled) b.focus();
}

function confirmBooking() {
  const s = state.selectedId && byId(state.selectedId);
  if (!s) return;
  if (slotState(s) !== 'open') {               // same slot cannot be confirmed twice
    message(`${s.room} ${s.time} はすでに予約されています。`, true);
    state.selectedId = null; render(); return;
  }
  s.status = 'booked'; state.mine.push(s.id); state.selectedId = null;
  render(); message(`予約しました: ${s.room} ${s.time}`); $('status-message').focus();
}

$('time-list').addEventListener('click', e => { const b = e.target.closest('.time'); if (b) pickTime(b.dataset.time); });
$('room-list').addEventListener('click', e => { const b = e.target.closest('button.room'); if (b && !b.disabled) select(b.dataset.slotId); });
$('only-open').addEventListener('change', e => { state.onlyOpen = e.target.checked; render(); });
$('confirm-button').addEventListener('click', confirmBooking);
$('cancel-button').addEventListener('click', cancel);
document.addEventListener('keydown', e => { if (e.key === 'Escape' && state.selectedId) cancel(); });

render();
</script>
</body>
</html>
```

:::

:::details production/index.html

```html:production/index.html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>会議室の予約</title>
<style>
  :root {
    --ink: #1d2433; --muted: #5b6577; --line: #c9d0dc; --bg: #f4f6fa;
    --open: #0b6b3a; --open-bg: #e6f6ec; --full: #6b7280; --full-bg: #e5e7eb;
    --sel: #1d4ed8; --sel-bg: #e8efff; --mine: #7c2d92; --mine-bg: #f6e8fa;
  }
  * { box-sizing: border-box; }
  body { margin: 0; font: 16px/1.5 system-ui, "Hiragino Sans", "Noto Sans JP", sans-serif; color: var(--ink); background: var(--bg); }
  main { max-width: 640px; margin: 0 auto; padding: 24px 16px 64px; }
  h1 { font-size: 1.4rem; margin: 0 0 4px; }
  .lead { margin: 0 0 16px; color: var(--muted); }
  .legend { display: flex; gap: 16px; flex-wrap: wrap; margin: 0 0 12px; padding: 0; list-style: none; font-size: .9rem; }
  .legend li { display: flex; align-items: center; gap: 6px; }
  .swatch { width: 16px; height: 16px; border-radius: 4px; border: 2px solid; display: inline-block; }
  .swatch.open { background: var(--open-bg); border-color: var(--open); }
  .swatch.full { background: repeating-linear-gradient(45deg, var(--full-bg), var(--full-bg) 3px, #fff 3px, #fff 6px); border-color: var(--full); }
  table.grid { width: 100%; border-collapse: separate; border-spacing: 8px; table-layout: fixed; }
  .grid th { font-weight: 600; text-align: center; padding: 4px; }
  .grid th[scope=row] { text-align: right; width: 5.5em; }
  .slot { width: 100%; min-height: 72px; border-radius: 10px; border: 2px solid; font: inherit; cursor: pointer;
          display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px; }
  .slot .state { font-weight: 700; }
  .slot .hint { font-size: .8rem; }
  .slot[data-state=open] { background: var(--open-bg); border-color: var(--open); color: var(--open); }
  .slot[data-state=open]:hover { background: #d3f0de; }
  .slot[data-state=full] { background: repeating-linear-gradient(45deg, var(--full-bg), var(--full-bg) 6px, #fff 6px, #fff 12px);
                           border-color: var(--full); color: var(--full); cursor: not-allowed; }
  .slot[data-state=mine] { background: var(--mine-bg); border-color: var(--mine); color: var(--mine); cursor: default; }
  .slot[aria-pressed=true] { background: var(--sel-bg); border-color: var(--sel); color: var(--sel); box-shadow: 0 0 0 3px #bcd0ff; }
  .slot:focus-visible, button.btn:focus-visible, #confirm-panel:focus-visible { outline: 3px solid #f59e0b; outline-offset: 2px; }
  #confirm-panel { margin-top: 16px; padding: 16px; background: #fff; border: 2px solid var(--sel); border-radius: 12px; }
  #confirm-panel h2 { font-size: 1.1rem; margin: 0 0 4px; }
  #confirm-panel p { margin: 0 0 12px; }
  #confirm-panel #confirm-hint { color: var(--muted); font-size: .9rem; }
  .actions { display: flex; gap: 8px; flex-wrap: wrap; }
  button.btn { font: inherit; padding: 10px 18px; border-radius: 8px; border: 2px solid var(--sel); cursor: pointer; min-height: 44px; }
  #confirm-button { background: var(--sel); color: #fff; font-weight: 700; }
  #cancel-button { background: #fff; color: var(--sel); }
  #status-message { margin-top: 16px; padding: 12px 16px; border-radius: 10px; background: var(--mine-bg); border: 2px solid var(--mine); }
  #status-message.error { background: #fdecec; border-color: #b42318; color: #7a1a12; }
  [hidden] { display: none !important; }
  #bookings { margin-top: 24px; }
  #bookings h2 { font-size: 1rem; margin: 0 0 4px; }
  #bookings ul { margin: 0; padding-left: 1.2em; }
</style>
</head>
<body>
<main>
  <h1>会議室の予約</h1>
  <p class="lead" id="instructions">空いている枠(緑)を選ぶと、確認が表示されます。確認するまで予約は確定しません。</p>

  <ul class="legend" aria-label="凡例">
    <li><span class="swatch open" aria-hidden="true"></span>空き(選べます)</li>
    <li><span class="swatch full" aria-hidden="true"></span>満室(選べません)</li>
  </ul>

  <table class="grid" id="slot-grid" aria-describedby="instructions">
    <caption class="sr-only" style="position:absolute;left:-9999px">会議室と時間ごとの空き状況</caption>
    <thead><tr id="time-header"><td></td></tr></thead>
    <tbody id="room-rows"></tbody>
  </table>

  <section id="confirm-panel" role="region" aria-labelledby="confirm-title" tabindex="-1" hidden>
    <h2 id="confirm-title">この内容で予約しますか?</h2>
    <p id="confirm-summary"></p>
    <p id="confirm-hint">Esc キーでも戻れます。確認するまで予約は確定しません。</p>
    <div class="actions">
      <button type="button" class="btn" id="confirm-button">予約を確定する</button>
      <button type="button" class="btn" id="cancel-button">戻る(予約しない)</button>
    </div>
  </section>

  <div id="status-message" tabindex="-1" role="status" aria-live="polite" hidden></div>

  <section id="bookings" hidden>
    <h2>あなたの予約</h2>
    <ul id="booking-list"></ul>
  </section>
</main>

<script src="booking.js"></script>
<script>
// Embedded copy of ../slots.json (no fetch, works from file://)
const SLOTS = [{"id":"cedar-0900","room":"Cedar","time":"09:00","status":"booked"},{"id":"cedar-0930","room":"Cedar","time":"09:30","status":"open"},{"id":"birch-0900","room":"Birch","time":"09:00","status":"open"},{"id":"birch-0930","room":"Birch","time":"09:30","status":"booked"}];

const $ = id => document.getElementById(id);
const rooms = [...new Set(SLOTS.map(s => s.room))];
const times = [...new Set(SLOTS.map(s => s.time))];

const VIEW = {
  open:   { dataState: 'open', label: '空き', aria: '、選択して予約の確認へ', hint: 'クリックで選択' },
  booked: { dataState: 'full', label: '満室', aria: '、選択できません', hint: '選択不可' },
  mine:   { dataState: 'mine', label: 'あなたの予約', aria: '', hint: '予約済み' },
};
const NOTICE = {
  cancelled: () => '予約はしていません。',
  booked: s => `予約しました: ${s.room} ${s.time}`,
  rejected: s => `${s.room} ${s.time} はすでに予約されています。`,
};

let state = initialState(SLOTS);

function slotButton(s) {
  const v = VIEW[s.status];
  const selected = state.selectedId === s.id;
  const pressable = s.status === 'open' ? `aria-pressed="${selected}"` : 'disabled';
  return `<button type="button" class="slot" id="slot-${s.id}" data-slot-id="${s.id}" data-state="${v.dataState}"
    aria-label="${s.room} ${s.time} ${v.label}${v.aria}" ${pressable}>
    <span class="state">${v.label}</span><span class="hint" aria-hidden="true">${selected ? '選択中' : v.hint}</span></button>`;
}

function render() {
  $('room-rows').innerHTML = rooms.map(room => {
    const cells = times.map(t => {
      const s = state.slots.find(x => x.room === room && x.time === t);
      return s ? `<td>${slotButton(s)}</td>` : '<td></td>';
    }).join('');
    return `<tr data-room="${room}"><th scope="row">${room}</th>${cells}</tr>`;
  }).join('');

  $('confirm-panel').hidden = state.phase !== 'confirming';
  if (state.phase === 'confirming') {
    const s = findSlot(state, state.selectedId);
    $('confirm-summary').textContent = `${s.room} / ${s.time} の枠を予約します。`;
  }

  const notice = state.notice;
  const msg = $('status-message');
  msg.textContent = notice ? NOTICE[notice.kind](findSlot(state, notice.slotId)) : '';
  msg.className = notice?.kind === 'rejected' ? 'error' : '';
  msg.hidden = !notice;

  const mine = myBookings(state);
  $('bookings').hidden = mine.length === 0;
  $('booking-list').innerHTML = mine.map(s => `<li data-booking-id="${s.id}">${s.room} ${s.time}</li>`).join('');
}

function dispatch(action) {
  const next = reduce(state, action);
  if (next === state) return;
  state = next;
  render();
  if (state.phase === 'confirming') $('confirm-panel').focus();
  else if (state.notice.kind === 'cancelled') $('slot-' + state.notice.slotId).focus();
  else $('status-message').focus();
}

$('time-header').innerHTML = '<td></td>' + times.map(t => `<th scope="col" data-time="${t}">${t}</th>`).join('');
$('room-rows').addEventListener('click', e => {
  const b = e.target.closest('button.slot');
  if (b) dispatch({ type: 'select', id: b.dataset.slotId });
});
$('confirm-button').addEventListener('click', () => dispatch({ type: 'confirm' }));
$('cancel-button').addEventListener('click', () => dispatch({ type: 'cancel' }));
document.addEventListener('keydown', e => { if (e.key === 'Escape') dispatch({ type: 'cancel' }); });

render();
</script>
</body>
</html>
```

:::

:::details production/booking.js

```js:production/booking.js
// Booking state for one user's session.
//
// Slot:  { id, room, time, status: 'open' | 'booked' | 'mine' }
//        'booked' is taken by someone else, 'mine' is taken by this user.
// State: { slots, phase: 'browsing', notice }
//      | { slots, phase: 'confirming', selectedId }
// notice: null | { kind: 'cancelled' | 'booked' | 'rejected', slotId }
//
// Loaded as a classic <script> in the page (works from file://) and as CommonJS in node.

function initialState(slots) {
  return { slots, phase: 'browsing', notice: null };
}

function findSlot(state, id) {
  return state.slots.find(s => s.id === id);
}

function myBookings(state) {
  return state.slots.filter(s => s.status === 'mine');
}

function reduce(state, action) {
  switch (action.type) {
    case 'select': {
      if (findSlot(state, action.id)?.status !== 'open') return state;
      return { slots: state.slots, phase: 'confirming', selectedId: action.id };
    }
    case 'cancel': {
      if (state.phase !== 'confirming') return state;
      return { slots: state.slots, phase: 'browsing', notice: { kind: 'cancelled', slotId: state.selectedId } };
    }
    case 'confirm': {
      if (state.phase !== 'confirming') return state;
      const id = state.selectedId;
      // Re-read the slot at commit time: it may have been taken while the user was confirming.
      if (findSlot(state, id)?.status !== 'open') {
        return { slots: state.slots, phase: 'browsing', notice: { kind: 'rejected', slotId: id } };
      }
      return {
        slots: state.slots.map(s => (s.id === id ? { ...s, status: 'mine' } : s)),
        phase: 'browsing',
        notice: { kind: 'booked', slotId: id },
      };
    }
    default:
      return state;
  }
}

if (typeof module !== 'undefined') module.exports = { initialState, findSlot, myBookings, reduce };
```

:::

:::details SlotBooking.tla

```text:SlotBooking.tla
---------------------------- MODULE SlotBooking ----------------------------
\* Correct model: two users try to confirm the same slot (cedar-0930).
\* Confirm re-reads the slot's CURRENT status at the moment of commit.
\* Bounded: one slot, Users is a small constant set, each user makes at most
\* one attempt (pc only moves forward), so the state space is finite.
EXTENDS FiniteSets

CONSTANT Users

VARIABLES slot, pc
vars == <<slot, pc>>

\* slot : "open" | "booked"
\* pc[u]: "idle"      - has not started
\*        "viewing"   - saw the slot as open and is on the confirmation screen
\*        "confirmed" - shown "booked by me"
\*        "rejected"  - shown "this slot was already taken"

TypeOK ==
    /\ slot \in {"open", "booked"}
    /\ pc \in [Users -> {"idle", "viewing", "confirmed", "rejected"}]

Init ==
    /\ slot = "open"
    /\ pc = [u \in Users |-> "idle"]

\* A full (booked) slot cannot be selected.
Select(u) ==
    /\ pc[u] = "idle"
    /\ slot = "open"
    /\ pc' = [pc EXCEPT ![u] = "viewing"]
    /\ UNCHANGED slot

\* Selecting a slot that is already booked is not possible, so the user stays idle
\* (modelled by Select being disabled). A user who is on the confirmation screen
\* when the other user commits is handled by Confirm below.

\* Commit step: checks the current slot status.
ConfirmOk(u) ==
    /\ pc[u] = "viewing"
    /\ slot = "open"
    /\ slot' = "booked"
    /\ pc' = [pc EXCEPT ![u] = "confirmed"]

ConfirmRejected(u) ==
    /\ pc[u] = "viewing"
    /\ slot = "booked"
    /\ pc' = [pc EXCEPT ![u] = "rejected"]
    /\ UNCHANGED slot

\* User with no further step: idle users who can no longer select (slot booked)
\* or users that reached a result. Stuttering only in genuine end states.
Done ==
    /\ \A u \in Users : pc[u] \in {"confirmed", "rejected"}
           \/ (pc[u] = "idle" /\ slot = "booked")
    /\ UNCHANGED vars

Next ==
    \/ \E u \in Users : Select(u)
    \/ \E u \in Users : ConfirmOk(u)
    \/ \E u \in Users : ConfirmRejected(u)
    \/ Done

Spec == Init /\ [][Next]_vars

\* Rule: two users never both hold "confirmed" for the same slot.
NoDoubleConfirm ==
    \A u1, u2 \in Users :
        (u1 # u2) => ~(pc[u1] = "confirmed" /\ pc[u2] = "confirmed")

\* Rule: the slot is booked exactly when somebody is confirmed.
BookedIffConfirmed ==
    (slot = "booked") <=> (\E u \in Users : pc[u] = "confirmed")

=============================================================================
```

:::

:::details SlotBooking.cfg

```text:SlotBooking.cfg
SPECIFICATION Spec
CONSTANT Users = {u1, u2}
INVARIANT TypeOK
INVARIANT NoDoubleConfirm
INVARIANT BookedIffConfirmed
```

:::

:::details SlotBookingNoCheck.tla

```text:SlotBookingNoCheck.tla
------------------------- MODULE SlotBookingNoCheck -------------------------
\* Counterexample model: identical to SlotBooking except Confirm does NOT
\* re-check the slot's current status. It trusts what the user saw when they
\* opened the confirmation screen. TLC is expected to find a violation of
\* NoDoubleConfirm (and BookedIffConfirmed is not expected to protect it).
EXTENDS FiniteSets

CONSTANT Users

VARIABLES slot, pc
vars == <<slot, pc>>

TypeOK ==
    /\ slot \in {"open", "booked"}
    /\ pc \in [Users -> {"idle", "viewing", "confirmed", "rejected"}]

Init ==
    /\ slot = "open"
    /\ pc = [u \in Users |-> "idle"]

Select(u) ==
    /\ pc[u] = "idle"
    /\ slot = "open"
    /\ pc' = [pc EXCEPT ![u] = "viewing"]
    /\ UNCHANGED slot

\* BUG: no guard on the current value of slot.
ConfirmNoCheck(u) ==
    /\ pc[u] = "viewing"
    /\ slot' = "booked"
    /\ pc' = [pc EXCEPT ![u] = "confirmed"]

Done ==
    /\ \A u \in Users : pc[u] \in {"confirmed", "rejected"}
           \/ (pc[u] = "idle" /\ slot = "booked")
    /\ UNCHANGED vars

Next ==
    \/ \E u \in Users : Select(u)
    \/ \E u \in Users : ConfirmNoCheck(u)
    \/ Done

Spec == Init /\ [][Next]_vars

NoDoubleConfirm ==
    \A u1, u2 \in Users :
        (u1 # u2) => ~(pc[u1] = "confirmed" /\ pc[u2] = "confirmed")

=============================================================================
```

:::

:::details SlotBookingNoCheck.cfg

```text:SlotBookingNoCheck.cfg
SPECIFICATION Spec
CONSTANT Users = {u1, u2}
INVARIANT TypeOK
INVARIANT NoDoubleConfirm
```

:::

## 第2部の対応項目

[Feature](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-12-feature) · [Prototype](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-17-prototype) · [/architect](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-44-architect) · [/arena](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-45-arena) · [/statechart](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-56-statechart) · [experience-first](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-73-experience-first) · [exhaust-the-design-space](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-74-exhaust-the-design-space) · [model-the-domain](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-76-model-the-domain)
