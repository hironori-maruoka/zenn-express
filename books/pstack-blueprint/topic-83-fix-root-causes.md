---
title: "原則 18 fix-root-causes ── 最初の誤りに手を入れる"
---

症状の末端を覆う前に、どこで不正な状態が初めて作られたかを確かめる。

## 使うとき

原因の仮説と実行して再現した事実を分ける。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、再送通知の重複を、最初に違反が起こる箇所で直す場面を扱います。

### 操作

1. 応答失敗の前に、受信箱への書き込みが済んでいることを確認する。
2. 応答の文言を変える案と、保存時にIDを識別する案を比べる。
3. 書き込み境界を修正し、同一IDの再送を検査する。

### 実行結果

保存時の修正後は同じIDで1件に収束した。異なるIDは別の通知として残る。

## この章で追試する

使い捨ての新しい作業場所にファイルを保存します。最初の Node 実行では旧版のコピーに回帰テストを当てます。失敗を観察した後、次の Node 実行では修正版に同じテストを当てます。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
mkdir before-run
cp before/notify.mjs before-run/notify.mjs
cp notify.test.mjs before-run/notify.test.mjs
node --test --test-name-pattern='same-id retry after a failure' before-run/notify.test.mjs
node --test notify.test.mjs
```

## 判断の要点

失敗が見える箇所と、状態が初めて壊れた箇所が違うときは状態を作る方を直す。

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

[原則「fix-root-causes」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-fix-root-causes/SKILL.md)
