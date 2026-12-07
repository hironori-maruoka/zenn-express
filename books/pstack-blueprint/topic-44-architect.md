---
title: "スキル 14 /architect ── 構造を設計する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 14 `/architect` |
| 何ができるか | 解く問題の境界、型、状態、不変条件を示し、代替案を比較する。 |
| 使うとき | 実装前に状態や責務の境界を設計し、複数案を条件に照らして比較するとき。 |
| 呼び出し方 | `/pstack:architect` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Architect は名詞では「設計者」、動詞では「構造を設計する」。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/architect/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　会議室予約の状態をどこで管理するか設計する。

**実行する理由**　空き、確認中、予約済みの扱いが画面ごとにずれないよう、実装前に状態更新の責任を決めるためです。

**実務での入力例**

> `/pstack:architect` 会議室予約を作る前に、予約状態の持ち方を決めたいです。
>
> 状態を一か所に置く案と画面ごとに持つ案を、満室や取消も含めて比較してください。
>
> 枠と画面の状態を誰が更新し、二重確定をどこで防ぐか示してください。実装はまだ不要です。

:::details 実演で使った入力（当時の記録）

> /pstack:architect 会議室予約の画面実装の前に、固定版 architect と model-the-domain を実際に読み使ってください。slots.jsonとREADMEが入力です。一つの状態遷移表を置く設計と、各画面にif文を重ねる案を、予約可能・確認中・利用済みの状態とエラー、実動作検証条件に照らして比較し、採用案の境界と不変条件を示してください。この工程は設計のみとし、実装は後で委任します。

:::

### コマンド実行後の流れ

![予約の条件を比べ、判断する場所を一つにした。画面ごとに条件を書く案。一覧・確認・確定が個別に空きを判断。条件が画面ごとにずれるおそれ。採用　状態遷移表を一つ使う。画面は操作を渡し、結果を表示。確定時は遷移表で空きを再確認。](/images/pstack-blueprint/illustrations/topic-44-architect.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　枠と画面の状態を管理する場所を決める"] --> S2["2　後続の実装をブラウザーで操作"]
    S2 --> S3["3　取消と同じ枠の再選択可否を確認"]
```

1. **枠と画面の状態を管理する場所を決める。** Claude Codeが予約枠と利用者の確認状態を分け、状態を一か所で遷移させる設計を選ぶ。
2. **後続の実装をブラウザーで操作。** 設計段階を終え、後続の実装をChromeで操作する。
3. **取消と同じ枠の再選択可否を確認。** 取消で元の枠に戻ることと、確定後の再選択ができないことを確かめる。

### 実行結果

Claude Codeは、画面ごとに条件を重ねる案と、予約ルールを一つの遷移表で表す案を比べました。後者を選んだのは、満室や二重確定を拒否する規則が画面ごとにずれるのを避けるためです。枠が空いているかはストアが管理し、画面は操作を渡して結果を表示します。確認中は枠をロックせず、確定時に空きかを再確認する設計です。

後続のブラウザー検査では、取消時にフォーカスが元の枠に戻り、予約確定後は再選択できないことを確認しました。

**記録から抜粋（必要な項目を表示）**

```text
{"fullDisabled": true, "escapeCancels": true, "focusRestored": true, "bookingCount": 1, "bookedSlotDisabled": true}
```

## 補足

予約枠自体の状態と、利用者が確認画面を開いている状態は別々に変わる。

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
