---
title: "スキル 26 /statechart ── 状態と反例を可視化する"
---

モデル検査または証明の結果から、状態の図や反例を読者が追える形にする。

## 使うとき

画面上の実動作の検査や単体テストを置き換えるものではない。

Claude Codeの入口名は `/pstack:statechart` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、二人が同じ部屋を選べるとき、確定を二重にできるかを状態図で調べる場面を扱います。

### 操作

1. 一枠、利用者u1・u2、選択・確定をTLA+にする。
2. /pstack:statechart の実行入口からTLCを呼ぶ。
3. 空き確認を外したモデルでも実行し、最短反例を読む。

### 実行結果

確認ありは10状態・14ステップで性質が成立。確認なしは9状態・13ステップで、二人が選び二人とも確定する4操作の反例だった。

![空き確認を省いた場合の最短反例](/images/pstack-blueprint/ch91/counterexample.png)

## この章で追試する

Node.js 24、Java、TLA+ Tools v1.7.4 の tla2tools.jar を使います。TLA2TOOLS にJARの絶対パス、PSTACK_PLUGIN_DIR に固定版配布物の harness/pstack/claude-code の絶対パスを設定してください。必要なら JAVA にjava実行ファイルの絶対パスを設定します。各 --out は新しい出力先を使い、出力内の report.md で成立と反例を確認します。

教材ファイルは末尾に掲載しています。見出しのパスで保存してください。

```bash
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" SlotBooking.tla --config SlotBooking.cfg --out verified-SlotBooking
node --disable-warning=ExperimentalWarning "$PSTACK_PLUGIN_DIR/skills/statechart/scripts/statechart.ts" SlotBookingNoCheck.tla --config SlotBookingNoCheck.cfg --out failed-SlotBooking
```

Claude Codeに渡す入力例です。

> /pstack:statechart を使ってください。目的は「二人が同じ部屋を選べるとき、確定を二重にできるかを状態図で調べる」です。一枠、利用者u1・u2、選択・確定をTLA+にする。入力、判断根拠、確認できた範囲を返してください。

モデルは確認と予約状態の更新を一つの原子的な遷移にしています。実システムで同じ保証が必要なら、保存先でも確認と更新が割り込まれずに行われることを別に確かめます。

成立は `verified-SlotBooking/tlc.out` の `Model checking completed. No error has been found.` と、`report.md` の成立項目で確認します。固定版のラッパーを追試した環境では、成立のレポートでも終了コード1でした。反例は別出力の `NoDoubleConfirm breaks` と最短経路を見て判定します。

## 判断の要点

画面の一人の操作確認と、モデルが調べた二人の順序は異なる証拠。

## 教材ファイル

:::details SlotBooking.tla

```text:SlotBooking.tla
---------------------------- MODULE SlotBooking ----------------------------
\* Correct model: two users try to confirm the same slot (cedar-0930).
\* Confirm re-reads the slot's CURRENT status at the moment of commit.
\* Bounded: one slot, Users is a small constant set, each user makes at most
\* one attempt (pc only moves forward), so the state space is finite.
EXTENDS FiniteSets

CONSTANT Users

VARIABLES slot, pc
vars == <<slot, pc>>

\* slot : "open" | "booked"
\* pc[u]: "idle"      - has not started
\*        "viewing"   - saw the slot as open and is on the confirmation screen
\*        "confirmed" - shown "booked by me"
\*        "rejected"  - shown "this slot was already taken"

TypeOK ==
    /\ slot \in {"open", "booked"}
    /\ pc \in [Users -> {"idle", "viewing", "confirmed", "rejected"}]

Init ==
    /\ slot = "open"
    /\ pc = [u \in Users |-> "idle"]

\* A full (booked) slot cannot be selected.
Select(u) ==
    /\ pc[u] = "idle"
    /\ slot = "open"
    /\ pc' = [pc EXCEPT ![u] = "viewing"]
    /\ UNCHANGED slot

\* Selecting a slot that is already booked is not possible, so the user stays idle
\* (modelled by Select being disabled). A user who is on the confirmation screen
\* when the other user commits is handled by Confirm below.

\* Commit step: checks the current slot status.
ConfirmOk(u) ==
    /\ pc[u] = "viewing"
    /\ slot = "open"
    /\ slot' = "booked"
    /\ pc' = [pc EXCEPT ![u] = "confirmed"]

ConfirmRejected(u) ==
    /\ pc[u] = "viewing"
    /\ slot = "booked"
    /\ pc' = [pc EXCEPT ![u] = "rejected"]
    /\ UNCHANGED slot

\* User with no further step: idle users who can no longer select (slot booked)
\* or users that reached a result. Stuttering only in genuine end states.
Done ==
    /\ \A u \in Users : pc[u] \in {"confirmed", "rejected"}
           \/ (pc[u] = "idle" /\ slot = "booked")
    /\ UNCHANGED vars

Next ==
    \/ \E u \in Users : Select(u)
    \/ \E u \in Users : ConfirmOk(u)
    \/ \E u \in Users : ConfirmRejected(u)
    \/ Done

Spec == Init /\ [][Next]_vars

\* Rule: two users never both hold "confirmed" for the same slot.
NoDoubleConfirm ==
    \A u1, u2 \in Users :
        (u1 # u2) => ~(pc[u1] = "confirmed" /\ pc[u2] = "confirmed")

\* Rule: the slot is booked exactly when somebody is confirmed.
BookedIffConfirmed ==
    (slot = "booked") <=> (\E u \in Users : pc[u] = "confirmed")

=============================================================================
```

:::

:::details SlotBooking.cfg

```text:SlotBooking.cfg
SPECIFICATION Spec
CONSTANT Users = {u1, u2}
INVARIANT TypeOK
INVARIANT NoDoubleConfirm
INVARIANT BookedIffConfirmed
```

:::

:::details SlotBookingNoCheck.tla

```text:SlotBookingNoCheck.tla
------------------------- MODULE SlotBookingNoCheck -------------------------
\* Counterexample model: identical to SlotBooking except Confirm does NOT
\* re-check the slot's current status. It trusts what the user saw when they
\* opened the confirmation screen. TLC is expected to find a violation of
\* NoDoubleConfirm (and BookedIffConfirmed is not expected to protect it).
EXTENDS FiniteSets

CONSTANT Users

VARIABLES slot, pc
vars == <<slot, pc>>

TypeOK ==
    /\ slot \in {"open", "booked"}
    /\ pc \in [Users -> {"idle", "viewing", "confirmed", "rejected"}]

Init ==
    /\ slot = "open"
    /\ pc = [u \in Users |-> "idle"]

Select(u) ==
    /\ pc[u] = "idle"
    /\ slot = "open"
    /\ pc' = [pc EXCEPT ![u] = "viewing"]
    /\ UNCHANGED slot

\* BUG: no guard on the current value of slot.
ConfirmNoCheck(u) ==
    /\ pc[u] = "viewing"
    /\ slot' = "booked"
    /\ pc' = [pc EXCEPT ![u] = "confirmed"]

Done ==
    /\ \A u \in Users : pc[u] \in {"confirmed", "rejected"}
           \/ (pc[u] = "idle" /\ slot = "booked")
    /\ UNCHANGED vars

Next ==
    \/ \E u \in Users : Select(u)
    \/ \E u \in Users : ConfirmNoCheck(u)
    \/ Done

Spec == Init /\ [][Next]_vars

NoDoubleConfirm ==
    \A u1, u2 \in Users :
        (u1 # u2) => ~(pc[u1] = "confirmed" /\ pc[u2] = "confirmed")

=============================================================================
```

:::

:::details SlotBookingNoCheck.cfg

```text:SlotBookingNoCheck.cfg
SPECIFICATION Spec
CONSTANT Users = {u1, u2}
INVARIANT TypeOK
INVARIANT NoDoubleConfirm
```

:::

[機能スキル「/statechart」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/statechart/SKILL.md)
