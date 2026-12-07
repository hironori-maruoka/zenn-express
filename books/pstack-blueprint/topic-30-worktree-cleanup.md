---
title: "プレイブック 22 Worktree cleanup ── 作業領域を整理する"
---

## 概要

| 項目 | 内容 |
| --- | --- |
| 名称・分類 | プレイブック 22 Worktree cleanup |
| 何ができるか | 使用中、未コミット、保持対象を一覧で確かめ、許可を得た作業領域だけを整理する。 |
| 使うとき | 作業が終わったGit作業ツリーを、使用中や未コミットの作業を保全しながら片付けるとき。 |
| 呼び出し方 | `/pstack:poteto-mode` に目的と条件を伝える。Poteto modeが依頼に合うプレイブックを選ぶ。手順が決まっていれば、その名前も添えられる。 [共通の起動手順](https://zenn.dev/h_m/books/pstack-blueprint/viewer/theory#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92%E8%A9%A6%E3%81%99%E5%89%8D%E3%81%AB) |
| 名称の意味・語源 | Worktree はGitの「作業ツリー」、cleanup は「後片付け」。 |
| 公式リポジトリ | [cursor/plugins](https://github.com/cursor/plugins) · [固定版の定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/worktree-cleanup.md) |

## 実演

### コマンドの概要と意図

**コマンド概要**　実験用の作業ツリーを、利用状況・統合状況・変更の有無で仕分ける。

**実行する理由**　未コミットの変更や現在使っている作業場所を失わないよう、片付ける対象を確認するためです。

公式手順では `worktree-audit.sh` で統合先のブランチに取り込まれているかを調べ、使用中のチャットは利用者にも確認します。後続の端末記録は、演習用の2件で削除と保全を確かめた結果です。

**実務での入力例**

> `/pstack:poteto-mode` 実験用の作業ツリーを片付けたいです。使用中のものは先に私に聞いてください。
>
> マージ済みで差分がなく、使い終わったものだけを削除候補にしてください。
>
> 今回は候補の一覧までで止めてください。

### 実演で確認できた端末操作

ここでは、未コミットの変更がある作業ツリーを残す工程を、演習用の2件で確認しました。下は当時の実行スクリプト `check-97-cleanup.sh` の該当部分です。プレイブックへの対話入力の全文は確認できません。

```bash
git worktree list --porcelain
test -z "$(git -C "$pool/retire" status --porcelain)"
test -n "$(git -C "$pool/keep" status --porcelain)"
git worktree remove "$pool/retire"
git worktree list --porcelain
```

### コマンド実行後の流れ

以下は当時の実演と、その後に別途行った検査の記録です。

![使用していない演習用ツリーを、状態を確かめて片付ける。教材の対象。使用中ではない2件を選ぶ。基準と同じHEAD・変更なし。確認できた演習用の1件だけ外す。未コミットの変更あり。もう1件は一覧にもディスクにも残す。](/images/pstack-blueprint/illustrations/topic-30-worktree-cleanup.png)

本文の実演記録をもとにした説明図。

```mermaid
flowchart TD
    S1["1　削除候補の作業ツリー2件を特定"] --> S2["2　未コミットの有無で仕分け"]
    S2 --> S3["3　変更のない演習用1件だけ外す"]
```

1. **削除候補の作業ツリー2件を特定。** git worktree list にある自作2件を特定する。
2. **未コミットの有無で仕分け。** `git status --porcelain` で `retire` に差分がなく、`keep` には未コミットの変更があることを確認する。
3. **変更のない演習用1件だけ外す。** クリーンな1件だけ git worktree remove し、一覧を取り直す。

### 実行結果

クリーンな1件が消え、未コミット変更のある1件は一覧とディスクに残った。

**既存の実行ログ（抜粋）**

```text
cleanup: clean retired, dirty retained
```

## 補足

`$pool` は演習で作った作業ツリーを置くフォルダー。`keep` は未コミット変更があり、`retire` は片付け対象。
