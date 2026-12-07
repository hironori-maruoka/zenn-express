---
title: "スキル 02 /setup-pstack ── 役割のモデル設定"
---

利用できる選択肢と推論予算を確認し、役割表を承認後に設定へ保存する。

## 使うとき

設定ファイルの作成と、後続セッションで実際に使ったモデルは別々に検証する。

Claude Codeの入口名は `/pstack:setup-pstack` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、予算と役割別モデル設定を隔離環境で作り、別セッションで確かめる場面を扱います。

### 操作

1. 対話モードの /pstack:setup-pstack でmediumと役割表を確認する。
2. 承認後、隔離した $HOME/.claude/rules/pstack-models.md に書き込む。
3. 新しいプロジェクトで予算、親の継承、Arenaの席数を答えさせる。

### 実行結果

設定は13行。別セッションはmedium、親を継承する役割、Arenaの3席を回答した。

## この章で追試する

WSLで試す場合は教材フォルダーを作り、通常設定を変更しないよう、認証用設定と教材用のルールの置き場所を分けます。次の子プロセスだけで教材用ルールを使います。

```bash
git clone https://github.com/cursor/plugins.git cursor-plugins
git -C cursor-plugins checkout --detach 4d5593ed7f5d978ab643800443aad3d8c131d289
export PSTACK_PLUGIN_DIR="$PWD/cursor-plugins/harness/pstack/claude-code"
test -f "$PSTACK_PLUGIN_DIR/docs/harness/claude-code.md"

test -n "${CLAUDE_CONFIG_DIR:-}" && test -d "$CLAUDE_CONFIG_DIR" && test -d "$HOME/.claude" || exit 1
config_path=$(realpath "$CLAUDE_CONFIG_DIR")
regular_path=$(realpath "$HOME/.claude")
case "$config_path/" in "$regular_path/"*) echo "認証は ~/.claude の外に置いてください"; exit 1;; esac
mkdir -p "$PWD/.pstack-setup-lab/rules"
unshare -Ur -m bash -c '
  set -e
  mount --bind "$1" "$HOME/.claude"
  claude --model claude-sonnet-5-5 --plugin-dir "$2" --add-dir "$2" \
    --setting-sources project --strict-mcp-config --mcp-config '\''{"mcpServers":{}}'\'' \
    --tools Read,Glob,Write,Edit,Agent --permission-mode default
' _ "$PWD/.pstack-setup-lab" "$PSTACK_PLUGIN_DIR"
```

起動後、`$PSTACK_PLUGIN_DIR` の実際のパスにある `docs/harness/claude-code.md` を読むよう伝えます。その後は次の二つを別のターンで送ります。

1. `/pstack:setup-pstack` に「教材用に推論予算を `medium` にします。役割案を見せ、承認まで止めてください」と入力します。
2. 表を確認し、「全役割の全席を `inherit-parent` にして承認します。隔離したルールファイルにだけ書いてください」と入力します。書き込み許可は提示されたファイル1件に限ります。

終了後、`.pstack-setup-lab/rules/pstack-models.md` に `# budget: medium (high)` と `feature, refactoring: inherit-parent` があることを確認します。実演の設定は4行のコメントと9行の役割で、全席が `inherit-parent` でした。

終了した作業フォルダーで `mkdir -p ../rules-probe/.claude/rules`、`cp .pstack-setup-lab/rules/pstack-models.md ../rules-probe/.claude/rules/`、`cd ../rules-probe` の順で操作します。

作成と読み込みを分けて確かめる場合は、作ったファイルを別の検証用プロジェクトの `.claude/rules/pstack-models.md` にコピーし、そのプロジェクトから次のように新規セッションを起動します。この実演では `medium (high)`、`inherit-parent`、3席が返りました。

```bash
claude -p --setting-sources project --tools "" -- \
  '起動時に既に渡されたルールにある予算行、featureとrefactoringの値、arena runnersの席数だけを答えてください。値は推測しないでください。'
```

固定コミットのGitツリーには `harness/pstack/claude-code/docs/harness/claude-code.md` が実ファイルとして収録されています。`git -C cursor-plugins ls-tree HEAD harness/pstack/claude-code/docs/harness/claude-code.md` で参照先も照合できます。

## 判断の要点

設定を読めることと、別モデルを実際に起動することは別の確認項目になる。

[機能スキル「/setup-pstack」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/setup-pstack/SKILL.md)
