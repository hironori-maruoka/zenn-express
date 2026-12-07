---
title: "原則 01 laziness-protocol ── 最小の手当てを選ぶ"
---

重複や中間状態を減らし、症状を覆う追加処理より原因を狭く直す案を優先する。

## 使うとき

必要な検証を削る根拠にはしない。

この原則が関係する判断で定義を参照し、候補と採用理由を記録します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、再送を直すのに、既存の受信箱を作り直す必要があるか探る場面を扱います。

### 操作

1. 同一IDの重複が起きる最小の入力を作る。
2. 既存の受信箱が公開するAPIを保ち、保存する境界だけで再送を判定する。
3. 同じテストと別IDのケースを検査する。

### 実行結果

同じIDは1件、別IDは2件。受信箱の既存の利用形態は維持できた。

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

変更を小さく保つ基準は行数ではなく、原因が解消され他の利用形態まで壊さないこと。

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

[原則「laziness-protocol」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-laziness-protocol/SKILL.md)
