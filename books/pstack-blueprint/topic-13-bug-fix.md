---
title: "プレイブック 05 Bug fix ── 不具合修正"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 05 Bug fix |
| 何ができるか | 症状を再現し、最初に状態が誤る箇所を特定し、範囲を絞って修正する。修正前後に同じ入口を使う。 |
| 使うとき | 今ある仕様と実際の振る舞いが食い違い、原因の特定から修正まで進めるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Bug fix は「不具合の修正」。再現、修正、再検査を扱う名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/bug-fix.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　同じIDの再送で通知が二重になる不具合を修正する。

**実行する理由**　障害後の再送をテストで再現し、修正前後で受信側の結果が変わったことを確かめるためです。

**実務での入力例**

> `/pstack:poteto-mode` 通知の保存直後に応答が途切れると、再送で同じ通知が二重に届きます。
>
> 同じIDを再送しても受信箱に1件だけ残るように直してください。
>
> 修正前の失敗と修正後の合格を、公開インターフェイスで確認してください。

:::details 実演で使った入力（当時の記録）

> /pstack:poteto-mode 教材の通知ボックスで応答直前の障害の後、同一IDで再送すると通知が二重になります。固定版 bug-fix、tdd、laziness-protocol、make-operations-idempotent、test-behavior-not-implementation、fix-root-causes、prove-it-works の定義を実際に読んでください。node --test が失敗した理由を確かめてから最小修正し、再実行と元の公開インターフェイスで受理件数と受信件数を確認してください。外部送信・push・PRは不要です。

:::

### コマンド実行後の流れ

![通知を保存した直後に応答が失敗したら。修正前。evt-1を再送すると2件届く。直した場所。保存時に同じIDの重複を防ぐ。修正後。同じ再送でも1件。](/images/pstack-blueprint/illustrations/topic-13-bug-fix.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　保存後の応答失敗と再送を再現"] --> S2["2　修正前に通知の重複を検出"]
    S2 --> S3["3　保存時の判定を直して再検査"]
```

1. **保存後の応答失敗と再送を再現。** 同じIDで保存直後の失敗と再送を起こす。
2. **修正前に通知の重複を検出。** 受信箱が1件になるべき同じテストを旧版で実行する。
3. **保存時の判定を直して再検査。** 保存済みIDを識別する修正を入れ、現行headでもう一度同じ検査をする。

### 実行結果

最初の `/pstack:poteto-mode` の実行では、同じIDを再送すると受信箱が2件になる失敗を確認しました。修正後は1件になり、当時のテストは2件合格しました。後続の教材検査ではテスト4件も合格しました。教材PR #7 の現行headでもCIが通りました。

**当時の応答と後続の検査ログ（抜粋）**

```text
- **修正前:** 再現テストは `received` に `evt-1` が2件入り、失敗しました。
- **修正後:** `node --test` は2件とも通りました。

後続の教材検査
✔ same-id retry after a failure before the response yields one message (1.0825ms)
ℹ pass 4
ℹ fail 0
```

## 補足

受信箱に保存した後で応答だけが途切れる状況を再現した。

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
