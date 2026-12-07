---
title: "スキル 27 /create-verification-skill ── 実動作の検証手順を作る"
---

利用者が使う入口、期待結果、実行に必要な工具をスキルにまとめ、実際に通す。

## 使うとき

既存手順を新しい仕様に追従させるときは /maintain-verification-skill。

Claude Codeの入口名は `/pstack:create-verification-skill` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、通知の実動作を、次の保守担当も確認できる検査スキルにする場面を扱います。

### 操作

1. 対象を公開APIの受信箱に限定して SKILL.md に起動・doctor・driveを書く。
2. 失敗した送信の再送をdriveで起こす。
3. 受信箱と受理件数を1件と照合し、JSONの証拠を保存する。

### 実行結果

doctorで起動条件を確認し、driveでは同じIDの後に1件、異なるIDを送ると2件を確認できた。

## この章で追試する

末尾の教材ファイルを見出しの相対パスで新しい作業フォルダーへ保存します。

```bash
node verify-skill/doctor.mjs
node verify-skill/drive.mjs
```

## 判断の要点

プロセス起動できたという判定だけでは、利用者の操作まで通ったことにはならない。

## 教材ファイル

:::details verify-skill/MAINTENANCE.md

```text:verify-skill/MAINTENANCE.md
# 通知検査の保守

1. 製品仕様と対象コミットを控え、変更した受信箱APIを公開インターフェースから操作する。
2. 既存の再送検査と、宛先を変えた場合の受信結果を別々に確認する。
3. 別の作業コピーで、旧検査が通る例でも新検査が不正な受信結果を検出することを確かめる。
4. 教材のルートで `node verify-skill/doctor.mjs`、`node verify-skill/drive.mjs`、`node --test` を実行し、変更後の受信箱の出力を保存する。

独立した保守の再実行と変更PRの状態は章本文を参照してください。
```

:::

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

:::details verify-skill/doctor.mjs

```js:verify-skill/doctor.mjs
import { createInbox } from "../notify.mjs";

const inbox = createInbox();
for (const name of ["post", "messages", "accepts"]) {
  if (typeof inbox[name] !== "function") {
    console.error("doctor: missing " + name);
    process.exit(1);
  }
}
try {
  inbox.post({ id: "doctor", recipient: "" });
  console.error("doctor: empty recipient was accepted");
  process.exit(1);
} catch (e) {
  if (!(e instanceof TypeError)) {
    console.error("doctor: unexpected error " + e.message);
    process.exit(1);
  }
}
console.log("doctor ok node=" + process.version);
```

:::

:::details verify-skill/drive.mjs

```js:verify-skill/drive.mjs
import { createInbox } from "../notify.mjs";
import { mkdirSync, writeFileSync } from "node:fs";
import { fileURLToPath } from "node:url";
import assert from "node:assert/strict";

const dir = process.argv[2] ?? fileURLToPath(new URL("./evidence/", import.meta.url));
mkdirSync(dir, { recursive: true });

const log = [];

// Part A: original contract, no recipient (must keep working unchanged).
const inbox = createInbox();
const event = { id: "evt-1", body: "hello" };

let threw = null;
try {
  inbox.post(event, { failAfterWrite: true });
} catch (e) {
  threw = e.message;
}
log.push({ step: "post with failure", threw });
assert.equal(threw, "response unavailable");

const retry = inbox.post(event);
log.push({ step: "retry same id", result: retry });
assert.deepEqual(retry, { accepted: true });

const messages = inbox.messages();
const accepts = inbox.accepts();
log.push({ step: "after retry", messageCount: messages.length, accepts });
assert.equal(messages.length, 1);
assert.deepEqual(accepts, ["evt-1"]);

inbox.post({ id: "evt-2", body: "other" });
const ids = inbox.messages().map((m) => m.id);
log.push({ step: "different id", ids });
assert.deepEqual(ids, ["evt-1", "evt-2"]);

// Part B: recipient. Inspect the actual stored notifications, not only counts.
const r = createInbox();
const toAlice = { id: "evt-9", body: "hi", recipient: "alice" };
assert.throws(() => r.post(toAlice, { failAfterWrite: true }), /response unavailable/);
assert.deepEqual(r.post(toAlice), { accepted: true });
const aliceOnly = r.messages({ recipient: "alice" });
log.push({ step: "recipient retry same id", aliceMessages: aliceOnly });
assert.deepEqual(aliceOnly, [toAlice]);

r.post({ id: "evt-9", body: "hi", recipient: "bob" });
const bobOnly = r.messages({ recipient: "bob" });
log.push({
  step: "same id, other recipient",
  bobMessages: bobOnly,
  aliceCount: r.messages({ recipient: "alice" }).length,
  total: r.messages().length,
});
assert.deepEqual(bobOnly, [{ id: "evt-9", body: "hi", recipient: "bob" }]);
assert.equal(r.messages({ recipient: "alice" }).length, 1);
assert.equal(r.messages().length, 2);
assert.deepEqual(r.accepts({ recipient: "bob" }), ["evt-9"]);

const before = r.messages().length;
const rejected = [];
for (const bad of ["", "   ", 42, null]) {
  let err = null;
  try {
    r.post({ id: "evt-bad", body: "x", recipient: bad });
  } catch (e) {
    err = e.message;
  }
  rejected.push({ recipient: bad, err });
  assert.equal(err, "recipient must be a non-empty string");
}
log.push({ step: "invalid recipient rejected without storing", rejected, unchanged: r.messages().length === before });
assert.equal(r.messages().length, before);
assert.ok(!r.accepts().includes("evt-bad"));

const out = JSON.stringify({ ok: true, log }, null, 2);
writeFileSync(dir + "/drive-result.json", out);
console.log(out);
```

:::

:::details verify-skill/SKILL.md

```markdown:verify-skill/SKILL.md
---
name: verify-notify
description: Verify the notify.mjs retry lab (in-memory inbox library). Use to prove that a same-id retry after a failure before the response is accepted and yields exactly one received message.
---

# verify-notify

Surface: library only (`createInbox` in `../notify.mjs`). No server, no real sending. Everything runs in one short-lived `node` process, so nothing stays alive and each run is isolated.

## Launch
Requires Node with ESM support. No build, no install, no seed data (the inbox starts empty).
Ready means `node --version` prints and `../notify.mjs` exports `createInbox` (the Doctor checks this).

## Doctor
`node verify-skill/doctor.mjs` (read-only). Exit 0 means node runs, `createInbox` exposes `post`, `messages`, `accepts`, and an invalid `recipient` is rejected. A doctor pass says nothing about retry or per-recipient behaviour; that is the Drive's job.

## Drive
`node verify-skill/drive.mjs [evidence-dir]` (default `verify-skill/evidence`).
It uses only the public interface, in this order:
1. `post(event, {failAfterWrite: true})` must throw "response unavailable".
2. `post(event)` with the same id must return `{accepted: true}`.
3. `messages()` and `accepts()` must show exactly one message and one accepted id.
4. A second, different id must give two messages.
5. Recipient: a failed post then retry to `recipient: "alice"` stores exactly the posted event; `messages({recipient: "alice"})` is compared to it.
6. The same id to `recipient: "bob"` is a separate message (total 2, alice still 1).
7. Recipients `""`, `"   "`, `42`, `null` must throw `recipient must be a non-empty string` and leave `messages()` and `accepts()` unchanged.
Exit 0 only when every check holds. It writes `drive-result.json` to the evidence dir.
Steps 1-4 omit `recipient` on purpose: they prove the original interface is intact. Only steps 5-7 can catch recipient bugs.

## Evidence
`verify-skill/evidence/drive-result.json` plus the terminal output. Counts and stored notifications come from `messages()`, not from internal arrays.

## Cleanup
No processes or ports are created, so there is nothing to kill. Evidence is never deleted.

## Helpers
`doctor.mjs` and `drive.mjs`, invoked with `node` from the chapter root as shown above.

## Features and maintenance
Feature map: `features/README.md`. Interface-change update steps: `MAINTENANCE.md` (a separate record).
```

:::

:::details verify-skill/features/README.md

```markdown:verify-skill/features/README.md
# Feature map

- [retry-after-failure.md](retry-after-failure.md): failure before the response, then a same-id retry
```

:::

:::details verify-skill/features/retry-after-failure.md

```markdown:verify-skill/features/retry-after-failure.md
# Retry after failure

## Sub-features
- Failure injection with `failAfterWrite`.
- Idempotent accept by event id, scoped per recipient (key is `recipient` + `id`; no recipient is its own scope).
- Optional `event.recipient` (non-empty string). Invalid values throw `TypeError("recipient must be a non-empty string")` before anything is stored.
- Received count via `messages()`, accepted ids via `accepts()`. Both take an optional `{recipient}` filter; with no filter they return everything.

## How to get to it (user POV)
Call `createInbox()`, then `post(event, {failAfterWrite: true})`, then `post(event)` with the same id. Add `recipient: "alice"` to the event to address it.

## Driving it with node
`node verify-skill/drive.mjs`. Proof, part A (no recipient, original contract): the first call throws, the retry returns `{accepted: true}`, `messages()` has 1 entry, `accepts()` is `["evt-1"]`.
Part B (recipient): the stored notification for alice equals the posted event including `recipient`; the same id to bob is a separate message (total 2, alice still 1); recipients `""`, `"   "`, `42`, `null` throw and leave the inbox unchanged.

## Gotchas
- The failure is thrown after the write, so the first post already stored the message.
- Old drivers that never set `recipient` still pass, and cannot detect recipient bugs. Part B is the only check of recipient behaviour.
- `accepts()` with no filter can repeat an id when two recipients got the same id.
```

:::

[機能スキル「/create-verification-skill」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-verification-skill/SKILL.md)
