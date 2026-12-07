---
title: "プレイブック 22 Worktree cleanup ── 作業領域を整理する"
---

使用中、未コミット、保持対象を一覧で確かめ、許可を得た作業領域だけを整理する。

## 使うとき

作業が継続中ならまず Pause safely で状態を保存する。

作業の目的を伝え、`/pstack:poteto-mode` が該当する手順を選んだことを、参照したファイルと実行記録から確かめます。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、実験で作った一時worktreeを片付ける場面を扱います。

### 操作

1. git worktree list にある自作2件を特定する。
2. 各ツリーの git status --short と利用中のセッションがないことを確認する。
3. クリーンな1件だけ git worktree remove し、一覧を取り直す。

### 実行結果

クリーンな1件が消え、未コミット変更のある1件は一覧とディスクに残った。

## この章で追試する

Bashで試す場合は次のように、一時フォルダーの中に二つのツリーを作ります。

```bash
LAB=$(mktemp -d)
git -C "$LAB" init -q
git -C "$LAB" -c user.name='pstack lab' -c user.email='pstack-lab@example.invalid' commit --allow-empty -qm 'Initial lab state'
git -C "$LAB" worktree add -b clean "$LAB/clean"
git -C "$LAB" worktree add -b keep "$LAB/keep"
printf 'keep this\n' > "$LAB/keep/uncommitted.txt"
git -C "$LAB/keep" status --short
git -C "$LAB" worktree remove "$LAB/clean"
git -C "$LAB" worktree list
```

使い捨てのGitリポジトリで反映用と保全用の2ツリーを用意します。保全用のツリーに未コミットの変更を入れ、一覧と git status --short を確認します。取り除く場合は対象の一時ツリーを明示し、強制削除は使いません。

## 判断の要点

取り除けた対象と、保全した作業の両方を記録する。

[プレイブック「Worktree cleanup」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/playbooks/worktree-cleanup.md)
