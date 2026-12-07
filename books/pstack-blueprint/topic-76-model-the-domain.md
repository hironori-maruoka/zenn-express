---
title: "原則 11 model-the-domain ── 業務上の状態をモデルにする"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 11 model-the-domain |
| 何ができるか | 予約や取消といった状態・操作を一か所で表し、画面ごとに条件を重ねない。 |
| 使うとき | 業務の状態・操作・制約を整理し、実装の責務や遷移として表すとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Domain は業務上の対象領域。Model the Domain は予約枠や利用者の状態を構造で表すという意味です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-model-the-domain/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　画面とは別に会議室予約の状態と操作を定義する。

**実行する理由**　同じ予約ルールを複数画面に書かず、どこで空き枠の選択や確定を認めるかをそろえるためです。

**実務での入力例**

> `/pstack:architect` 予約画面を作る前に、枠の空き・予約済みと、利用者の確認中をどう持つか決めたいです。
>
> 選択、取消、確定でどう遷移するか表にし、二重確定を防ぐ条件と状態の持ち主を示してください。

:::details 実演で使った入力（当時の記録）

> /pstack:architect 会議室予約の画面実装の前に、固定版 architect と model-the-domain を実際に読み使ってください。slots.jsonとREADMEが入力です。一つの状態遷移表を置く設計と、各画面にif文を重ねる案を、予約可能・確認中・利用済みの状態とエラー、実動作検証条件に照らして比較し、採用案の境界と不変条件を示してください。この工程は設計のみとし、実装は後で委任します。

:::

### コマンド実行後の流れ

![予約枠の状態と、確認画面の状態を分ける。予約枠。選んだだけなら空きのまま。確定した枠は再選択できない。利用者。一覧 → 確認中 → 確定。取消なら一覧に戻る。](/images/pstack-blueprint/illustrations/topic-76-model-the-domain.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　枠と確認中を別々の状態にする"] --> S2["2　設計後の画面で選択・取消を試す"]
    S2 --> S3["3　確定済み枠の再選択を拒否"]
```

1. **枠と確認中を別々の状態にする。** Claude Codeが予約枠と利用者の確認状態を分け、状態を一か所で遷移させる設計を選ぶ。
2. **設計後の画面で選択・取消を試す。** 設計段階を終え、後続の実装をChromeで操作する。
3. **確定済み枠の再選択を拒否。** 取消で元の枠に戻ることと、確定後の再選択ができないことを確かめる。

### 実行結果

対話で作った遷移表は、枠の状態と利用者の操作の状態を分けました。選択すると、枠は空いたまま利用者が確認中になります。取消では枠を変えず一覧に戻ります。確定時は改めて空きかを調べ、まだ空いていればその枠を予約済みにします。この分け方なら、確認画面を見ているだけでは枠を確保しないと判断できます。

後続のブラウザー検査では、取消で元の枠に戻り、確定した枠を選び直せないことを確認しました。

**記録から抜粋（必要な項目を表示）**

```text
{"fullDisabled": true, "escapeCancels": true, "focusRestored": true, "bookingCount": 1, "bookedSlotDisabled": true}
```

## 補足

空き・満室・予約済みは枠の状態、一覧・確認中は画面側の状態。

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
