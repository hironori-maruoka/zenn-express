---
title: "スキル 09 /why ── 実装の理由を調べる"
---

コードと履歴を参照し、なぜその判断がされたかを事実と推測に分けて説明する。

## 使うとき

現在の呼び出し経路だけなら /how で足りる場面がある。

Claude Codeの入口名は `/pstack:why` です。登録や権限で実行方法が変わるときはアダプターを確認します。 [Claude Code対応](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/docs/harness/claude-code.md)

## 実演

この実演では、画像変換でバッチ単位のパレットを使う理由を調べる場面を扱います。

### 操作

1. /pstack:why に疑問と対象ファイルを渡す。
2. git log と git show で固定パレットからバッチ入力に変わったコミットを読む。
3. 裏付けられる経緯と、履歴にない理由を分ける。

### 実行結果

別教材の2コミットから、印刷用と画面用のパレットの持ち越し防止と確認。性能教材自体の選択理由は不明だった。

## この章で追試する

変更履歴の入力を再現するには、空の検証用ディレクトリで次を実行します。モデルへの依頼は「なぜ固定パレットをやめたのか、差分とコミットの記述を挙げて説明してください」です。

```bash
git init -q
git config user.name 'pstack lab'
git config user.email 'pstack-lab@example.invalid'
printf '%s\n' 'export const palette = () => "screen"' > palette.mjs
git add palette.mjs
git commit -qm 'Use a default screen palette'
printf '%s\n' 'export const palette = (batch) => batch.medium' > palette.mjs
git add palette.mjs
git commit -qm 'Choose the palette from each batch so print and screen settings cannot leak between jobs'
git log --oneline
git show HEAD -- palette.mjs
```

使い捨てのGitリポジトリに「常に画面用のパレットを返す」初版と「印刷用と画面用をリクエストから選ぶ」新版を置きます。新版のコミットに変更理由を書き、スキルに差分とメッセージの両方を引用させます。

Claude Codeに渡す入力例です。

> /pstack:why を使ってください。目的は「画像変換でバッチ単位のパレットを使う理由を調べる」です。/pstack:why に疑問と対象ファイルを渡す。入力、判断根拠、確認できた範囲を返してください。

## 判断の要点

現在の挙動から推測した理由と、当時の差分から確かめられる理由を区別する。

[機能スキル「/why」の固定版定義](https://github.com/cursor/plugins/blob/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/why/SKILL.md)
