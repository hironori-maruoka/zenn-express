---
title: "原則 17 prove-it-works ── 実物で動作を証明する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 17 prove-it-works |
| 何ができるか | 利用者と同じ入口で操作し、期待した結果がその場で観察できることを記録する。 |
| 使うとき | 実装や自己報告だけでは動作の証拠が足りず、利用者が見る結果を実物で確かめるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Prove It Works は「動くことを示す」。ここでの証拠は利用者が実際に観察できる挙動です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-prove-it-works/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　修正した通知を実際の受け取り方で確認する。

**実行する理由**　テストの合格だけでなく、送信の再試行から受信箱まで、利用者が見る振る舞いを確かめるためです。

**実務での入力例**

> `/pstack:poteto-mode` 通知の二重配信を直したので、元の送信経路で確かめたいです。
>
> 保存後に応答を失う状況を作って同じIDを再送し、受理と受信箱の件数を報告してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 教材の通知ボックスで応答直前の障害の後、同一IDで再送すると通知が二重になります。固定版 bug-fix、tdd、laziness-protocol、make-operations-idempotent、test-behavior-not-implementation、fix-root-causes、prove-it-works の定義を実際に読んでください。node --test が失敗した理由を確かめてから最小修正し、再実行と元の公開インターフェイスで受理件数と受信件数を確認してください。外部送信・push・PRは不要です。

:::

### コマンド実行後の流れ

![同じ操作を当て、受信箱の結果を証拠にする。不正な版。同じ通知が受信箱に2件。共通の公開操作。障害後に同じIDを再送。正しい版。受信箱1件。別宛先も検査。](/images/pstack-blueprint/illustrations/topic-82-prove-it-works.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　公開APIで保存後の失敗と再送を起こす"] --> S2["2　受信箱の件数・ID・宛先を観測"]
    S2 --> S3["3　不正な版と正しい版に同じ検査"]
```

1. **公開APIで保存後の失敗と再送を起こす。** 内部のフラグの代わりに、公開APIで送信・再送を起こす。
2. **受信箱の件数・ID・宛先を観測。** 教材の受信箱から通知を読み、件数・ID・宛先を検査する。
3. **不正な版と正しい版に同じ検査。** 同じ手順を不正な実装と正しい実装に適用する。

### 実行結果

最初の `/pstack:poteto-mode` の実行では、同じIDを再送すると受信箱が2件になる失敗を確認しました。修正後は1件になり、当時のテストは2件合格しました。後続の教材検査では宛先の違う通知も含めて4件合格しました。

**当時の応答と後続の検査ログ（抜粋）**

```text
- **修正前:** 再現テストは `received` に `evt-1` が2件入り、失敗しました。
- **修正後:** `node --test` は2件とも通りました。

後続の教材検査
✔ same-id retry after a failure before the response yields one message (0.9289ms)
ℹ pass 4
ℹ fail 0
```

## 補足

保存後に応答が失敗する条件を公開APIで作り、呼び出し側が読める受信箱を検査した。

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
