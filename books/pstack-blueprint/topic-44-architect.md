---
title: "スキル 14 /architect ── 構造を設計する"
---

解く問題の境界、型、状態、不変条件を示し、代替案を比較する。

## 使うとき

利用者の導線から見直す場合は先に Prototype が必要なことがある。

Claude Codeの入口名は `/pstack:architect` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、予約画面の状態をどこで更新するか設計する場面を扱います。

### 操作

1. /pstack:architect に再予約不可と取消後の復帰を制約として渡す。
2. 枠の状態と利用者の確認状態を分ける。
3. reduce(state, action) に更新を集め、画面はイベントだけを渡す。

### 実行結果

取消で元の枠へ戻り、確定後は同じ枠を再選択できなかった。

## この章で追試する

同じフォルダーに保存した production/index.html をChromeで開きます。09:00のCedarが選択できず、09:30のCedarは確認画面へ進めることを確かめます。一度取り消してから選び直し、確定後の予約件数と同じ枠の選択状態を見ます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

Claude Codeに渡す入力例です。

> /pstack:architect を使ってください。目的は「予約画面の状態をどこで更新するか設計する」です。/pstack:architect に再予約不可と取消後の復帰を制約として渡す。入力、判断根拠、確認できた範囲を返してください。

設計の比較では、候補Aを「遷移表に更新を集め、表示はその結果を描くだけ」、候補Bを「一覧・確認・確定で空きを個別に判定」としました。Bでは選択中の枠IDと確認パネルの表示を同期させるため、一箇所の変更で別画面の判定とずれるおそれがあります。Aなら枠の状態と利用者の操作段階を分け、`select`・`cancel`・`confirm` のガードを一箇所に置けます。設計時の出力は `records/design.md` です。実際のブラウザー操作は実装を受け取った後に行いました。

設計案には型付きエラーの種類も挙げました。掲載するブラウザー実装ではそこまで型を追加せず、無効な選択を同じ状態へ戻して抑止しています。この追試で観察できる設計の核は、更新を一箇所へ集めたことと、取消・再予約の振る舞いです。

## 判断の要点

見た目だけでなく、仕様を守る更新責任と検査の置き場所を説明できる構造にする。

## 教材ファイル

:::details records/design.md

```text:records/design.md
## 2案の比較

| 観点 | A: 遷移表1つ | B: 各画面に if を重ねる |
|---|---|---|
| 予約可能 | `(open, select)` の1行で定義 | 一覧、確認、確定で `status==='open'` を別々に判定 |
| 確認中 | セッションの `confirming(slotId)` として明示 | `selectedId` と `confirm-panel.hidden` の2つを同期させる |
| 利用済み・満室 | `booked` に `select` / `confirm` は不可。理由は型付きエラー | 画面ごとにガード文言がばらつく |
| エラー | `SLOT_FULL`、`SLOT_TAKEN`、`NOT_CONFIRMING`、`ALREADY_BOOKED`、`UNKNOWN_SLOT` を一元定義 | 画面ごとに文言と挙動が違う |
| 実動作検証 | 状態×イベントの全マスを列挙でき、UI は表の結果を描くだけ | 画面×経路の組合せを手で探すことになる |
| 変更時の影響 | 行の追加で済む | 新しい分岐が全画面に波及する |

**B の実例:** `scratch/A` は `slotState()` を `render`、`select`、`confirmBooking` が個別に判定しています。`scratch/B` も `select`、`confirm`、`render` に同じガードを持っています。同じ規則が3か所にあり、片方だけ直すとずれます。`principle-model-the-domain` の「分岐が1本増える」という兆候に当たります。

**採用: A。** 状態は「枠の権威状態」と「セッションの流れ」の2つで、それぞれ所有者を1つにします。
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

[機能スキル「/architect」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/architect/SKILL.md)
