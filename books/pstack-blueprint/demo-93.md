---
title: "93. 障害後の再送で通知が二重に届く不具合を直す"
---

通知を保存した直後に応答だけが失われると、送信元は同じ要求を出し直します。受信側が2回目も新規として扱えば、利用者に同じ通知が2回届きます。この章では失敗の再現から修正後の通知まで追います。

| 分類 | この章で扱う項目 |
|---|---|
| プレイブック | [Bug fix](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-13-bug-fix)（再現・修正・ローカル検査） |
| 機能スキル | [/tdd](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-49-tdd)、[/create-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-57-create-verification-skill)、[/maintain-verification-skill](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-58-maintain-verification-skill)（更新後を著者が再実行） |
| 原則 | [laziness-protocol](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-66-laziness-protocol)、[make-operations-idempotent](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-79-make-operations-idempotent)、[test-behavior-not-implementation](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-85-test-behavior-not-implementation)、[fix-root-causes](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-83-fix-root-causes)、[prove-it-works](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-82-prove-it-works) |

![同じ通知の再送で、失敗から合格まで見る。障害の再現。保存後に失敗、同じIDを再送。修正前後を比較。受信箱2件 → 1件。次の変更にも備える。公開操作を使う検査を更新。](/images/pstack-blueprint/illustrations/demo-93.png)

本文の実演記録をもとにした説明図。

## 同じテストが失敗から成功に変わる

Bug fix を選び、このローカル試行では主担当が直接、`/tdd` で通知を受け取る側から先にテストを作りました。固定版にある別の実装担当への委任とPRは、この章の観察範囲外です。最初の `node --test` はテスト0件でした。新設したテストで、保存後に `response unavailable` を起こし、同じIDで再送したとき、受信箱が1件になると期待します。修正前の実測は2件で失敗しました。修正後は同じテストを含む2件が成功しました。

受付と受信箱が無条件に追記されることが出発点でした。画面で同じ内容を隠す案では、同じ受付が保存され続けます。既出のIDを受付の境界で判断して追記を一度にする変更を選びました。新規のIDは別の通知として残ります。Laziness Protocol、Fix Root Causes、Make Operations Idempotent の適用がここに現れます。

テストは公開APIの応答と通知一覧を見ます。格納用の配列や更新回数を直接検査しないため、受け取る通知が重複したときに落ちます。Test Behavior, Not Implementation と Prove It Works の適用です。

## 次の変更で検査も更新する

`/create-verification-skill` で `doctor.mjs`、`drive.mjs`、機能マップを作り、障害、再送、受信箱の順で確かめる操作を保存しました。次に製品側の教材仕様として宛先を追加しました。旧ドライバーは宛先に触れないので、この変更の前後でどちらも合格し、宛先を取り違える状態を見逃します。ドライバーには宛先の区別、同じ宛先への再送、無効な宛先を追加しました。このときは同じClaude Codeセッションで製品側と検証側が更新されました。更新後のドライバーは宛先が正しく処理されない版で失敗し、宛先対応が入った版では成功しました。

| ケース | 再検査の結果 |
|---|---|
| 応答喪失後に同じIDを再送 | 受信箱1件 |
| 同じIDを別の宛先に送る | それぞれ1件 |
| 同じ宛先へ再送 | 宛先内は1件のまま |
| 空・空白だけ・数値・nullの宛先 | 保存せず拒否 |

そのセッションはターン上限に達し、同じPro認証で試した再開時には利用上限に達しました。まず不具合修正の教材PR #7で再現と修正のコミットを分け、head `d2ebd73` でCIの合格を確認しました。続く保守は別のブランチで行い、宛先対応済みの製品コードを固定しました。

保守では、読み取り専用の別Codexセッションが、唯一の機能である再送のソース・機能表・旧ドライバーを照合し、宛先を使う経路が旧検査から漏れると指摘しました。主担当はdoctor、旧・新ドライバー、回帰テスト4件を実行しました。旧版が見逃して新版が失敗する結果は変更前の製品を置いた別コピーで確認し、保守対象の固定済み製品では新版が通りました。製品ファイルのハッシュは保守前後で一致し、変更PR #12の差分は検査スキル配下の6ファイルだけでした。教材のAPIは受信箱ライブラリなので、外部通知サービスへの配送は検査範囲外です。

## 手元で確かめる

自分の通知で再現するなら、保存の直後に応答が途切れる操作と、受信結果を見る操作を先に用意します。修正前から同じ試験を使い、修正後も同じIDで送信します。この教材の確認用コマンドは `node --test`、`node verify-skill/doctor.mjs`、`node verify-skill/drive.mjs` です。

失敗から始めるには、章末の全ファイルを相対パスどおりに空の作業場所へ保存します。そのルートが追試の開始地点です。まず `before/notify.mjs` をルートの `notify.mjs` にコピーし、`notify.test.mjs` は同じ場所に置いたままにします。`node --test --test-name-pattern="same-id retry after a failure" notify.test.mjs` で通知件数が2件となって失敗します。次に掲載の現行 `notify.mjs` に入れ替え、同じ試験と全体の `node --test` を再実行します。

宛先対応の保守を再現する場合は、別のコピーで `before/notify-with-dedup.mjs` を `notify.mjs` として保存します。`node verify-skill/drive-old.mjs` は終了0、現在の `node verify-skill/drive.mjs` は宛先の照合で終了1です。現在の `notify.mjs` へ入れ替えると、現在のドライバーが終了0になります。`verify-skill/SKILL.md` と機能マップを開くと、保守で追加した検査をたどれます。

## 教材ファイル

各ファイルを、見出しにある相対パスで保存します。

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
