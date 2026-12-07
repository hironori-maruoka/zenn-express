---
title: "原則 20 test-behavior-not-implementation ── 振る舞いをテストする"
---

利用者が観察できる契約で合否を決め、内部実装の入れ替えで結果が崩れないようにする。

## 使うとき

症状を出す最小の公開入力を選ぶ。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、通知の重複防止を、内部データ構造に依存しないテストで守る場面を扱います。

### 操作

1. 重複判定用の内部変数には触れずpostとmessagesを使う。
2. 同じIDを再送し、受信箱の件数と内容を比べる。
3. 異なるIDと宛先の検査で正当な通知も残ることを確かめる。

### 実行結果

同じIDは1件のまま、違うIDや宛先には必要な通知が保存された。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node --test notify.test.mjs
```

## 判断の要点

内部の辞書や呼び出し回数を固定しなくても、利用者が依存する振る舞いは固定できる。

## 教材ファイル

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

[原則「test-behavior-not-implementation」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-test-behavior-not-implementation/SKILL.md)
