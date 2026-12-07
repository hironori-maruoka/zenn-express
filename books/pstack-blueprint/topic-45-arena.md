---
title: "スキル 15 /arena ── 並行案を比較する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 15 `/arena` |
| 何ができるか | 候補に同じ依頼を送り、出力を分け、同じ尺度で採点して採用案を合成する。 |
| 使うとき | 同じ目的に対する複数の候補を作り、共通の評価条件で選ぶとき。 |
| 呼び出し方 | `/pstack:arena` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Arena は競技場。複数の候補を共通の評価基準で比べる手順を表す名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena/SKILL.md) |

## 実演

### 実行環境

候補作りとは別のCodexセッションで、作成条件を伏せて採点。

### コマンドの概要と意図

**コマンド概要**　同じ予約条件から独立した操作案を作る。

**実行する理由**　一つの案に早く寄せると見落とす操作の候補を増やし、後から同じ基準で比較するためです。

**実務での入力例**

> `/pstack:arena` 09:30のCedarを予約する画面を、独立した担当に試作してもらいたいです。
>
> 同じ入力と条件を渡し、案同士を見せずに触れるHTMLを作ってください。
>
> 採用はブラウザーで操作を比べてから決めます。

:::details 実演で使った入力（当時の記録）

**入力 1**

> /pstack:arena 初めて使う人が会議室の空き枠を見つけて09:30のCedarを予約できる操作を比較してください。README.mdとslots.jsonを共通入力にします。固定版 Prototype、arena、experience-first、exhaust-the-design-space の定義を実際に読んで使ってください。二つのAgentに同じ依頼で独立した操作可能HTMLを作らせ、scratch/A と scratch/B に分け、各index.htmlを確認してください。候補に他案と採点結果は渡さないでください。採点は後で別プロセスで実ブラウザーを操作して行うので、採用と本実装はここで止めてください。

**入力 2**

> /pstack:poteto-mode 初回に二人の候補が同じ表形式へ収束しました。固定版 Prototype と exhaust-the-design-space と experience-first の定義を読み直し、同じREADMEとslots.jsonの目的を保って、利用者が時刻を先に選び空室を絞れるリスト形式の別案を scratch/C/index.html として実際に作ってください。A/Bは変更せず、二重確定できないこと等の同じ要件を満たしてください。新しい案を選んだとはまだ扱いません。

:::

### コマンド実行後の流れ

![候補の作り手を伏せ、同じ予約操作で比べる。候補A。8点。09:30の確定に2操作。候補B。6点。09:30の確定に2操作。候補C。6点。09:30の確定に3操作。](/images/pstack-blueprint/illustrations/topic-45-arena.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　同じ題材で独立候補A・Bと別案C"] --> S2["2　条件を伏せて別のCodexが採点"]
    S2 --> S3["3　実際の操作回数と採用理由を照合"]
```

1. **同じ題材で独立候補A・Bと別案C。** /pstack:arena でA・Bに同じ依頼を渡し、別構造の候補Cを追加する。
2. **条件を伏せて別のCodexが採点。** 作成条件を伏せた候補を、別セッションのCodexに採点させる。
3. **実際の操作回数と採用理由を照合。** 操作回数の実測を採点と照合して採用理由を残す。

### 実行結果

別セッションのCodexによる採点は8・6・6。Claude Codeアダプターでは利用できない別ベンダーのモデル指定を省略するため、同じ審査環境を使う場合はCodexの別セッションが必要です。09:30のCedarの確定は2・2・3操作。Cには別構造の条件を付けた。

![比較で採用した部屋×時刻の案](/images/pstack-blueprint/ch91/A.png)

**既存の実行ログ（抜粋）**

```text
| A | 2 | 2 | 2 | 2 | 8 |
| B | 2 | 2 | 2 | 0 | 6 |
| C | 1 | 1 | 2 | 2 | 6 |
```

## 補足

最初の同条件の2案に、時刻フィルターを備えた3案目を追加した。

:::details judge/score.md

```text:judge/score.md
# 匿名候補の独立採点

対象は候補名 A、B、C のHTML、初期と確認のキャプチャ、同じブラウザー操作の結果。Claude Codeの候補作成履歴を渡さず、別セッションのCodexが審査した。候補のファイルは編集していない。

| 候補 | 操作数の得点 | 満室の表示・選択不可 | 取消とフォーカス復帰 | 日本語の案内と状態 | 合計 |
|---|---:|---:|---:|---:|---:|
| A | 2 | 2 | 2 | 2 | 8 |
| B | 2 | 2 | 2 | 0 | 6 |
| C | 1 | 1 | 2 | 2 | 6 |

操作は2回以下を2点、3回を1点。満室は初期表示で認識できて無効なら2点、フィルターを解除してからなら1点。取消と復帰は各1点。日本語の案内と状態も各1点。欠ける項目は0点。

採用はA。初期表から空きと満室を日本語で確認でき、予約まで2操作。Bの確認欄にはEscで戻れる案内があり、Aに既存のEsc操作を見つけやすくするため案内を取り込む。Cは時刻選択が一手増え、満室を見るには解除が必要。
```

:::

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
