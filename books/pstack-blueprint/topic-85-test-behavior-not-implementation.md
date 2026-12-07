---
title: "原則 20 test-behavior-not-implementation ── 振る舞いをテストする"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 20 test-behavior-not-implementation |
| 何ができるか | 利用者が観察できる契約で合否を決め、内部実装の入れ替えで結果が崩れないようにする。 |
| 使うとき | 内部構造を変えても、利用者向けの契約を同じテストで確かめたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Behavior は「外から観察できる振る舞い」、implementation は「内部の実装」。テストが何を契約として守るかを表す名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　受信箱へ届く結果から通知の重複防止をテストする。

**実行する理由**　内部の配列や関数名を変えても、利用者が見える振る舞いをテストで守り続けるためです。

**実務での入力例**

> `/pstack:poteto-mode` 通知の重複を防ぐ回帰テストを作ってください。
>
> 内部のデータ構造には依存せず、同じIDを再送したあとの受信箱の件数で合否を判断してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 教材の通知ボックスで応答直前の障害の後、同一IDで再送すると通知が二重になります。固定版 bug-fix、tdd、laziness-protocol、make-operations-idempotent、test-behavior-not-implementation、fix-root-causes、prove-it-works の定義を実際に読んでください。node --test が失敗した理由を確かめてから最小修正し、再実行と元の公開インターフェイスで受理件数と受信件数を確認してください。外部送信・push・PRは不要です。

:::

### コマンド実行後の流れ

![実装の中身より、利用者が見る通知を検査する。公開の送信操作。同じIDを再送。公開の受信箱。件数が2件から1件へ。別パターンも検査。別ID・別宛先は届く。](/images/pstack-blueprint/illustrations/topic-85-test-behavior-not-implementation.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　公開の送信と受信箱を使う"] --> S2["2　同じIDを再送して件数を比較"]
    S2 --> S3["3　別IDと別宛先の正しい通知も確認"]
```

1. **公開の送信と受信箱を使う。** 重複判定用の内部変数には触れずpostとmessagesを使う。
2. **同じIDを再送して件数を比較。** 同じIDを再送し、受信箱の件数と内容を比べる。
3. **別IDと別宛先の正しい通知も確認。** 異なるIDと宛先の検査で正当な通知も残ることを確かめる。

### 実行結果

最初の `/pstack:poteto-mode` の実行では、同じIDを再送すると受信箱が2件になる失敗を確認しました。修正後は1件になり、当時のテストは2件合格しました。後続の教材検査では宛先の違う通知も含めて4件合格しました。

**当時の応答と後続の検査ログ（抜粋）**

```text
- **修正前:** 再現テストは `received` に `evt-1` が2件入り、失敗しました。
- **修正後:** `node --test` は2件とも通りました。

後続の教材検査
✔ same-id retry after a failure before the response yields one message (0.9564ms)
ℹ pass 4
ℹ fail 0
```

## 補足

`post` で送信し、`messages` で受信箱を確認する。内部の配列の持ち方は判定条件に含めない。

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
