---
title: "第1部　pstackの全体像"
---

[![pstack v0.15.49の機能地図。依頼から完了までの流れ、22のプレイブック、35の機能スキル、24の原則、導入・運用・拡張を示す図](/images/pstack-blueprint/feature-map.png)](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/)

[全体地図を開く](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/) · [原則24件の一覧から選ぶ](https://hironori-maruoka.github.io/zenn-express/pstack-blueprint/#principles)

地図の右列で原則名を選ぶと、対応する解説と実演の章が開きます。

**pstackは、AIに開発を任せる手順・分担・判断・確かめ方を再利用するための仕組みです。** 目標だけを渡すと各依頼で進め方を組み立てる必要があります。pstackを使うと、どの手順を選んだか、誰が何を確かめたかを成果と一緒に追えます。

- 第1部では、三つの分類と開発全体での働きを概観します。 [pstackの全体像](https://zenn.dev/h_m/books/pstack-blueprint/viewer/pstack-map)
- 第2部はプレイブック22章、スキル35章、原則24章です。タイトルの番号は分類の中での順番です。どの章にも個別の実演と結果を載せています。 [第2部の入口](https://zenn.dev/h_m/books/pstack-blueprint/viewer/topic-9-investigation)
- 第3部は具体的な依頼を使った実演です。使った定義と、確認できた操作や結果を対応させます。 [第3部の入口](https://zenn.dev/h_m/books/pstack-blueprint/viewer/demo-90)

各実演章に、確認した操作と結果を掲載しています。Claude Codeの利用上限に達した後の検証にはCodexを使いました。標準機能をCodexで代替した自動反復とボット起動では、使った仕組みと確認範囲をそれぞれの章に記しています。

![AIに任せる仕事の進め方を再利用する。人が依頼。欲しい成果と合格条件。pstackが手順を選ぶ。プレイブック・スキル・原則。人が確かめる。成果と検証の記録。](/images/pstack-blueprint/illustrations/theory.png)

章の内容をもとにした説明図。

## コマンドを試す前に

第2部の「実演」では、コマンドの目的と、同じ状況で使える依頼の例を最初に示します。入力例は教材の場面に合わせて書き直したものです。「コマンド実行後の流れ」の説明図は、何が変わったかを示します。操作の順番と移る条件は、その下の番号付きのフローと、同じ番号の説明で確かめられます。記録がある対話入力は折りたたみ欄に置き、端末操作だけが残る場合はその操作を載せています。著者や別のセッションで行った検査は、実施した段階を添えています。

初回はBashで、公式プラグインの固定版を教材とは別の作業場所に取得します。書籍が参照するのは v0.15.49 です。

```bash
git clone --config core.autocrlf=false https://github.com/cursor/plugins.git cursor-plugins
git -C cursor-plugins checkout --detach 4d5593ed7f5d978ab643800443aad3d8c131d289
export PSTACK_PLUGIN_DIR="$PWD/cursor-plugins/harness/pstack/claude-code"
test "$(git -C cursor-plugins rev-parse HEAD)" = 4d5593ed7f5d978ab643800443aad3d8c131d289 &&
  test -f "$PSTACK_PLUGIN_DIR/docs/harness/claude-code.md"
```

各章の固有条件は実演欄を確認し、掲載されている教材は末尾の補足から見出しどおりの相対パスで保存できます。固定コミットとファイルの確認が成功したら、同じターミナルで教材を保存した作業フォルダーに移動し、ログイン済みのClaude Codeを起動します。

```bash
claude --plugin-dir "$PSTACK_PLUGIN_DIR" --add-dir "$PSTACK_PLUGIN_DIR" \
  --append-system-prompt "最初に $PSTACK_PLUGIN_DIR/docs/harness/claude-code.md を読み、その対応に従ってください。"
```

Claude Codeの入力候補に `/pstack:poteto-help` が表示されることを確認します。pstackとは別配布の `cursor-team-kit` が必要な `/deslop` と画面制御ツールは、固定版のClaude Code向け配布一覧にありません。この本では、画面操作や差分の点検を行う手段と、その環境で実行した工程を該当章に示します。 [公式の依存関係](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/README.md#not-shipped-here) · [Claude Code向け配布一覧](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/.claude-plugin/marketplace.json)

GitHubへの書き込みを試す章では、自分で管理する演習専用の非公開リポジトリを使います。`git remote -v` と `gh auth status` で接続先と認証を確かめ、push・PR作成・返信・マージは対象と操作を確認してから進めます。

Claude Codeでは、まず `/pstack:poteto-mode` に、困っていること・欲しい結果・守る条件を伝えます。Poteto mode は依頼に合うプレイブックを選びます。使う手順が決まっていれば名前を添えられます。特定のスキルを直接使いたいときは、`/pstack:スキル名` に依頼を続けます。原則は作業中の判断に適用し、意識してほしい原則が決まっていれば依頼で指定できます。実演の複数行の入力例は、まとめて一つのメッセージとして送ります。 [プレイブックの選び方](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode/SKILL.md#playbooks) · [Claude Codeアダプター](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md) · [原則の使い方](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/guide/08-principles.md)

各章の公式リンクは実演に用いた版を指します。由来の記録が見つからない名称は、英語の意味や用途を説明しています。
