---
title: "スキル 26 /statechart ── 状態と反例を可視化する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | スキル 26 `/statechart` |
| 何ができるか | モデル検査または証明の結果から、状態の図や反例を読者が追える形にする。 |
| 使うとき | 競合する操作の順序など、状態遷移の組み合わせを探索し、成立や反例を図で読むとき。 |
| 呼び出し方 | `/pstack:statechart` に続けて依頼内容を伝える。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Statechart は「状態と遷移を表す図」。pstackでは形式モデルの検査と、状態図や反例の表示に使います。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/statechart/SKILL.md) |

## 実演

### 実行環境

有界TLA+モデルをJavaのTLCで検査し、結果をレポートで確認。

### コマンドの概要と意図

**コマンド概要**　同じ会議室を二重に確定できないか状態遷移で調べる。

**実行する理由**　二人の操作順を画面で一通り試すだけでは、見落とした順序で二重予約が起きる可能性があるためです。

**実務での入力例**

> `/pstack:statechart` 二人が同じ部屋を確定するとき、両方が予約済みにならないことを確認したいです。
>
> 操作順を探索できる小さなモデルと、二重確定が起きる負例を分けて用意してください。

:::details 実演で使った入力（当時の記録）

> /pstack:statechart この教材の予約で、2人が同じ枠を確定しようとしたときに2人とも確定済みにならないことを調べたい。固定版 statechart の定義を読み、TLCに渡せる有界TLA+モデルと設定を model/ に置いてください。両人の操作順を探索できる正しいモデルと、現状態の確認を省いた反例用モデルを分離してください。TLCはGUIと分離して著者が実行します。実行しない場合は結果を作らないでください。

:::

### コマンド実行後の流れ

![予約モデルで、同じ枠を二人が確定できるか調べる。確定時に空きを再確認。探索は10状態・14ステップ。探索範囲で二重確定なし。空き確認を省く。探索は9状態・13ステップ。最短反例は4操作：二人が選び、二人とも確定。](/images/pstack-blueprint/illustrations/topic-56-statechart.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　一枠を二人が確定するモデルを用意"] --> S2["2　著者がJava環境でTLCを実行"]
    S2 --> S3["3　正常モデルと最短の二重確定を比較"]
```

1. **一枠を二人が確定するモデルを用意。** Claude Codeが一枠、利用者2人、選択・確定を表すTLA+モデルと反例用モデルを用意する。
2. **著者がJava環境でTLCを実行。** モデル作成の対話ではTLCを実行できなかったため、著者が別にJava環境で実行する。同梱シェルは改行コードで止まったため、同梱の `statechart.ts` を直接使う。
3. **正常モデルと最短の二重確定を比較。** 基準モデルの成立条件と、空き確認を外した場合の最短反例を別々に確認する。

### 実行結果

確認ありは10状態・14ステップで性質が成立。確認なしは9状態・13ステップで、二人が選び二人とも確定する4操作の反例だった。

![空き確認を省いた場合の最短反例](/images/pstack-blueprint/ch91/counterexample.png)

**既存の実行ログ（抜粋）**

```text
## NoDoubleConfirm breaks
The shortest path has 4 steps:
```

## 補足

TLA+は状態や遷移を記述する。TLCは可能な操作の順序を探索する検査器。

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
