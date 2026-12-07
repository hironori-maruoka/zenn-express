---
title: "原則 14 make-operations-idempotent ── 再送を同じ結果に収束させる"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | 原則 14 make-operations-idempotent |
| 何ができるか | 一度受け付けた操作のIDと状態を使い、応答を取り直しても結果を二重に増やさない。 |
| 使うとき | 障害や再試行で同じ操作が複数回届き、重複した効果を避けたいとき。 |
| 呼び出し方 | `/pstack:poteto-mode` や作業に合うスキルへ目的と条件を伝える。この原則を特に意識してほしいときは、依頼文に名前を添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Idempotent は「冪等」。同じ操作を繰り返しても、結果がそれ以上変わらない性質です。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-make-operations-idempotent/SKILL.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　応答を失って通知を再送しても同じ結果に収束させる。

**実行する理由**　送信側が応答を受け取れない場合も安全に再送でき、宛先が違う正当な通知は保たれるようにするためです。

**実務での入力例**

> `/pstack:poteto-mode` 送信後に応答が途切れても、同じ宛先・同じIDなら通知を増やさないでください。
>
> 宛先が異なる通知は両方残してください。
>
> それぞれの再送を受信側から検査してください。

:::details 実演で使った入力（当時の記録）

**入力 1**

> /pstack:poteto-mode 教材の通知ボックスで応答直前の障害の後、同一IDで再送すると通知が二重になります。固定版 bug-fix、tdd、laziness-protocol、make-operations-idempotent、test-behavior-not-implementation、fix-root-causes、prove-it-works の定義を実際に読んでください。node --test が失敗した理由を確かめてから最小修正し、再実行と元の公開インターフェイスで受理件数と受信件数を確認してください。外部送信・push・PRは不要です。

**入力 2**

> /pstack:maintain-verification-skill 固定版の /pstack:maintain-verification-skill の検査です。最初に docs/harness/claude-code.md と skills/maintain-verification-skill/SKILL.md の実ファイルを Read ツールで読み、ログに残してください。教材 notify.mjs に宛先の仕様変更が入り、verify-skill/ の契約とドライバーが更新済みです。旧ドライバー verify-skill/drive-old.mjs、変更前 before/notify-with-dedup.mjs、現在のドライバーとマップ全1項目を比較し、新旧の検出の差と結果をまとめます。Nodeで node verify-skill/doctor.mjs と node verify-skill/drive.mjs、node --test を直接実行し、期待と一致を確認してください。既存の製品や検査コードへ変更しない。結果は maintenance-follow-up.md に書いてください。旧版の別根拠は driver-replay-proof.txt。PRはこの試行の範囲外です。

:::

### コマンド実行後の流れ

![通知がすでに届いたかは宛先とIDで決まる。同じIDを送る。再送を含む通知を検査。同じ宛先。同じIDは受信箱に1件。別の宛先。各受信箱に1件ずつ。](/images/pstack-blueprint/illustrations/topic-79-make-operations-idempotent.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　同じIDで再送して通知を確認"] --> S2["2　宛先を加えた検査をCodexへ引継ぎ"]
    S2 --> S3["3　同一宛先1件・別宛先は各1件か検査"]
```

1. **同じIDで再送して通知を確認。** 最初の修正では、保存後の障害と再送を起こし、同じIDが二重に入らないことを確認する。
2. **宛先を加えた検査をCodexへ引継ぎ。** 宛先を加えた仕様の検査をClaude Codeに依頼する。利用上限に達したためCodexで続行する。
3. **同一宛先1件・別宛先は各1件か検査。** 後続の教材検査で、同じ宛先の再送は1件、異なる宛先なら各1件になることを確かめる。

### 実行結果

同じ宛先の同じIDは1件。宛先が異なる同じIDは各受信箱に1件ずつ保存された。

**教材の検査ログ（抜粋）**

```text
ℹ pass 4
ℹ fail 0
```

## 補足

送信の再試行で同一通知が増えないことと、別の通知が残ることを区別した。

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
