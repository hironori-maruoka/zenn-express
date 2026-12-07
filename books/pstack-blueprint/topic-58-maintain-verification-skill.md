---
title: "スキル 28 /maintain-verification-skill ── 実動作の検証手順を更新する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 28 `/maintain-verification-skill` |
| 何ができるか | 仕様と機能マップ、検査用ドライバーを照合し、古い条件を直して再実行する。 |
| 使うとき | 製品の仕様が変わり、既存の動作検査が新しい条件も拾うか確かめるとき。 |
| 呼び出し方 | `/pstack:maintain-verification-skill` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Maintain は「保守する」。製品の変化に合わせ、既存の検証スキルを更新する名前です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-verification-skill/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　宛先の追加に合わせ、既存の通知検査を点検する。

**実行する理由**　IDだけを見る古い検査では、宛先が違う通知を誤って抑える不具合を見逃せるためです。

この例では更新済みの検査の比較までを依頼します。実際に手直しする場合は、修正対象を検査スキルのディレクトリ内に絞ります。

**実務での入力例**

> `/pstack:maintain-verification-skill` 通知に宛先を加えたので、旧検査と新検査を比べたいです。
>
> 宛先を区別できない旧製品に両方の検査を当て、新検査だけが失敗することを確かめてください。
>
> 現行製品では新検査が通ることを確認し、製品や検査のコードは変えずに結果を記録してください。

:::details 実演で使った入力（当時の記録）

> /pstack:maintain-verification-skill 固定版の /pstack:maintain-verification-skill の検査です。最初に docs/harness/claude-code.md と skills/maintain-verification-skill/SKILL.md の実ファイルを Read ツールで読み、ログに残してください。教材 notify.mjs に宛先の仕様変更が入り、verify-skill/ の契約とドライバーが更新済みです。旧ドライバー verify-skill/drive-old.mjs、変更前 before/notify-with-dedup.mjs、現在のドライバーとマップ全1項目を比較し、新旧の検出の差と結果をまとめます。Nodeで node verify-skill/doctor.mjs と node verify-skill/drive.mjs、node --test を直接実行し、期待と一致を確認してください。既存の製品や検査コードへ変更しない。結果は maintenance-follow-up.md に書いてください。旧版の別根拠は driver-replay-proof.txt。PRはこの試行の範囲外です。

:::

### コマンド実行後の流れ

![検査を更新して、宛先の誤りを見逃さなくする。古い検査。誤った宛先の旧製品を通す。新しい検査。誤った旧製品を落とす。現行製品。新しい検査を通る。](/images/pstack-blueprint/illustrations/topic-58-maintain-verification-skill.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　更新済みの検査をCodexで比較"] --> S2["2　宛先の不具合に旧・新検査を当てる"]
    S2 --> S3["3　現行製品で新検査が通るか確認"]
```

1. **更新済みの検査をCodexで比較。** 更新済みの検査について、旧版と現行版の比較をClaude Codeに依頼する。利用上限に達したので、Codexで検査を続ける。
2. **宛先の不具合に旧・新検査を当てる。** 旧製品に旧driveと新driveを当て、宛先の不具合を新driveだけが検出することを確認する。
3. **現行製品で新検査が通るか確認。** 正しい製品に新driveを当てて合格を確かめる。検査スキルに限った変更のPRは、この対話とは別の保守検証で確認する。

### 実行結果

Claude Codeのセッションは利用上限で止まりました。以下はCodexで続けた検査です。旧driveは宛先の不具合を見逃した。新driveは不正な旧製品で落ち、正しい製品で通った。別の保守検証で確認したPRには、検査スキル配下の6ファイルだけが含まれていました。

**新旧ドライバーの終了コード（既存ログから抜粋）**

```text
old driver with previous product: 0
new driver with previous product: 1
AssertionError [ERR_ASSERTION]: Expected values to be strictly deep-equal:
new driver with current product: 0
```

## 補足

旧検査は通知IDだけ、新しい検査は宛先ごとの再送と無効な宛先も対象にする。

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

:::details before/notify-with-dedup.mjs

```js:before/notify-with-dedup.mjs
export function createInbox() {
  const received = [];
  const accepts = [];
  return {
    post(event, { failAfterWrite = false } = {}) {
      if (!accepts.includes(event.id)) {
        accepts.push(event.id);
        received.push({ ...event });
      }
      if (failAfterWrite) throw new Error("response unavailable");
      return { accepted: true };
    },
    messages: () => [...received],
    accepts: () => [...accepts],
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

:::details verify-skill/drive-old.mjs

```js:verify-skill/drive-old.mjs
import { fileURLToPath } from "node:url";
import { createInbox } from "../notify.mjs";
import { mkdirSync, writeFileSync } from "node:fs";
import assert from "node:assert/strict";

const dir = process.argv[2] ?? fileURLToPath(new URL("./evidence/", import.meta.url));
mkdirSync(dir, { recursive: true });

const log = [];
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

:::details verify-skill/MAINTENANCE.md

```markdown:verify-skill/MAINTENANCE.md
# 通知検査の保守

1. 製品仕様と対象コミットを控え、変更した受信箱APIを公開インターフェースから操作する。
2. 既存の再送検査と、宛先を変えた場合の受信結果を別々に確認する。
3. 別の作業コピーで、旧検査が通る例でも新検査が不正な受信結果を検出することを確かめる。
4. 教材のルートで `node verify-skill/doctor.mjs`、`node verify-skill/drive.mjs`、`node --test` を実行し、変更後の受信箱の出力を保存する。

独立した保守の再実行と変更PRの状態は章本文を参照してください。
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
