---
title: "原則 01 laziness-protocol ── 最小の手当てを選ぶ"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 01 laziness-protocol |
| 何ができるか | 重複や中間状態を減らし、症状を覆う追加処理より原因を狭く直す案を優先する。 |
| 使うとき | 修正案が似た処理や分岐を増やし始めたときに、より小さく原因へ届く変更を探す。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Laziness は「怠けること」。ここでは不要な設計や変更を増やさないための規則を表しています。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-laziness-protocol/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　通知の重複を防ぐ最小限の変更を探す。

**実行する理由**　既存の受信箱を作り直す規模の変更が必要か、いまの保存処理を使って再送の要件を満たせるか判断するためです。

**実務での入力例**

> `/pstack:poteto-mode` 同じIDの再送で通知が二重になります。
>
> 今の受信箱と公開インターフェイスを使ったまま直せるか調べてください。
>
> 最小限の修正を入れ、同じ再送のテストを通してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 教材の通知ボックスで応答直前の障害の後、同一IDで再送すると通知が二重になります。固定版 bug-fix、tdd、laziness-protocol、make-operations-idempotent、test-behavior-not-implementation、fix-root-causes、prove-it-works の定義を実際に読んでください。node --test が失敗した理由を確かめてから最小修正し、再実行と元の公開インターフェイスで受理件数と受信件数を確認してください。外部送信・push・PRは不要です。

:::

### コマンド実行後の流れ

![公開の操作を保ち、重複する保存だけを直す。最小の再現。同じIDが2件入る。変更する場所。保存の重複判定だけ直す。検査。同じIDは1件、別IDも扱える。](/images/pstack-blueprint/illustrations/topic-66-laziness-protocol.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　同一IDで重複する最小例を作る"] --> S2["2　公開APIを保ち保存境界だけ変更"]
    S2 --> S3["3　同一IDと別IDを続けて検査"]
```

1. **同一IDで重複する最小例を作る。** 同一IDの重複が起きる最小の入力を作る。
2. **公開APIを保ち保存境界だけ変更。** 既存の受信箱が公開するAPIを保ち、保存する境界だけで再送を判定する。
3. **同一IDと別IDを続けて検査。** 同じテストと別IDのケースを検査する。

### 実行結果

最初の `/pstack:poteto-mode` の実行では、同じIDを再送すると受信箱が2件になる失敗を確認しました。修正後は1件になり、当時のテストは2件合格しました。後続の教材検査ではテスト4件も合格しました。

**当時の応答と後続の検査ログ（抜粋）**

```text
- **修正前:** 再現テストは `received` に `evt-1` が2件入り、失敗しました。
- **修正後:** `node --test` は2件とも通りました。

後続の教材検査
✔ same-id retry after a failure before the response yields one message (1.0262ms)
ℹ pass 4
ℹ fail 0
```

## 補足

教材の公開契約は同じIDの再送が重複しないこと。違うIDの通知は引き続き保存する。

:::details notify.mjs

```js:notify.mjs
export function createInbox() {
  const received = [];
  const accepts = [];
  const sameRecipient = (entry, recipient) => recipient === undefined || entry.recipient === recipient;
  return {
    post(event, { failAfterWrite = false } = {}) {
      const { recipient } = event;
      if (recipient !== undefined && (typeof recipient !== "string" || recipient.trim() === "")) {
        throw new TypeError("recipient must be a non-empty string");
      }
      if (!accepts.some((a) => a.id === event.id && a.recipient === recipient)) {
        accepts.push({ id: event.id, recipient });
        received.push({ ...event });
      }
      if (failAfterWrite) throw new Error("response unavailable");
      return { accepted: true };
    },
    messages: ({ recipient } = {}) => received.filter((m) => sameRecipient(m, recipient)).map((m) => ({ ...m })),
    accepts: ({ recipient } = {}) => accepts.filter((a) => sameRecipient(a, recipient)).map((a) => a.id),
  };
}
```

:::

:::details notify.test.mjs

```js:notify.test.mjs
import test from "node:test";
import assert from "node:assert/strict";
import { createInbox } from "./notify.mjs";

test("same-id retry after a failure before the response yields one message", () => {
  const inbox = createInbox();
  const event = { id: "evt-1", body: "hello" };
  assert.throws(() => inbox.post(event, { failAfterWrite: true }));
  assert.deepEqual(inbox.post(event), { accepted: true });
  assert.deepEqual(inbox.messages(), [{ id: "evt-1", body: "hello" }]);
  assert.deepEqual(inbox.accepts(), ["evt-1"]);
});

test("same id to different recipients is kept per recipient; retry per recipient dedupes", () => {
  const inbox = createInbox();
  const a = { id: "e", recipient: "alice" };
  assert.throws(() => inbox.post(a, { failAfterWrite: true }));
  inbox.post(a);
  inbox.post({ id: "e", recipient: "bob" });
  assert.equal(inbox.messages().length, 2);
  assert.deepEqual(inbox.messages({ recipient: "alice" }), [a]);
  assert.deepEqual(inbox.accepts({ recipient: "bob" }), ["e"]);
});

test("invalid recipient is rejected and nothing is stored", () => {
  const inbox = createInbox();
  for (const bad of ["", "  ", 1, null]) {
    assert.throws(() => inbox.post({ id: "x", recipient: bad }), TypeError);
  }
  assert.deepEqual(inbox.messages(), []);
  assert.deepEqual(inbox.accepts(), []);
});

test("different ids are both kept", () => {
  const inbox = createInbox();
  inbox.post({ id: "a" });
  inbox.post({ id: "b" });
  assert.deepEqual(inbox.messages().map((m) => m.id), ["a", "b"]);
});
```

:::

:::details before/notify.mjs

```js:before/notify.mjs
export function createInbox() {
  const received = [];
  const accepts = [];
  return {
    post(event, { failAfterWrite = false } = {}) {
      accepts.push(event.id);
      received.push({ ...event });
      if (failAfterWrite) throw new Error("response unavailable");
      return { accepted: true };
    },
    messages: () => [...received],
    accepts: () => [...accepts],
  };
}
```

:::
