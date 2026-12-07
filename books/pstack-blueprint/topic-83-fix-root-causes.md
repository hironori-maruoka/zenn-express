---
title: "原則 18 fix-root-causes ── 最初の誤りに手を入れる"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 18 fix-root-causes |
| 何ができるか | 症状の末端を覆う前に、どこで不正な状態が初めて作られたかを確かめる。 |
| 使うとき | 表面のエラーを消しても、原因となる状態や最初の契約違反が残るとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Root cause は「根本原因」。最初に約束が破れる箇所までたどる考え方です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-fix-root-causes/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　二重通知の原因を、再送から受信箱への保存まで追う。

**実行する理由**　画面で重複を隠しても、実際の保存件数や別の受信経路で不具合が残るためです。

**実務での入力例**

> `/pstack:poteto-mode` 応答が途切れたあとに通知を再送すると、受信箱が二重になります。
>
> どの段階で重複が入るかを確かめ、その処理を直してください。
>
> 同じ再送条件で修正の前後を比べてください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 教材の通知ボックスで応答直前の障害の後、同一IDで再送すると通知が二重になります。固定版 bug-fix、tdd、laziness-protocol、make-operations-idempotent、test-behavior-not-implementation、fix-root-causes、prove-it-works の定義を実際に読んでください。node --test が失敗した理由を確かめてから最小修正し、再実行と元の公開インターフェイスで受理件数と受信件数を確認してください。外部送信・push・PRは不要です。

:::

### コマンド実行後の流れ

![表面の応答より先に、最初に壊れた場所を探す。応答の失敗を再現。保存後に失敗した通知。原因の境界。保存済み通知が再送で重複。保存を直す。同じ再送で受信箱1件。](/images/pstack-blueprint/illustrations/topic-83-fix-root-causes.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　応答失敗より先に保存済みかを追う"] --> S2["2　表示の文言と保存処理の修正案を比べる"]
    S2 --> S3["3　保存処理を直し同じ再送を検査"]
```

1. **応答失敗より先に保存済みかを追う。** 応答失敗の前に、受信箱への書き込みが済んでいることを確認する。
2. **表示の文言と保存処理の修正案を比べる。** 応答の文言を変える案と、保存時にIDを識別する案を比べる。
3. **保存処理を直し同じ再送を検査。** 書き込み境界を修正し、同一IDの再送を検査する。

### 実行結果

最初の `/pstack:poteto-mode` の実行では、同じIDを再送すると受信箱が2件になる失敗を確認しました。修正後は1件になり、当時のテストは2件合格しました。後続の教材検査ではテスト4件も合格しました。

**当時の応答と後続の検査ログ（抜粋）**

```text
- **修正前:** 再現テストは `received` に `evt-1` が2件入り、失敗しました。
- **修正後:** `node --test` は2件とも通りました。

後続の教材検査
✔ same-id retry after a failure before the response yields one message (1.2003ms)
ℹ pass 4
ℹ fail 0
```

## 補足

一度目の保存がすでに済んでいるため、応答失敗後に同じイベントを再保存すると重複する。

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
