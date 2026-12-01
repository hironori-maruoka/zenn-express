---
title: "付録A　CursorとClaude Codeの最小セットアップ"
---

**機能地図**　「導入・呼び出し」

本文の対象は機能地図と同じpstack v0.15.49です。ここには、実践編で確認した導入コマンド、pstackを起動できたかを見分ける方法、役割別モデルを確認する箇所だけを載せます。

## Cursorでの起動確認

プラグインの導入、`/poteto-mode` の呼び出し、役割別の設定、並行作業やクラウド機能の前提を確認します。

## Claude Codeでの起動確認

第8章のLinux環境では、Claude CodeのCLIで次の二つを確認しました。サブスクリプションで使う場合は、`claude auth status` の `loggedIn` が `true`、`authMethod` が `claude.ai` であることを確かめます。設定の保存先を切り替えている場合は、サインイン時と同じ `CLAUDE_CONFIG_DIR` で実行します。教材を起動するために `node --version` も確認します。

```bash
claude auth status
node --version
```

公式リポジトリの固定コミットから、`harness/pstack/claude-code` ディレクトリーの絶対パスを控えます。そのパスを `pstack_dir` に指定し、教材の作業フォルダーでClaude Codeを起動します。

```bash
pstack_dir=/path/to/plugins/harness/pstack/claude-code
claude --plugin-dir "$pstack_dir" --add-dir "$pstack_dir"
```

起動後に `/pstack:poteto-mode` が候補に出ることを確認します。第8章では、その名前の後ろに依頼文を置き、アダプターを指す場合は `$pstack_dir/docs/harness/claude-code.md` の実際のパスを伝えます。テストのためのシェルも同じLinux環境で起動し、そこで `node --version` が通ることを確かめます。 [固定版のClaude Code用プラグイン](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/harness/pstack/claude-code) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実践編の環境差

各実演に必要な権限・モデル・検証手段を表にし、代替や省略がある場合は、どの証拠まで確認できるかを示します。 [公式README](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)
